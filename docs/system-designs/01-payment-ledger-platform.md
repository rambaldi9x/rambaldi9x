# 01. Payment Processing & Double-Entry Ledger Platform

> **Reference Grade:** Stripe / Adyen-style PSP & Marketplace Core  
> **Primary Guarantees:** Exactly-once financial effect · Mathematical ledger balance (`SUM(DEBIT) == SUM(CREDIT)`) · Zero silent money loss under ambiguous network timeouts

---

## 1. Requirements, Non-Goals & SLOs

### Functional Requirements
- Accept payment intents (authorize, capture, void, refund, chargeback/reversal) with multi-currency minor units.
- Enforce strict client-side **idempotency** across retries, mobile reconnects, and duplicate webhooks.
- Maintain an **immutable, append-only double-entry ledger** supporting split settlements (customer → merchant payable + platform fee + tax).
- Integrate with multiple external Payment Service Providers (PSPs / acquirers) with automatic routing and fallback.
- Perform automated **3-way reconciliation** between internal ledger, PSP settlement reports, and bank statements.

### Non-Functional Requirements & SLOs
| Metric | Target |
| :--- | :--- |
| Availability (Payment Ingestion API) | `99.99%` (`<= 52.6 min/year` downtime) |
| Latency (Auth Submit, excl. PSP RTT) | `p95 < 80 ms`, `p99 < 200 ms` |
| End-to-End Auth Latency (incl. PSP) | `p95 < 1.8 s`, hard timeout `5.0 s` |
| Financial Correctness | `0` unbalanced journals · `0` double charges |
| RPO / RTO | `RPO = 0` (sync standby replication) · `RTO < 15 min` |
| Audit Retention | `7–10 years` immutable WORM archive (S3 Object Lock) |

### Non-Goals
- Cardholder PAN storage inside core app DB (delegated to PCI-DSS Level 1 tokenization vault / PSP SDK).
- Real-time FX treasury hedging engine (FX quotes consumed as immutable locked snapshots).

---

## 2. Back-of-the-Envelope Capacity Estimation

- **Volume:** `100M payments/month` ≈ `3.3M payments/day` ≈ `38 avg TPS`.
- **Peak Factor:** `20×` flash/payday peak + retries/webhooks → design for **`1,000–5,000 peak TPS`**.
- **Ledger Amplification:** 1 payment generates `1 journal` + `3–4 postings` (buyer receivable, merchant payable, platform fee, PSP clearing) + `1 outbox event` ≈ **`15K–20K rows/sec` peak writes** during bursts.
- **Storage Growth (1 year, before indexes & `RF=3`):**
  - `payments`: `~500 B × 1.2B/yr ≈ 600 GB/yr`
  - `ledger_entries`: `~250 B × 4.2B/yr ≈ 1.05 TB/yr` (partitioned monthly by `created_at`)
  - `idempotency_keys`: retained `72h` hot in PostgreSQL/Redis (`~10M active keys × 2 KB ≈ 20 GB`)
- **Hot Account Contention:** A single `platform_fee_revenue` or `psp_clearing` account receives every transaction! **Solution:** Never store a single mutable `balance` row locked per TX — append immutable postings and compute balances via sharded sub-accounts or asynchronous materialized rollups.

---

## 3. High-Level Architecture

```mermaid
flowchart LR
    Client["Client App / Checkout"] -->|"HTTPS + Idempotency-Key"| APIGW["API Gateway<br/>(mTLS, WAF, Rate Limit)"]
    APIGW --> Orch["Payment Orchestrator<br/>(Saga State Machine)"]

    subgraph CoreTx["Core Payment Boundary (ACID)"]
        Orch --> Idem[("Idempotency Store<br/>(PostgreSQL)")]
        Orch --> PayDB[("Payments + Ledger<br/>+ Outbox (PostgreSQL)")]
    end

    Orch --> Risk["Fraud & Risk Engine<br/>(Score < 200ms)"]
    Orch --> Router["PSP Router<br/>(Circuit Breaker + Vault)"]
    Router --> PSP1["Primary PSP"]
    Router --> PSP2["Fallback PSP"]

    PSP1 -.->|"Signed Webhook (HMAC)"| WH["Webhook Ingestor"]
    PSP2 -.->|"Signed Webhook (HMAC)"| WH
    WH --> PayDB

    PayDB -->|"WAL Stream"| CDC["Debezium CDC"]
    CDC --> Kafka["Apache Kafka (KRaft)"]
    Kafka --> Notify["Merchant Webhooks<br/>& Notifications"]
    Kafka --> Recon["Reconciliation Engine<br/>(3-Way Match)"]
    Kafka --> OLAP["ClickHouse / S3 WORM<br/>(Analytics & Audit)"]
```

### Why This Topology Works
- **No Dual-Write Bugs:** Payment state, balanced ledger postings, and outbound domain events commit in **one PostgreSQL local ACID transaction**.
- **External PSP Calls Never Hold DB Locks:** External network I/O happens strictly *outside* database transactions, guarded by an explicit state transition (`INITIATED → AUTHORIZING → AUTHORIZED | UNKNOWN`).
- **PCI Isolation:** Raw card numbers stay inside client-side PSP SDK / isolated tokenization vault; core services only see opaque `pm_tok_xxx` references.

---

## 4. End-to-End Sequence Flow (Happy Path + Timeout Recovery)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant O as Payment Orchestrator
    participant DB as PostgreSQL (TX + Outbox)
    participant P as External PSP
    participant K as Kafka (via CDC)

    C->>O: POST /v1/payments (Idempotency-Key: idem_123)
    O->>DB: BEGIN TX: Insert idempotency_key (PROCESSING)<br/>Check payload SHA-256 hash
    alt Duplicate key with SAME hash
        DB-->>O: Existing status / cached response
        O-->>C: 200 OK (cached) or 409 Conflict (still in-flight)
    else Duplicate key with DIFFERENT hash
        O-->>C: 422 Unprocessable Entity (key reuse mismatch)
    else New request
        O->>DB: Insert payment (state=CREATED) + outbox event; COMMIT
    end

    O->>DB: Update payment (state=AUTHORIZING, attempt=1); COMMIT
    O->>P: Authorize(amount, token, psp_idem_key=pay_id:1)

    alt PSP returns 200 APPROVED
        P-->>O: psp_ref, auth_code
        O->>DB: BEGIN TX: Update payment=AUTHORIZED<br/>Insert balanced journal + postings<br/>Insert outbox(PaymentAuthorized)<br/>Save idempotency response=COMPLETED; COMMIT
        O-->>C: 200 OK (AUTHORIZED)
    else PSP returns Network Timeout (AMBIGUOUS!)
        P--xO: Timeout after 5s
        O->>DB: Update payment=UNKNOWN + schedule verify job; COMMIT
        O-->>C: 202 Accepted (PENDING_CONFIRMATION)
        Note over O,P: Async reconciler calls GET /psp/payments/{psp_idem_key}<br/>NEVER blind-retry a charge with a new key!
    end

    DB-->>K: Debezium reads WAL -> publishes PaymentAuthorized
```

---

## 5. Payment State Machine

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> RISK_REJECTED
    CREATED --> AUTHORIZING
    AUTHORIZING --> AUTHORIZED
    AUTHORIZING --> DECLINED
    AUTHORIZING --> UNKNOWN: Network Timeout
    UNKNOWN --> AUTHORIZED: PSP Query / Webhook Confirms
    UNKNOWN --> DECLINED: PSP Confirms Failure
    AUTHORIZED --> CAPTURE_PENDING
    AUTHORIZED --> VOIDED: Cancel / Auth Expiry
    CAPTURE_PENDING --> CAPTURED
    CAPTURE_PENDING --> UNKNOWN
    CAPTURED --> PARTIALLY_REFUNDED
    CAPTURED --> REFUNDED
    PARTIALLY_REFUNDED --> REFUNDED
    CAPTURED --> DISPUTED: Chargeback
    DISPUTED --> CAPTURED: Won
    DISPUTED --> REFUNDED: Lost (Reversal Journal)
```

> **Invariant:** State transitions are executed with `WHERE id = :id AND state = :expected_state` (optimistic Compare-And-Swap) so concurrent webhook + API response races never corrupt the state machine.

---

## 6. Data Modeling & Double-Entry Ledger Schema (PostgreSQL)

> **Golden Rules:**
> 1. Never use `FLOAT` or `DOUBLE` for money — store integer minor units (`BIGINT`) + ISO-4217 `currency` + optional `scale`.
> 2. Never `UPDATE` or `DELETE` ledger rows — correct mistakes strictly via **compensating reversal journals**.
> 3. Every journal must satisfy `SUM(DEBIT) == SUM(CREDIT)` per currency before commit.

```sql
-- Idempotency table (prevents double execution & detects payload tampering)
CREATE TABLE idempotency_keys (
    tenant_id       UUID        NOT NULL,
    idem_key        VARCHAR(128) NOT NULL,
    request_hash    BYTEA       NOT NULL, -- SHA-256 of canonical request body
    status          VARCHAR(16) NOT NULL CHECK (status IN ('PROCESSING','COMPLETED','FAILED')),
    response_code   SMALLINT,
    response_body   JSONB,
    locked_until    TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, idem_key)
);

-- Payment order aggregate
CREATE TABLE payments (
    id              UUID        PRIMARY KEY,
    tenant_id       UUID        NOT NULL,
    merchant_id     UUID        NOT NULL,
    amount_minor    BIGINT      NOT NULL CHECK (amount_minor > 0),
    currency        CHAR(3)     NOT NULL,
    state           VARCHAR(24) NOT NULL,
    version         INT         NOT NULL DEFAULT 1,
    psp_provider    VARCHAR(32),
    psp_reference   VARCHAR(128) UNIQUE,
    psp_idem_key    VARCHAR(128) NOT NULL UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Double-entry ledger accounts (shard hot internal accounts e.g. fee_rev_00..fee_rev_15)
CREATE TABLE ledger_accounts (
    id              UUID        PRIMARY KEY,
    code            VARCHAR(64) NOT NULL UNIQUE, -- e.g. 'merchant:m1:payable:USD'
    account_type    VARCHAR(16) NOT NULL CHECK (account_type IN ('ASSET','LIABILITY','EQUITY','REVENUE','EXPENSE')),
    currency        CHAR(3)     NOT NULL,
    normal_side     VARCHAR(6)  NOT NULL CHECK (normal_side IN ('DEBIT','CREDIT'))
);

-- Immutable journal header
CREATE TABLE ledger_journals (
    id              UUID        PRIMARY KEY,
    payment_id      UUID        REFERENCES payments(id),
    event_type      VARCHAR(32) NOT NULL, -- 'AUTH_CAPTURE', 'REFUND', 'REVERSAL', 'PAYOUT'
    reverses_id     UUID        REFERENCES ledger_journals(id),
    currency        CHAR(3)     NOT NULL,
    idempotency_ref VARCHAR(128) NOT NULL UNIQUE,
    posted_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Immutable postings (partitioned monthly by posted_at)
CREATE TABLE ledger_entries (
    id              BIGSERIAL,
    journal_id      UUID        NOT NULL REFERENCES ledger_journals(id),
    account_id      UUID        NOT NULL REFERENCES ledger_accounts(id),
    direction       VARCHAR(6)  NOT NULL CHECK (direction IN ('DEBIT','CREDIT')),
    amount_minor    BIGINT      NOT NULL CHECK (amount_minor > 0),
    currency        CHAR(3)     NOT NULL,
    posted_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (id, posted_at)
) PARTITION BY RANGE (posted_at);

CREATE INDEX idx_ledger_account_time ON ledger_entries (account_id, posted_at DESC);

-- Transactional Outbox (read by Debezium CDC via PostgreSQL logical replication)
CREATE TABLE outbox_events (
    id              UUID        PRIMARY KEY,
    aggregate_type  VARCHAR(32) NOT NULL,
    aggregate_id    UUID        NOT NULL,
    event_type      VARCHAR(64) NOT NULL,
    payload         JSONB       NOT NULL,
    trace_id        VARCHAR(64),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Example Balanced Posting (`$100.00` capture with `2.9%` platform fee)
| Account | Direction | Amount (cents) | Meaning |
| :--- | :---: | :---: | :--- |
| `asset:psp_clearing:stripe:USD` | `DEBIT` | `10000` | Cash owed to platform by Stripe |
| `liability:merchant:m_42:payable:USD` | `CREDIT` | `9710` | Net amount owed to merchant |
| `revenue:platform_fee:shard_07:USD` | `CREDIT` | `290` | Platform take-rate revenue |
| **Total Check** | **BALANCED** | **`10000 == 10000`** | Enforced via domain code + DB deferred trigger |

---

## 7. API & Event Contracts

### Create & Confirm Payment
```http
POST /v1/payments
Authorization: Bearer <jwt>
Idempotency-Key: 9b2c1a0e-6b4d-4d5a-8e34-1f2e3d4c5b6a
Content-Type: application/json

{
  "merchant_id": "m_42",
  "amount_minor": 10000,
  "currency": "USD",
  "payment_method_token": "pm_tok_98f1a2",
  "capture_method": "AUTOMATIC",
  "metadata": { "order_id": "ord_7781" }
}
```

### Outbox → Kafka Event Envelope (`payments.events.v1`, key = `payment_id`)
```json
{
  "event_id": "evt_01J9XYZ...",
  "event_type": "payment.captured.v1",
  "occurred_at": "2026-06-15T08:12:44.102Z",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "partition_key": "pay_01J9XYW...",
  "data": {
    "payment_id": "pay_01J9XYW...",
    "merchant_id": "m_42",
    "amount_minor": 10000,
    "fee_minor": 290,
    "currency": "USD",
    "journal_id": "jrn_01J9XYW..."
  }
}
```

---

## 8. Failure Modes & Mitigation Matrix

| Failure Scenario | Risk / Impact | Mitigation |
| :--- | :--- | :--- |
| **Client retries after Wi-Fi drop** | Double charge | `Idempotency-Key` + SHA-256 body check returns original response |
| **PSP timeout (unknown outcome)** | Blind retry causes double debit | Move to `UNKNOWN`, query PSP with same `psp_idem_key`, reconcile asynchronously |
| **DB commits, broker crashes** | Missing downstream event | Transactional Outbox + Debezium reading PostgreSQL WAL |
| **Duplicate / out-of-order PSP webhook** | State regression (`CAPTURED → DECLINED`) | HMAC signature + timestamp replay window + CAS transition table |
| **Hot revenue account row lock** | TPS collapse | Shard internal ledger accounts (`00..15`) + async materialized snapshots |
| **Primary PSP outage (`5xx` spike)** | Checkout revenue loss | Circuit breaker shifts traffic to Secondary PSP for eligible BINs/currencies |
| **Ledger vs bank settlement mismatch** | Unaccounted cash drift | Daily automated 3-way reconciliation job alerts PagerDuty on `> $0.00` delta |

---

## 9. Security, Observability & Key Trade-offs

### Security Controls
- **Webhook Verification:** HMAC-SHA256 signature verified using constant-time comparison + `5 min` timestamp skew guard.
- **PCI Scope Minimization:** Zero raw PAN/CVV inside application logs, traces, or DB tables.
- **Auditability:** Immutable `ledger_journals` / `ledger_entries` + WORM archive + RBAC approval for manual reversal journals.

### Observability & Golden Signals
- **Metrics:** `payment_auth_success_rate{psp,currency}`, `payment_unknown_state_backlog`, `ledger_unbalanced_journal_count` (must stay `0`), `outbox_replication_lag_seconds`, `psp_latency_p99`.
- **Distributed Tracing:** OpenTelemetry `trace_id` propagated from HTTP edge → Outbox → Debezium → Kafka consumer → Merchant webhook.

### Key Architectural Trade-offs
| Decision | Chosen Approach | Alternative Rejected & Why |
| :--- | :--- | :--- |
| Cross-service TX | Orchestration Saga + Transactional Outbox | **2PC / XA:** Locks resources across network, kills availability on PSP latency |
| Primary DB | PostgreSQL (strict ACID, mature WAL/CDC) | **NoSQL eventual store:** Unacceptable for financial invariant enforcement |
| Balance Storage | Derived from immutable postings + periodic snapshots | **Mutable `UPDATE accounts SET balance = ...`:** Prone to race conditions & silent drift |
| Idempotency Retention | `72h` hot DB + unique `psp_idem_key` forever | **In-memory cache only:** Loses safety on Redis failover/eviction |

---

<div align="center">
  <sub>← <a href="./README.md">All System Design Blueprints</a> · Next: <a href="./02-high-concurrency-booking.md">02. High-Concurrency Flash-Sale & Seat Booking →</a></sub>
</div>
