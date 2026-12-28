# 02. High-Concurrency Flash-Sale & Seat Booking System

> **Reference Grade:** Ticketmaster / Airline / E-Commerce Flash-Sale Engine  
> **Primary Guarantees:** Zero overselling / double-booking · Controlled load shedding under `100×` spikes · Fair FIFO queue admission

---

## 1. Requirements, Non-Goals & SLOs

### Functional Requirements
- Handle massive on-sale spikes (e.g., `100,000+` concurrent users competing for `10,000` numbered seats or `500` flash-sale SKUs).
- Support **temporary seat holds** (e.g., `10 minutes` TTL lease) while users complete payment, auto-releasing unpaid seats.
- Provide fair **Virtual Waiting Room** admission control with signed, short-lived queue tokens.
- Support both **numbered inventory** (specific seats: `SEC-A-R12-S04`) and **pooled inventory** (fungible stock count: `sku_id -> qty`).

### Non-Functional Requirements & SLOs
| Metric | Target |
| :--- | :--- |
| Oversell / Double-Booking Rate | Strictly **`0`** |
| Queue Join Latency | `p99 < 50 ms` |
| Seat Map Read Latency | `p95 < 40 ms` (CDN/Redis cached, eventual `<= 1–2s` freshness) |
| Seat Hold Latency (admitted users) | `p95 < 80 ms`, `p99 < 150 ms` |
| Hold Expiry Release Lag | `< 5 s` after TTL expiration |
| Peak Spike Survival | `200K RPS` edge ingress without DB CPU saturation (`< 65%`) |

### Non-Goals
- Exact real-time seat color synchronization to every spectator browser before they click (optimistic UI + atomic check on hold).
- Full payment ledger internals (delegated to [01. Payment & Double-Entry Ledger](./01-payment-ledger-platform.md)).

---

## 2. Back-of-the-Envelope Capacity Estimation

- **Ingress Storm:** `100K` users hit refresh simultaneously (`2–3 req/s` each during drop) → **`200K–300K peak edge RPS`**.
- **Admitted Throughput:** Virtual Waiting Room releases **`500–2,000 active buyers/sec`** into checkout so PostgreSQL stays healthy.
- **Hot Seat Map Payload:** `20,000 seats × ~2 bits/state ≈ 5 KB` compressed JSON/bitmap → cached on CDN with `1s` micro-TTL (`stale-while-revalidate`). At `200K RPS` cache-hit ratio `99.9%` → only `~200 origin reads/s`.
- **Redis Memory for Active Event:**
  - `20,000 seats × ~180 B` hash/string state ≈ `3.6 MB` per event (trivial even for 1,000 concurrent events ≈ `3.6 GB`).
  - Waiting room sorted set: `100K users × ~80 B ≈ 8 MB`.
- **Database Sizing:** Only finalized holds (`~10K rows`) and confirmed orders (`~10K rows`) hit PostgreSQL during the rush.

---

## 3. High-Level Architecture

```mermaid
flowchart LR
    Users["100K+ Concurrent Buyers"] --> CDN["CDN + WAF + Bot Defense<br/>(Cached Seat Map, 1s TTL)"]
    CDN -->|"Not admitted"| VWR["Virtual Waiting Room<br/>(Redis ZSET + Token Mint)"]
    CDN -->|"Valid Queue JWT"| GW["API Gateway<br/>(Rate Limit + JWT Verify)"]

    VWR -.->|"Token Drip (e.g., 500/s)"| Users
    GW --> Book["Booking Service<br/>(Stateless)"]

    Book -->|"1. Atomic Hold + Lease"| Redis[("Redis Cluster<br/>(Lua Hold + Fencing Seq)")]
    Book -->|"2. Durable Reservation"| PG[("PostgreSQL<br/>(UNIQUE + CAS Guard)")]
    Book -->|"3. Create PaymentIntent"| Pay["Payment Service"]

    PG -->|"Outbox CDC"| Kafka["Apache Kafka"]
    Kafka --> MapBuilder["Seat Map Projector<br/>(Updates CDN / Redis Bitmap)"]
    Kafka --> Email["Ticket Delivery<br/>(PDF + Signed QR)"]

    Sweeper["Expiry Sweeper Worker<br/>(Redis ZSET / DB Scan)"] -->|"Reclaim Unpaid Holds"| PG
    Sweeper --> Redis
```

### Defense-in-Depth Funnel (Why Databases Never Melt)
1. **Layer 1 — CDN & Static Edge:** Absorbs `95%+` of refresh traffic (HTML/JS/assets + micro-cached seat map snapshots).
2. **Layer 2 — Virtual Waiting Room:** Converts an uncontrolled thundering herd into a steady, tunable admission rate (`N` signed JWT passes/sec).
3. **Layer 3 — Redis Atomic Pre-Lock:** Filters `99%` of losing hold attempts in `< 1 ms` memory ops before touching PostgreSQL.
4. **Layer 4 — PostgreSQL Source of Truth:** Enforces final hard uniqueness (`UNIQUE` constraint + fencing token) so even Redis failover **cannot** cause double-booking.

---

## 4. End-to-End Sequence Flow (Hold → Checkout → Expiry/Confirm)

```mermaid
sequenceDiagram
    autonumber
    participant U as Buyer
    participant V as Waiting Room
    participant B as Booking Service
    participant R as Redis (Lua)
    participant DB as PostgreSQL
    participant P as Payment Service

    U->>V: Join Queue (event_id)
    V-->>U: Queue Position #4,120 (SSE / Poll)
    V-->>U: Admitted! Signed Queue JWT (exp: 10m)

    U->>B: POST /v1/events/{e}/holds (seat_ids, Queue JWT)
    B->>R: EVALSHA atomic_hold.lua (event, seats, user, ttl=600s)
    alt Any seat already HELD or SOLD
        R-->>B: FAIL (conflict_seats)
        B-->>U: 409 Conflict ("Seat taken, pick another")
    else All seats AVAILABLE
        R-->>B: OK + fencing_token=90421 + hold_id
        B->>DB: TX: Insert hold + CAS UPDATE seats<br/>SET state='HELD', hold_id, fencing_token=90421<br/>WHERE state='AVAILABLE'
        alt DB conflict (e.g., after Redis failover)
            DB-->>B: 0 rows updated
            B->>R: Release Redis lock (rollback)
            B-->>U: 409 Conflict
        else DB committed
            B-->>U: 201 Created (hold_id, expires_at)
        end
    end

    U->>B: POST /v1/bookings/confirm (hold_id, payment_token)
    B->>P: Charge(amount, Idempotency-Key=hold_id)
    P-->>B: CAPTURED
    B->>DB: TX: Verify hold_id & fencing_token & now() < expires_at<br/>UPDATE seats='SOLD', insert ticket + outbox
    B-->>U: 200 OK (Signed QR Ticket)
```

---

## 5. Seat & Hold State Machine

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> HELD: Atomic Lua + DB CAS (TTL 10m)
    HELD --> AVAILABLE: User Release OR Expiry Sweeper
    HELD --> PAYMENT_PENDING: Checkout Started
    PAYMENT_PENDING --> SOLD: Payment Captured (valid fencing token)
    PAYMENT_PENDING --> AVAILABLE: Payment Failed / Hard Timeout
    SOLD --> REFUNDED: Refund / Cancellation
    REFUNDED --> AVAILABLE: Optional Resale Release
```

### Handling Late Payment After Hold Expiry (Classic Edge Case!)
Suppose Buyer A's `10m` hold expires at `10:00:00`, the sweeper returns the seat to `AVAILABLE` at `10:00:02`, Buyer B holds it at `10:00:03`, and Buyer A's slow PSP webhook arrives at `10:00:05`:
- **Solution — Fencing Token:** Confirmation SQL checks `WHERE hold_id = :hold_id AND fencing_token = :token AND state IN ('HELD','PAYMENT_PENDING')`.
- Buyer A's confirmation sees `0 rows updated` → **never steals Buyer B's seat**. Instead, it automatically triggers a compensating **auto-refund saga** + apology notification!

---

## 6. Concurrency Primitives & Storage Design

### Atomic Multi-Seat Hold (Redis Lua Script)
All-or-nothing hold for a group of seats (all keys share `{event_id}` hash tag to stay on the same Redis Cluster slot):

```lua
-- KEYS[1]: seat hash "evt:{e123}:seats"
-- KEYS[2]: fencing counter "evt:{e123}:fence"
-- KEYS[3]: expiry zset "evt:{e123}:expiries"
-- ARGV[1]: hold_id
-- ARGV[2]: now_epoch_ms
-- ARGV[3]: expires_epoch_ms
-- ARGV[4..N]: seat_ids

local now = tonumber(ARGV[2])
local exp = tonumber(ARGV[3])
local hold_id = ARGV[1]

-- Phase 1: Verify ALL requested seats are free (or expired)
for i = 4, #ARGV do
    local val = redis.call("HGET", KEYS[1], ARGV[i])
    if val ~= false then
        -- Format: "status|hold_id|expires_ms"
        local status, _, seat_exp = string.match(val, "([^|]+)|([^|]*)|(%d+)")
        if status == "SOLD" then
            return {0, "SOLD", ARGV[i]}
        end
        if status == "HELD" and tonumber(seat_exp) > now then
            return {0, "HELD", ARGV[i]}
        end
    end
end

-- Phase 2: All available -> mint monotonic fencing token & hold atomically
local fence = redis.call("INCR", KEYS[2])
for i = 4, #ARGV do
    local entry = "HELD|" .. hold_id .. "|" .. ARGV[3]
    redis.call("HSET", KEYS[1], ARGV[i], entry)
end
redis.call("ZADD", KEYS[3], exp, hold_id)

return {1, fence}
```

### PostgreSQL Hard-Constraint Schema (Source of Truth)
```sql
CREATE TABLE event_seats (
    event_id        UUID        NOT NULL,
    seat_id         VARCHAR(32) NOT NULL,
    section         VARCHAR(16) NOT NULL,
    price_minor     BIGINT      NOT NULL,
    state           VARCHAR(16) NOT NULL CHECK (state IN ('AVAILABLE','HELD','PAYMENT_PENDING','SOLD')),
    hold_id         UUID,
    fencing_token   BIGINT      NOT NULL DEFAULT 0,
    hold_expires_at TIMESTAMPTZ,
    PRIMARY KEY (event_id, seat_id)
);

CREATE TABLE seat_holds (
    hold_id         UUID        PRIMARY KEY,
    event_id        UUID        NOT NULL,
    user_id         UUID        NOT NULL,
    fencing_token   BIGINT      NOT NULL,
    status          VARCHAR(16) NOT NULL CHECK (status IN ('ACTIVE','CONFIRMED','EXPIRED','RELEASED')),
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_active_holds_expiry ON seat_holds (expires_at) WHERE status = 'ACTIVE';

-- Final confirmed booking: unique guard prevents double-selling an active seat
CREATE TABLE confirmed_tickets (
    id              UUID        PRIMARY KEY,
    event_id        UUID        NOT NULL,
    seat_id         VARCHAR(32) NOT NULL,
    hold_id         UUID        NOT NULL REFERENCES seat_holds(hold_id),
    user_id         UUID        NOT NULL,
    payment_id      UUID        NOT NULL UNIQUE,
    qr_signature    VARCHAR(128) NOT NULL, -- Ed25519 / HMAC signed payload
    issued_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (event_id, seat_id)
);
```

### Pooled Flash-Sale Variant (Single Hot SKU Counter)
For `50,000` buyers fighting over `1,000` identical phones (no seat map):
- **Key Sharding (Inventory Bucketing):** Split stock `1,000` across `20` Redis/DB shards (`sku:123:bucket:{0..19}` = `50` each).
- Buyer randomly picks a bucket; if empty, falls back to another non-empty bucket via bitmap index → eliminates single-row/single-key hotspot (`20×` higher throughput).

---

## 7. Failure Modes & Mitigation Matrix

| Failure Scenario | Impact | Mitigation |
| :--- | :--- | :--- |
| **Scalper bots flooding queue** | Legit fans locked out | WAF JS challenge + Turnstile + device fingerprint + per-account purchase cap |
| **Redis master fails mid-drop** | Lost ephemeral locks | PostgreSQL `WHERE state='AVAILABLE'` + `UNIQUE(event_id, seat_id)` still guarantees `0` oversells; async warm-rebuild Redis from DB |
| **Abandoned carts lock seats** | Lost ticket revenue | Redis `ZSET` expiry sweeper + DB index `WHERE status='ACTIVE'` runs every `1–2s` |
| **Late payment after TTL expiry** | Paid user has no seat | Fencing token rejects stale write; triggers automated refund + alert |
| **Seat map DB overload** | Cascading timeouts | Micro-cached CDN JSON/bitmap refreshed asynchronously via Kafka projector |
| **Database deadlock on multi-seat hold** | Failed valid orders | Sort `seat_ids` lexicographically before locking in PostgreSQL (`SELECT ... ORDER BY seat_id FOR UPDATE`) |

---

## 8. Key Architectural Trade-offs

| Decision | Chosen Approach | Why Not the Alternative |
| :--- | :--- | :--- |
| Traffic Shock Absorber | Virtual Waiting Room + Queue JWT | **Pure HTTP autoscaling:** Databases cannot autoscale from `500 → 100K RPS` in 2 seconds |
| Lock Coordination | Redis Lua pre-filter + DB Fencing Token | **Redlock alone:** Clock skew / GC pauses can still cause split-brain double-bookings |
| Lock Contention Strategy | Sorted row order + `SKIP LOCKED` where applicable | **Global event lock:** Serializes entire stadium to ~50 TPS |
| Seat Map Freshness | `1s` eventual cached bitmap | **Direct DB query per user refresh:** Instant collapse under F5 storms |

---

<div align="center">
  <sub>← <a href="./01-payment-ledger-platform.md">01. Payment & Ledger</a> · <a href="./README.md">All Blueprints</a> · Next: <a href="./03-distributed-rate-limiter.md">03. Global Distributed Rate Limiter →</a></sub>
</div>
