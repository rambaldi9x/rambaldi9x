# End-to-End System Design Blueprints

> Production-grade, vendor-neutral architecture blueprints written from a **Senior Software Engineer & Solutions Architect** perspective. Every blueprint covers **requirements & SLOs, back-of-the-envelope capacity math, component topology, sequence flows, state machines, storage schemas, API contracts, concurrency & consistency guarantees, failure modes, security, and observability**.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/system-designs-overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/system-designs-overview-light.svg" />
    <img width="100%" src="../../assets/system-designs-overview-light.svg" alt="End-to-End Production Reference Topology" />
  </picture>
</div>

---

## Blueprint Catalog

| # | System | Core Engineering Problem | Key Patterns & Mechanisms | Primary Stores & Bus | Consistency Model | Target Scale & SLO |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **[Payment Processing & Double-Entry Ledger](./01-payment-ledger-platform.md)** | Zero duplicate charges, mathematical balance integrity, ambiguous gateway timeouts | Idempotency State Machine · Double-Entry Immutable Ledger · Transactional Outbox + CDC · Orchestration Saga · Automated Reconciliation | PostgreSQL · Kafka (KRaft) · Redis | Strong (ACID local TX) + Eventual cross-service | `5K TPS` peak · `99.99%` availability · `0` unbalanced postings |
| **02** | **[High-Concurrency Flash-Sale & Seat Booking](./02-high-concurrency-booking.md)** | Extreme hot-key contention (`100K` users vs `1K` seats), zero overselling, fair queueing | Virtual Waiting Room · Atomic Redis Lua Hold + TTL Lease · Fencing Tokens · Optimistic/Pessimistic DB Guard · Expiry Sweeper | Redis Cluster · PostgreSQL · Kafka | Strong on final reservation commit | `100K+` waiting users · `p99 < 150ms` hold · `0` double-bookings |
| **03** | **[Global Distributed Rate Limiter & API Gateway](./03-distributed-rate-limiter.md)** | Enforce fair quotas globally in `< 3ms` without turning Redis into a single point of failure | Token Bucket & Sliding Window Counter · Redis Cluster Lua + `{hash_tags}` · `EVALSHA` · L1+L2 Hybrid · Fail-Open/Closed · Multi-Region Partitioning | Redis Cluster · Envoy/Gateway | Eventual / Tunable local burst | `1M+ RPS` aggregate · `p99 < 3ms` overhead · `99.995%` uptime |
| **04** | **[Real-Time Chat & Multi-Device Presence](./04-realtime-chat-presence.md)** | Millions of concurrent long-lived sockets, low-latency fan-out, offline sync & multi-device dedup | Stateful WebSocket Gateway · Redis Set Session Registry · Heartbeat Presence · Hybrid Fan-out (Write/Read) · Bucketed Time-Series · Cursor Sync | ScyllaDB/Cassandra · Redis · Kafka/NATS | Causal per conversation (`LOCAL_QUORUM`) | `10M` concurrent WS · `p99 < 100ms` delivery · `0` lost acked msgs |
| **05** | **[Multi-Channel Event-Driven Notification Hub](./05-event-driven-notification.md)** | Deliver OTPs in seconds without marketing storms, survive provider outages, prevent spam | Priority Isolation (`P0/P1/P2`) · Preference & Quiet-Hour Engine · Dedup Key · Provider Router + Circuit Breaker · HMAC Webhooks · Retry/DLQ | Kafka · PostgreSQL · Redis · ClickHouse | At-least-once delivery + Idempotent dedup | `50K msg/s` burst · `P0 < 2s p99` · `99.95%` delivery rate |
| **06** | **[Enterprise AI-Native Hybrid RAG & Search](./06-ai-hybrid-rag-platform.md)** | Grounded low-hallucination answers, strict ACL enforcement, cost & latency control at scale | Dual Ingestion Pipeline · Semantic Cache · Hybrid BM25 + Vector HNSW + RRF · Cross-Encoder Rerank · SLM/Frontier Router · FinOps Metering | pgvector/Qdrant · OpenSearch · Redis · S3 | Eventual index freshness (`< 60s`) | `1K QPS` · `TTFT < 800ms` · `< 500ms` cache hit · Token budget cap |

---

## Cross-System Pattern Matrix

| Distributed Pattern | 01 Payment | 02 Booking | 03 Rate Limit | 04 Chat | 05 Notify | 06 AI RAG |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Idempotency Keys** | Primary | Primary | — | Client msg ID | Primary | Query hash |
| **Transactional Outbox + CDC** | Primary | Primary | — | Optional | Primary | Index sync |
| **Saga / Compensating Actions** | Primary | Primary | — | — | — | — |
| **Atomic Redis Lua Script** | Lock | Primary | Primary | Presence | Rate cap | Cache check |
| **Fencing Tokens / CAS Version** | Optimistic | Primary | — | Seq cursor | — | — |
| **Dead-Letter Queue (DLQ) & Replay** | Primary | Expiry | — | Offline | Primary | Ingest retry |
| **Circuit Breaker & Graceful Degradation** | Gateway | Queue shed | Fail-open/closed | Push fallback | Provider swap | Model fallback |
| **HMAC / Cryptographic Verification** | Webhook | Signed ticket | API key | E2EE ready | Outbound hook | Guardrails |
| **OpenTelemetry & SLI/SLO Budgets** | Primary | Primary | Primary | Primary | Primary | + FinOps |

---

## Shared Architecture Baseline & Estimation Reference

### Common Back-of-the-Envelope Latency & Throughput Reference

| Operation | Typical Latency | Notes for Sizing |
| :--- | :--- | :--- |
| L1 in-process cache hit | `~100 ns – 1 µs` | Local token bucket, hot config, JWKS keys |
| Redis intra-AZ round trip | `~0.5 – 1.5 ms` | Single-threaded Lua atomic scripts; target `< 1 ms` CPU time |
| PostgreSQL indexed point lookup | `~1 – 5 ms` | Connection-pooled (`HikariCP` / `PgBouncer`); keep TX short |
| Kafka producer ack (`acks=all`, intra-AZ) | `~3 – 10 ms` | Batched with `linger.ms=5–20`, `snappy`/`lz4` compression |
| Cross-AZ RTT | `~1 – 2 ms` | Factor into synchronous quorum writes (`LOCAL_QUORUM`) |
| Cross-region RTT (US ↔ EU / SG ↔ JP) | `~70 – 150 ms` | Never put global synchronous locks on hot user paths |
| External Payment / SMS API call | `~150 ms – 3 s+` | Always isolate with bulkhead, strict timeout & async reconciliation |
| LLM Frontier TTFT (first token) | `~400 ms – 2 s` | Stream via SSE; route simple prompts to cache / SLM |

### Quick Sizing Conversions

- `1 day = 86,400 seconds ≈ 10^5 s` (`1M req/day ≈ 12 avg RPS`, plan peak at `3× – 10×` average)
- `100M req/day ≈ 1,150 avg RPS` (`~5,000 – 12,000 peak RPS`)
- `1 KB × 1M messages/day ≈ 1 GB/day ≈ 365 GB/year` (before replication factor `RF=3` and indexes)

---

## How Each Blueprint Is Structured

1. **Scope, Non-Goals & SLOs** — Functional/non-functional requirements and measurable targets.
2. **Capacity Estimation** — Explicit QPS, storage, bandwidth, and memory math.
3. **High-Level Architecture** — End-to-end Mermaid component topology.
4. **Core Flows & Sequence Diagrams** — Happy paths, retries, timeouts, and edge cases.
5. **State Machines & Data Modeling** — Exact SQL/CQL/NoSQL schemas, indexes, and invariants.
6. **API & Event Contracts** — Key REST/gRPC/WebSocket endpoints and Kafka event envelopes.
7. **Concurrency, Reliability & Failure Modes** — Concrete failure matrix (`Failure → Impact → Mitigation`).
8. **Security, Observability & FinOps** — Threat controls, golden signals, alerts, and cost levers.
9. **Design Trade-offs & Alternatives** — Why one option was chosen over another.

---

<div align="center">
  <sub>← Back to Profile: <a href="../../README.md">English</a> · <a href="../../README.vi.md">Tiếng Việt</a></sub>
</div>
