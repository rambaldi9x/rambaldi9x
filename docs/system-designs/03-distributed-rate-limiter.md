# 03. Global Distributed Rate Limiter & API Gateway

> **Reference Grade:** Cloudflare / Stripe / Kong Edge Protection Layer  
> **Primary Guarantees:** `< 3 ms p99` overhead · Cluster-safe atomic Lua enforcement · Graceful fail-open/closed degradation

---

## 1. Requirements, Non-Goals & SLOs

### Functional Requirements
- Enforce tiered quotas across multiple dimensions: `IP`, `API key`, `user_id`, `tenant_id`, and `endpoint/HTTP method`.
- Support burst allowance (public APIs) **and** strict rolling limits (login/OTP/payment endpoints).
- Return standard headers (`RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`, `Retry-After`) on `200` and `429 Too Many Requests`.
- Support dynamic policy updates (rule reload in `< 5 s` without restarting gateway pods).

### Non-Functional Requirements & SLOs
| Metric | Target |
| :--- | :--- |
| Added Latency Overhead | `p95 < 1.5 ms`, `p99 < 3.0 ms` (intra-AZ) |
| Throughput | `1,000,000+ RPS` aggregate across edge cluster |
| Availability | `99.995%` (rate limiter outage must **never** kill all traffic) |
| Quota Accuracy | `<= 2%` drift in normal operation; tunable local sync for extreme burst |
| Memory per Active Key | `< 128 B` (auto-expired via TTL; zero memory leaks) |

### Non-Goals
- Full Layer-3/Layer-4 volumetric DDoS scrubbing (handled upstream by Anycast BGP / SYN proxy / WAF).

---

## 2. Algorithm Comparison & Selection

| Algorithm | Burst Handling | Memory / Key | Boundary Spike | Best Production Use Case |
| :--- | :--- | :---: | :---: | :--- |
| **Token Bucket** | Controlled burst up to `capacity` | `O(1)` (~2 ints) | None | **Default for public REST APIs** (allows legit client bursts) |
| **Leaky Bucket / GCRA** | Smooths output to constant rate | `O(1)` (1 float TAT) | None | Protecting fragile downstream legacy services / DBs |
| **Fixed Window Counter** | Doubles at window edges | `O(1)` (1 int) | **Up to `2×`!** | Coarse analytics/internal quotas only |
| **Sliding Window Log** | Exact rolling window | `O(N)` timestamps | None | Low-RPS high-security endpoints (OTP, password reset) |
| **Sliding Window Counter** | Approximate rolling weight | `O(1)` (2 ints) | Minimal (~0.1–1%) | High-RPS global quotas needing smoother enforcement |

> **Production Default:** Combine **Token Bucket** (or GCRA) for API bursts with **Sliding Window Counter** for strict auth/payment endpoints.

---

## 3. High-Level Architecture

```mermaid
flowchart LR
    Client["Clients / Apps"] --> Edge["Edge / API Gateway Fleet<br/>(Envoy / Spring Cloud Gateway)"]

    subgraph GW["Inside Each Gateway Pod"]
        Edge --> Local["L1 Local Limiter<br/>(In-Memory Token Bucket<br/>+ Circuit Breaker)"]
        Local --> Async["Rule Cache & Batch Syncer"]
    end

    Async -->|"Config Stream (gRPC)"| Control["Control Plane<br/>(Quota Rules DB + Validation)"]

    Local -->|"EVALSHA (Primary)<br/>Timeout: 5ms"| Redis[("Redis Cluster<br/>Sharded by {tenant:key}")]

    Redis -.->|"Timeout / 5xx"| Policy{"Endpoint Policy"}
    Policy -->|"Public Reads"| FailOpen["Fail-Open<br/>(Allow + Alert)"]
    Policy -->|"Auth / Payments"| FailClosed["Fail-Closed<br/>(Tight L1 Cap / 503)"]

    Local -->|"Allowed"| Up["Upstream Microservices"]
    Local -->|"Rejected"| R429["HTTP 429<br/>+ Retry-After"]
```

### Why Hybrid L1 + L2?
- Pure Redis fails if a single celebrity/bot hammers `500K RPS` against **one Redis shard** (hot-key saturation).
- **L1 Local Pre-Gate** absorbs obvious abusive floods right in pod RAM (`< 1 µs`), and optionally batches quota reservations (e.g., grab a lease of `10` tokens at a time from Redis for ultra-hot tenants).
- **Fail-Safe Mode** is configured *per route* — a Redis brownout degrades read APIs gently instead of causing a global site outage.

---

## 4. End-to-End Request Flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as API Gateway
    participant L1 as Local L1 Cache
    participant R as Redis Cluster Shard
    participant S as Upstream Service

    C->>G: GET /v1/orders (API Key: ak_live_77)
    G->>L1: Lookup rule (ak_live_77 -> 100 rps, burst 200)
    alt Already locally flagged as abusive (over hard L1 cap)
        L1-->>G: REJECT (0 Redis calls!)
        G-->>C: 429 Too Many Requests (Retry-After: 1)
    else Check global quota
        G->>R: EVALSHA sha_token_bucket 1 rl:{ak_live_77}:orders 200 100 <now_ms> 1
        alt Redis OK & allowed == 1
            R-->>G: {1, remaining=143, reset_ms=570}
            G->>S: Forward request
            S-->>G: 200 OK
            G-->>C: 200 OK + RateLimit-* headers
        else Redis OK & allowed == 0
            R-->>G: {0, remaining=0, retry_ms=10}
            G-->>C: 429 Too Many Requests + Retry-After
        else Redis timeout (> 5ms)
            G->>G: Check route fail mode + increment error metric
            G->>S: Fail-Open forward (public) OR local strict cap (auth)
        end
    end
```

---

## 5. Atomic Redis Cluster Lua Scripts

### Key Design (Preventing `CROSSSLOT` Errors)
Use Redis Cluster **hash tags** `{...}` so related keys for the same principal map to the same slot:
- `rl:{tenant_99}:api_orders`
- `rl:{tenant_99}:api_payments`

### A. Token Bucket (`token_bucket.lua`) — Loaded Once via `SCRIPT LOAD` → Executed via `EVALSHA`
```lua
-- KEYS[1]: bucket hash key, e.g. "rl:{user_42}:api"
-- ARGV[1]: capacity (max burst tokens)
-- ARGV[2]: refill_rate (tokens per second)
-- ARGV[3]: now_ms (current epoch milliseconds - from Redis TIME or gateway)
-- ARGV[4]: requested (cost of this request, usually 1; e.g. 5 for heavy search)

local key        = KEYS[1]
local capacity   = tonumber(ARGV[1])
local rate       = tonumber(ARGV[2])
local requested  = tonumber(ARGV[4])

-- Prefer Redis server TIME to avoid clock skew across gateway pods!
local time       = redis.call("TIME")
local now_ms     = (tonumber(time[1]) * 1000) + math.floor(tonumber(time[2]) / 1000)

local bucket     = redis.call("HMGET", key, "tokens", "ts")
local tokens     = tonumber(bucket[1])
local last_ts    = tonumber(bucket[2])

if tokens == nil or last_ts == nil then
    tokens  = capacity
    last_ts = now_ms
else
    local elapsed_sec = math.max(0, (now_ms - last_ts) / 1000.0)
    tokens  = math.min(capacity, tokens + (elapsed_sec * rate))
    last_ts = now_ms
end

local allowed    = 0
local retry_ms   = 0
if tokens >= requested then
    tokens  = tokens - requested
    allowed = 1
else
    local deficit = requested - tokens
    retry_ms = math.ceil((deficit / rate) * 1000)
end

local ttl_sec = math.max(1, math.ceil(capacity / rate) + 5)
redis.call("HMSET", key, "tokens", tostring(tokens), "ts", tostring(last_ts))
redis.call("EXPIRE", key, ttl_sec)

local reset_ms = math.ceil(((capacity - tokens) / rate) * 1000)
return { allowed, math.floor(tokens), reset_ms, retry_ms }
```

> **Clock Skew Safety:** Using `redis.call("TIME")` ensures all gateway nodes share one monotonic reference clock on that shard — no drift even if NTP drifts between pods!

### B. Sliding Window Counter (`sliding_window.lua`)
```lua
-- KEYS[1]: key prefix e.g. "sw:{user_42}:login"
-- ARGV[1]: limit (max requests per window)
-- ARGV[2]: window_sec (e.g. 60)

local time      = redis.call("TIME")
local now_sec   = tonumber(time[1])
local now_ms    = (now_sec * 1000) + math.floor(tonumber(time[2]) / 1000)
local win       = tonumber(ARGV[2])
local limit     = tonumber(ARGV[1])

local cur_bucket  = math.floor(now_sec / win)
local prev_bucket = cur_bucket - 1
local cur_key     = KEYS[1] .. ":" .. cur_bucket
local prev_key    = KEYS[1] .. ":" .. prev_bucket

local cur_count   = tonumber(redis.call("GET", cur_key) or "0")
local prev_count  = tonumber(redis.call("GET", prev_key) or "0")

local elapsed_in_cur = (now_ms % (win * 1000)) / (win * 1000.0)
local weighted       = math.floor(prev_count * (1.0 - elapsed_in_cur)) + cur_count

if weighted + 1 > limit then
    local retry_ms = (win * 1000) - (now_ms % (win * 1000))
    return { 0, 0, retry_ms }
end

local new_cur = redis.call("INCR", cur_key)
if new_cur == 1 then
    redis.call("EXPIRE", cur_key, win * 2 + 5)
end
return { 1, math.max(0, limit - (weighted + 1)), 0 }
```

---

## 6. Response Headers & Multi-Region Strategy

### Standard HTTP 429 Response
```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1

{
  "error": "rate_limit_exceeded",
  "message": "Quota exceeded for scope api_key:orders. Retry after 1 second.",
  "request_id": "req_01J9Z..."
}
```

### Multi-Region Quota Strategies (Avoiding Cross-Continent RTT)
Never call a central Redis cluster across oceans (`+120 ms` kills latency):
1. **Static Quota Partitioning:** Split global limit `1,000 rpm` across regions (`US: 600`, `EU: 300`, `APAC: 100`) — zero cross-region overhead.
2. **Async Central Rebalancing (Recommended):** Each region enforces a local Redis bucket and pushes usage deltas every `2–5s` to a coordinator, which adjusts regional quota shares dynamically toward active traffic.
3. **CRDT / Active-Active Counters:** Redis Enterprise Active-Active / gossip counters for soft global quotas (eventual convergence in seconds).

---

## 7. Failure Modes & Mitigation Matrix

| Failure Scenario | Impact | Mitigation |
| :--- | :--- | :--- |
| **Single tenant floods 500K RPS** | One Redis shard pegged at 100% CPU | L1 local in-memory bucket blocks repeat offenders before Redis call |
| **Redis failover (`NOSCRIPT`)** | Lua call throws error | Gateway catches `NOSCRIPT`, transparently falls back to `EVAL` + reloads SHA |
| **Redis cluster brownout (`> 5ms` RTT)** | Gateway threads exhaust pool | Strict `5 ms` timeout + circuit breaker + Fail-Open (public) / L1 Fail-Closed (auth) |
| **Client ignores `429` & keeps retrying** | Self-DDoS amplification | Escalating temporary ban TTL + edge WAF block after sustained violation |
| **Key space explosion (botnet rotating IPs)** | Redis OOM | Strict TTLs + `maxmemory-policy volatile-lru` + dedicated IP-limit cluster separate from tenant quotas |
| **Heavy endpoint (`POST /export`) costs `1` token** | Cheap quota bypass | **Cost-based limiting:** Assign higher token cost (`requested = 10–50`) per endpoint weight |

---

## 8. Observability & Golden Signals

- **Metrics:** `ratelimit_decisions_total{route,tier,decision=allow|reject|fail_open}`, `ratelimit_redis_latency_ms` (`p50/p99`), `ratelimit_noscript_reloads_total`, `ratelimit_top_limited_tenants`.
- **Alerting:** Page on `fail_open_ratio > 1%` for `> 2m`, `redis_latency_p99 > 4ms`, or sudden `10×` jump in `429` rate (possible bad config rollout or active attack).
- **Dynamic Rollout:** Always run new rules in **`shadow_mode=true` (log-only)** before flipping enforcement to `hard_block`!

---

<div align="center">
  <sub>← <a href="./02-high-concurrency-booking.md">02. High-Concurrency Booking</a> · <a href="./README.md">All Blueprints</a> · Next: <a href="./04-realtime-chat-presence.md">04. Real-Time Chat & Presence →</a></sub>
</div>
