# 04. Real-Time Chat & Multi-Device Presence Platform

> **Reference Grade:** WhatsApp / Discord / Slack Core Messaging Fabric  
> **Primary Guarantees:** Sub-100ms live delivery · Multi-device sync & dedup · Zero lost acknowledged messages · Presence storm protection

---

## 1. Requirements, Non-Goals & SLOs

### Functional Requirements
- 1-to-1 direct messages and group chats (small teams up to `100K+` member broadcast channels).
- Multi-device support (phone + laptop + web synced concurrently with read/delivery receipts).
- Online/offline/typing presence indicators without causing quadratic (`O(N²)`) broadcast storms.
- Durable message history with cursor-based pagination and catch-up sync after reconnect.
- Offline push notification fallback (`APNs` / `FCM`) when zero active sockets exist for a recipient.
- Media attachments uploaded directly via pre-signed Object Store URLs (never streamed through WebSocket gateways).

### Non-Functional Requirements & SLOs
| Metric | Target |
| :--- | :--- |
| Concurrent Active Connections | `10,000,000` WebSockets across gateway fleet |
| Live Message Delivery (Online) | `p50 < 40 ms`, `p99 < 100 ms` (intra-region) |
| Durability | `0` lost messages after server `ACK` (`LOCAL_QUORUM` persist first) |
| History Fetch (last 50 msgs) | `p95 < 35 ms`, `p99 < 80 ms` |
| Presence Accuracy | Soft real-time (`15–30 s` stale window tolerated) |
| Availability | `99.99%` |

### Non-Goals
- Voice/Video WebRTC media relay (separate SFU/TURN infrastructure).
- Full server-side search over E2EE ciphertexts (client-side indexed search when E2EE is enabled).

---

## 2. Back-of-the-Envelope Capacity Estimation

- **Scale:** `50M DAU`, `10M` peak concurrent WebSockets.
- **Gateway Fleet Sizing:**
  - Each tuned Linux node (Netty / Go / Rust, `epoll`, tuned `ulimit -n`, TCP buffers) handles `~100K–200K` idle/light WebSockets (`~20 KB/socket` kernel + app buffer ≈ `2–4 GB RAM/node`).
  - `10M / 100K` = **`100` WebSocket Gateway nodes** (+ `20%` headroom = `120` nodes).
- **Message Throughput:**
  - `50M DAU × 40 msgs/day = 2B msgs/day` ≈ `23K avg msgs/s`.
  - Peak `5×` evening surge ≈ **`115K msgs/s`** writes + reads.
- **Storage Sizing (1 year, before `RF=3`):**
  - Average message row `~250 B` → `2B × 250 B = 500 GB/day` → **`~182 TB/year`** raw (`~550 TB/year` at `RF=3`, tiered cold compression after 90 days).
- **Presence Heartbeat Load:**
  - Naive heartbeat every `15s` for `10M` users = `667K writes/s`! **Optimization:** Batch/coalesce heartbeats over `25–30s` with jitter (`±5s`) and skip Redis writes on idle TCP frames that already carried a message.

---

## 3. High-Level Architecture

```mermaid
flowchart LR
    C1["Alice (Phone / Web)"] -->|"WSS / TLS 1.3"| LB["L4/L7 Load Balancer<br/>(Consistent Hash)"]
    LB --> GWA["WebSocket Gateway A<br/>(Stateful Socket Map)"]
    LB --> GWB["WebSocket Gateway B<br/>(Stateful Socket Map)"]

    GWA <-->|"Session Registry &<br/>Heartbeat TTL"| Redis[("Redis Cluster<br/>(Sessions + Presence)")]
    GWB <-->|"Session Registry"| Redis

    GWA -->|"Publish Message"| MsgSvc["Message Service<br/>(UUIDv7 / Snowflake + Dedup)"]
    MsgSvc -->|"1. Persist LOCAL_QUORUM"| Scylla[("ScyllaDB / Cassandra<br/>(Bucketed History)")]
    MsgSvc -->|"2. Produce Event"| Kafka["Kafka / NATS JetStream<br/>(Partitioned Fan-out Bus)"]

    Kafka --> Router["Delivery Router<br/>(Hybrid Write/Read Fan-out)"]
    Router -->|"Lookup active gateways"| Redis
    Router -->|"Internal gRPC Push"| GWB
    Router -.->|"Offline user fallback"| Push["Push Worker<br/>(APNs / FCM)"]

    GWB -->|"Push Frame"| C2["Bob (Laptop + Phone)"]
```

### Key Architectural Separation
- **Stateful Edge (`WS Gateway`)** holds *only* TCP sockets, framing, TLS, auth validation, and local `user_id -> Set<Socket>` lookup. Zero business logic or DB drivers inside gateways so restarts stay fast.
- **Stateless Core (`Message Service` + `Delivery Router`)** handles sequence ordering, deduplication, persistence, fan-out decisions, and offline push handoff.

---

## 4. End-to-End Message Flow (Multi-Device + Offline Fallback)

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (Phone)
    participant GA as WS Gateway A
    participant MS as Message Service
    participant DB as ScyllaDB
    participant R as Redis Sessions
    participant K as Kafka
    participant GB as WS Gateway B
    participant B as Bob (Laptop)
    participant P as APNs / FCM

    A->>GA: SEND {client_msg_id: "c_91", conv_id, body}
    GA->>MS: gRPC SendMessage(alice, client_msg_id, conv_id, body)
    MS->>MS: Check idempotency cache (alice, client_msg_id)<br/>Mint monotonic msg_id (UUIDv7 / Snowflake)
    MS->>DB: INSERT messages_by_conversation (LOCAL_QUORUM)
    DB-->>MS: Persisted OK
    MS-->>GA: SERVER_ACK {client_msg_id: "c_91", msg_id, server_ts}
    GA-->>A: ACK (single checkmark)

    MS->>K: Publish message.created (key=conv_id)
    K->>R: Router runs SMEMBERS sess:{bob}
    alt Bob has active devices (e.g. gw-b:sock-88)
        R-->>K: ["gw-b:sock-88"]
        K->>GB: gRPC DeliverFrame(bob, payload)
        GB->>B: WS PUSH {msg_id, conv_id, body}
        B-->>GB: DELIVERED_ACK {msg_id}
        GB-->>A: Receipt update (double checkmark)
    else Zero active devices (Offline)
        R-->>K: [] (empty set)
        K->>P: Enqueue APNs / FCM Push Notification
    end

    Note over A,B: On reconnect, client requests GET /conversations/{id}/messages?after=last_seen_msg_id
```

### Multi-Device Consistency Rules
- Every client generates a **`client_msg_id`** (UUID) so retrying over flaky LTE never inserts duplicates.
- Server returns a globally sortable **`msg_id` (Snowflake or UUIDv7)**; clients persist `last_seen_msg_id` per conversation to fetch exact sync gaps after downtime.
- **Same-Account Mirroring:** Sending from Alice's phone also fans out to Alice's laptop session (`sess:{alice}`) so sent history stays synced instantaneously.

---

## 5. Wide-Column Storage Schema (ScyllaDB / Cassandra)

Chat workloads are **append-heavy** with sequential range scans for history pagination. Wide-column LSM-tree stores (`ScyllaDB` for predictable `p99 < 5ms` or `Cassandra`) outperform B-tree RDBMS at massive write volume.

```cql
CREATE KEYSPACE chat WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'dc1': 3,
    'dc2': 3
};

-- Time-bucketed conversation timeline (prevents unbounded wide partitions!)
CREATE TABLE chat.messages_by_conversation (
    conversation_id  uuid,
    bucket_month     int,         -- e.g. 202606 (caps partition size safely)
    message_id       timeuuid,    -- monotonic sortable ID (timestamp + sequence)
    client_msg_id    uuid,
    sender_id        uuid,
    msg_type         tinyint,     -- 0=text, 1=media, 2=system, 3=reply
    payload_enc      blob,        -- plaintext or E2EE ciphertext envelope
    media_key        text,        -- S3 object key (never raw bytes in DB)
    edited_at        timestamp,
    deleted          boolean,
    PRIMARY KEY ((conversation_id, bucket_month), message_id)
) WITH CLUSTERING ORDER BY (message_id DESC)
  AND compaction = { 'class': 'TimeWindowCompactionStrategy',
                     'compaction_window_unit': 'DAYS',
                     'compaction_window_size': 7 };

-- User inbox summary (for fast conversation list sorted by latest activity)
CREATE TABLE chat.user_inbox (
    user_id          uuid,
    conversation_id  uuid,
    last_message_id  timeuuid,
    last_preview     text,
    unread_count     counter,
    muted            boolean,
    PRIMARY KEY (user_id, conversation_id)
);

-- Per-device durable sync cursor & read watermark
CREATE TABLE chat.read_watermarks (
    conversation_id  uuid,
    user_id          uuid,
    last_read_msg_id timeuuid,
    updated_at       timestamp,
    PRIMARY KEY (conversation_id, user_id)
);
```

### Redis Session & Presence Layout
```text
sess:{user_id}              -> SET of "gw_id:device_id:conn_id" (TTL refreshed by heartbeat)
presence:{user_id}          -> HASH { status: "online|away", last_seen_ms: 1749991234 } EX 45
dedup:{sender_id}:{cmsg_id} -> "msg_id" EX 300   (absorbs instant network retries)
```

---

## 6. Hybrid Fan-Out & Presence Storm Mitigation

### A. Small Group vs Massive Channel Fan-Out
| Group Size | Strategy | Reason |
| :--- | :--- | :--- |
| `1-to-1` & Small Groups (`<= 500`) | **Fan-out on Write** | Immediate lookup of active Redis sessions → push to all online members in `< 50ms` |
| Large Communities (`500 – 100K+`) | **Partitioned Async Batch / Subscribed Topic** | Workers push *only* to users actively subscribed to the live channel room on each Gateway (multiplexed once per Gateway node, **not** once per user over internal RPC!) |
| Public Broadcast Channels (`> 100K`) | **Fan-out on Read** | Append once to channel timeline; clients pull deltas using `after=last_seen_msg_id` |

### B. Preventing `O(N²)` Presence Storms
If a user has `500` contacts and toggles Wi-Fi on/off:
- **Never broadcast every connect/disconnect instantly!**
- **Debounce Disconnects:** Wait `10–15 s` grace period before declaring `offline` (absorbs elevator/LTE flickers).
- **Pull / Lazy Subscription:** Clients only subscribe to presence updates for contacts **currently visible on screen** (`viewport` subscription list, max ~100 IDs), never their entire contact book.
- **Large Guild Cutoff:** Disable green-dot online broadcasting completely for groups `> 500` members.

---

## 7. Failure Modes & Mitigation Matrix

| Failure Scenario | Impact | Mitigation |
| :--- | :--- | :--- |
| **WS Gateway node crashes (`100K` sockets drop)** | **Thundering herd reconnect storm!** | Client SDK enforces **exponential backoff + random jitter** (`1s..30s`); Gateway drains gracefully via `GOAWAY` frame during deploys |
| **Client retries message after dropped ACK** | Duplicate chat bubble | `dedup:{sender_id}:{client_msg_id}` returns original `msg_id` idempotently |
| **Celebrity account spams group** | Partition hot-spot in ScyllaDB | Time-bucketed partition key `(conversation_id, bucket_month)` (or weekly/daily bucket for mega-channels!) |
| **Cross-gateway RPC latency spike** | Slow chat delivery | Gateway-local batching + NATS/Kafka consumer per gateway node (`gw.{id}` inbox topic) |
| **Unbounded `unread_count` / wide rows** | Slow compaction | `TimeWindowCompactionStrategy` + bounded monthly buckets + cursor pagination |
| **Media upload saturates WS threads** | Text chats lag | Direct client → S3 pre-signed PUT URL + async CDN thumbnailer |

---

## 8. Key Architectural Trade-offs

| Decision | Chosen Approach | Alternative Rejected & Why |
| :--- | :--- | :--- |
| Persistence Engine | ScyllaDB / Cassandra (`TWCS` + bucketing) | **PostgreSQL single cluster:** Struggles with `100K+` sustained write/s & multi-TB retention |
| Delivery Protocol | WebSockets (bidirectional, full-duplex) | **HTTP Long-Polling:** Too much header/connection overhead for 10M live clients |
| Message Ordering | Monotonic `timeuuid` / Snowflake per msg | **Wall-clock client timestamp:** Clock skew breaks conversation order |
| Group Read Receipts | Aggregate counts (`"Seen by 142"`) above `50` members | **Per-member event storm:** `1,000 × 1,000 = 1M` receipt events per single message |

---

<div align="center">
  <sub>← <a href="./03-distributed-rate-limiter.md">03. Global Distributed Rate Limiter</a> · <a href="./README.md">All Blueprints</a> · Next: <a href="./05-event-driven-notification.md">05. Event-Driven Notification Hub →</a></sub>
</div>
