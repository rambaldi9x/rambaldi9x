# 05. Multi-Channel Event-Driven Notification Platform

> **Reference Grade:** Uber / Airbnb / Notification-as-a-Service (NaaS) Engine  
> **Primary Guarantees:** OTP (`P0`) never blocked by Marketing (`P2`) · Zero spam storms · Survive third-party SMS/Email provider outages

---

## 1. Requirements, Non-Goals & SLOs

### Functional Requirements
- Unified ingestion API & Kafka event interface across **5 channels**: `Push (APNs/FCM)`, `SMS`, `Email`, `In-App Inbox`, and `Outbound Webhooks`.
- **Priority isolation** separating critical transactional alerts (`P0`: OTP, fraud, payment receipt) from bulk campaigns (`P2`: newsletters, promos).
- Centralized **user preference engine** (opt-out channels, locale, quiet hours / DND timezone-aware deferrals, digest batching).
- **Frequency capping & deduplication** so retry loops never text a user 20 times.
- Multi-provider failover (e.g., Twilio → Vonage/AWS SNS) with circuit breakers and cost-aware routing.
- Cryptographically signed **outbound webhooks** (`HMAC-SHA256`) with exponential retry & Dead-Letter Queue (DLQ) replay.

### Non-Functional Requirements & SLOs
| Priority Tier | Channel Examples | Latency SLO (`p99`) | Delivery Success Target |
| :--- | :--- | :---: | :---: |
| **P0 (Critical)** | OTP, 2FA, Security Alert | **`< 2 s`** | `99.99%` (auto multi-vendor failover) |
| **P1 (Transactional)** | Order Confirm, Receipt, Ride Arrival | **`< 15 s`** | `99.95%` |
| **P2 (Bulk / Marketing)** | Digests, Promos, Weekly Summary | **`< 15 min`** | `99.5%` (rate-shaped to protect vendors) |

---

## 2. Back-of-the-Envelope Capacity Estimation

- **Daily Volume:** `200M notifications/day` (`~100M Push`, `60M Email`, `20M In-App`, `15M Webhooks`, `5M SMS`).
- **Average Rate:** `~2,300 msg/s`; **Peak Bulk Campaign Burst:** `50,000 msg/s` queued simultaneously!
- **Why Isolation Is Mandatory:** Without separate Kafka topics and worker pools, a `5M`-user promo blast (`P2`) takes `10+ minutes` and starves a user's `P0` login OTP sitting behind it in the same FIFO queue!
- **Storage Sizing (90 days hot delivery logs):**
  - `200M/day × 90 days × ~400 B` ≈ **`7.2 TB`** in ClickHouse / partitioned PostgreSQL (compressed ~3–5× in ClickHouse ≈ `1.8 TB`), archived to S3 Parquet for compliance.

---

## 3. High-Level Architecture

```mermaid
flowchart LR
    Prod["Upstream Services<br/>(Auth, Payment, Orders)"] -->|"REST or Kafka Event"| Ingest["Notification API / Orchestrator<br/>(Schema Validation + Dedup)"]

    Ingest --> Pref["Policy Engine<br/>• User Preferences<br/>• Quiet Hours (TZ)<br/>• Freq Cap (Redis)<br/>• Template Render (i18n)"]

    Pref -->|"P0 Critical"| KP0[["Kafka: notif.p0.*"]]
    Pref -->|"P1 Transactional"| KP1[["Kafka: notif.p1.*"]]
    Pref -->|"P2 Bulk / Promo"| KP2[["Kafka: notif.p2.*"]]
    Pref -.->|"Deferred (DND)"| Sched[("Delayed Scheduler<br/>(DB / Timer Wheel)")]
    Sched -.-> Ingest

    KP0 --> WPush["Dedicated P0 Worker Pools<br/>(Push / SMS / Email)"]
    KP1 --> WStd["P1 Worker Pools"]
    KP2 --> WBulk["P2 Rate-Shaped Workers"]

    WPush --> Router["Vendor Router<br/>(Circuit Breaker + Health Score)"]
    WStd --> Router
    WBulk --> Router

    Router --> Ext1["APNs / FCM"]
    Router --> Ext2["Twilio / SNS (SMS)"]
    Router --> Ext3["SES / SendGrid (Email)"]
    Router --> Ext4["Customer Webhook<br/>(HMAC-SHA256)"]

    Ext2 -.->|"5xx / 429"| Retry[["Retry Topics<br/>(10s -> 1m -> 10m -> 1h)"]]
    Retry -.-> Router
    Retry -.->|"Max Attempts"| DLQ[["Dead-Letter Queue<br/>+ Replay Console"]]

    Router --> OLAP[("Delivery Log & Analytics<br/>(ClickHouse + PostgreSQL)")]
```

---

## 4. End-to-End Flow (Idempotency, Quiet Hours & Vendor Failover)

```mermaid
sequenceDiagram
    autonumber
    participant S as Order Service
    participant I as Notification Hub
    participant R as Redis (Dedup + Cap)
    participant P as Prefs / Template DB
    participant K as Kafka (notif.p1.sms)
    participant W as SMS Worker
    participant V1 as Primary SMS (Twilio)
    participant V2 as Fallback SMS (SNS)

    S->>I: POST /v1/notifications (dedup_key: "ord_778:shipped")
    I->>R: SET notif:dedup:ord_778:shipped 1 NX EX 86400
    alt Duplicate key exists
        R-->>I: NIL
        I-->>S: 202 Accepted (duplicate_ignored=true)
    else First seen
        I->>P: Load user prefs, timezone, locale & active template v4
        alt User opted out OR quiet hours active (non-P0)
            I-->>S: 202 Accepted (suppressed or scheduled_for)
        else Frequency cap OK & allowed
            I->>K: Enqueue rendered task + trace_id
            I-->>S: 202 Accepted (notification_id)
        end
    end

    K->>W: Consume task
    W->>V1: Send SMS (timeout 2s)
    alt Vendor 1 returns 503 / Circuit Open
        V1--xW: Error / Timeout
        W->>V2: Failover Send SMS
        V2-->>W: 200 OK (provider_msg_id)
    else Vendor 1 OK
        V1-->>W: 200 OK (provider_msg_id)
    end
    W->>R: Record delivery state + metrics
```

---

## 5. Data Model & Outbound Webhook Security

### Core Schema (PostgreSQL — Control Plane & Audit)
```sql
CREATE TABLE notification_templates (
    id              UUID        PRIMARY KEY,
    template_key    VARCHAR(64) NOT NULL, -- 'auth.otp.login'
    channel         VARCHAR(16) NOT NULL, -- 'SMS','EMAIL','PUSH','IN_APP','WEBHOOK'
    locale          VARCHAR(10) NOT NULL, -- 'en-US','vi-VN'
    version         INT         NOT NULL,
    subject_tpl     TEXT,
    body_tpl        TEXT        NOT NULL,
    is_active       BOOLEAN     NOT NULL DEFAULT false,
    UNIQUE (template_key, channel, locale, version)
);

CREATE TABLE user_preferences (
    user_id         UUID        NOT NULL,
    category        VARCHAR(32) NOT NULL, -- 'MARKETING','TRANSACTIONAL','SECURITY'
    channel         VARCHAR(16) NOT NULL,
    enabled         BOOLEAN     NOT NULL,
    timezone        VARCHAR(40) NOT NULL DEFAULT 'UTC',
    quiet_start     TIME,                 -- e.g. 22:00 (ignored for SECURITY/P0)
    quiet_end       TIME,                 -- e.g. 07:30
    PRIMARY KEY (user_id, category, channel)
);

CREATE TABLE notification_tasks (
    id              UUID        PRIMARY KEY,
    dedup_key       VARCHAR(160) NOT NULL UNIQUE,
    user_id         UUID,
    priority        CHAR(2)     NOT NULL CHECK (priority IN ('P0','P1','P2')),
    channel         VARCHAR(16) NOT NULL,
    status          VARCHAR(20) NOT NULL, -- 'QUEUED','DEFERRED','SENT','DELIVERED','FAILED','DLQ'
    attempt_count   SMALLINT    NOT NULL DEFAULT 0,
    provider        VARCHAR(32),
    provider_ref    VARCHAR(128),
    scheduled_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### HMAC-SHA256 Signed Outbound Webhook (Anti-Spoofing & Replay Protection)
```http
POST https://merchant.example.com/webhooks/events
Content-Type: application/json
X-Event-Id: evt_01J9ABC...
X-Webhook-Timestamp: 1749991240
X-Webhook-Signature: t=1749991240,v1=5d41402abc4b2a76b9719d911017c592...

{ "event_type": "order.shipped", "order_id": "ord_778" }
```
- Signature computed as `HMAC-SHA256(webhook_secret, timestamp + "." + raw_body)`.
- **SSRF Protection on Webhook Dispatchers:** Block RFC1918 private IPs (`10.0.0.0/8`, `127.0.0.1`, `169.254.169.254` cloud metadata!), resolve DNS right before connect, disallow unsafe redirects, enforce strict `5 s` connect+read timeout.

---

## 6. Retry Policy, Frequency Capping & Token Protection

### Tiered Non-Blocking Retry Schedule (Kafka Retry Topics)
Instead of blocking a worker thread with `Thread.sleep()`, route failed messages to dedicated delay topics:
- `retry.10s` → `retry.1m` → `retry.10m` → `retry.1h` → **`dlq.notifications`** (alerts on-call + 1-click UI replay after vendor recovery).
- **Non-retryable errors (`400 Bad Request`, `Invalid Device Token`, `Hard Bounce Email`):** Fail fast immediately — mark device token inactive / suppress bounced email to protect sender reputation!

### Frequency Capping (Anti-Spam Redis Counter)
```text
cap:{user_id}:{category}:1h   -> INCR + EXPIRE 3600   (e.g., max 3 promo pushes/hr)
cap:{user_id}:{category}:24h  -> INCR + EXPIRE 86400  (e.g., max 10 promo pushes/day)
```
*(Bypassed strictly for `P0` security/OTP events — separate anti-abuse IP/account rate limit applies there instead.)*

---

## 7. Failure Modes & Mitigation Matrix

| Failure Scenario | Impact | Mitigation |
| :--- | :--- | :--- |
| **Marketing blast spikes `5M` messages** | OTPs delayed by minutes | Strictly isolated Kafka topics + separate consumer groups & pod deployments (`P0`, `P1`, `P2`) |
| **Primary SMS vendor outage** | Failed login OTPs | Health-score router + circuit breaker swaps to secondary vendor within `< 10 s` |
| **Producer bug loops same event** | User spammed with 100 SMS | `dedup_key` (Redis NX + DB unique) + category frequency cap |
| **Customer webhook endpoint hangs** | Exhausts worker threads | Dedicated webhook bulkhead pool + `5 s` timeout + per-tenant auto-disable after `24h` continuous `5xx` |
| **Invalid/expired FCM tokens accumulate** | Wasted egress & slow batches | Prune tokens automatically on `UNREGISTERED` / `410 Gone` vendor callback |
| **Email IP reputation drops** | Emails hit spam folder | Dedicated IP pools separating transactional (`P0/P1`) vs marketing (`P2`), DKIM/SPF/DMARC, bounce suppression |

---

## 8. Observability & FinOps Controls

- **Golden Metrics:** `notif_end_to_end_latency_seconds{priority,channel}`, `notif_delivery_rate{provider,country}`, `notif_dlq_depth`, `notif_suppressed_total{reason=opt_out|freq_cap|quiet_hours|dedup}`.
- **SMS FinOps Guardrail:** SMS costs `100×–1000×` more than Push! Track **cost-per-country** and trigger **SMS pumping / toll-fraud detection** alert if OTP volume to a single ASN/prefix spikes `5×` baseline.

---

<div align="center">
  <sub>← <a href="./04-realtime-chat-presence.md">04. Real-Time Chat & Presence</a> · <a href="./README.md">All Blueprints</a> · Next: <a href="./06-ai-hybrid-rag-platform.md">06. Enterprise AI-Native Hybrid RAG →</a></sub>
</div>
