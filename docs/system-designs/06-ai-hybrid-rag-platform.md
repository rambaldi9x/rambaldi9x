# 06. Enterprise AI-Native Hybrid RAG & Search Platform

> **Reference Grade:** Production 2025/2026 Enterprise Knowledge Assistant & Grounded Search  
> **Primary Guarantees:** Strict document ACL enforcement · Verifiable citations & low hallucination · Sub-second TTFT · Bounded LLM cost per query

---

## 1. Requirements, Non-Goals & SLOs

### Functional Requirements
- Ingest heterogeneous enterprise sources (PDFs, Confluence, Notion, Google Drive, code/markdown, SQL docs) continuously with near-real-time delta updates & deletions.
- Execute **Hybrid Retrieval** combining lexical (`BM25`) + dense semantic (`HNSW` vector) + Reciprocal Rank Fusion (`RRF`) + Cross-Encoder Reranking.
- Enforce **Document-Level RBAC / ACL Filtering** *before* chunks ever reach the LLM prompt (zero data leakage between departments/tenants!).
- Return **streamed answers (SSE)** with inline source citations + fallback `"I don't have enough authorized context"` when retrieval confidence is below threshold.
- Route requests dynamically across **Semantic Cache → Small Language Model (SLM) → Frontier LLM** based on complexity and token budget.

### Non-Functional Requirements & SLOs
| Metric | Target |
| :--- | :--- |
| Semantic Cache Hit Latency | `p95 < 250 ms`, `p99 < 500 ms` |
| Retrieval Stage (Hybrid + Rerank) | `p95 < 250 ms` |
| Streaming Time-to-First-Token (`TTFT`) | `p95 < 800 ms` (SLM) / `< 1.5 s` (Frontier) |
| Index Freshness (create/update/ACL revoke) | `< 60 s` (ACL revoke `< 10 s`!) |
| Groundedness / Citation Faithfulness | `>= 0.90` (automated eval gate in CI) |
| Peak Load & Cost Cap | `1,000 QPS` search / `200 QPS` generation · hard tenant token budget |

### Non-Goals
- Full foundation model pre-training from scratch.
- Unbounded autonomous write actions against prod databases (handled behind separate policy-enforced MCP tool gateways with human approval).

---

## 2. Back-of-the-Envelope Capacity Estimation

- **Corpus Size:** `10M documents` → avg `~8 chunks/doc` = **`80M chunks`**.
- **Vector Index Memory (1536-dim FP32 vs Scalar/Binary Quantized):**
  - Raw FP32: `80M × 1536 × 4 B ≈ 491 GB` (+ ~30% HNSW graph overhead ≈ **`640 GB RAM`**!).
  - **Production Optimization — `int8` Scalar Quantization (SQ8) + Disk/HNSW tiering:** Cuts vector RAM by **`4×` (~160 GB)** with `< 1–2%` recall loss; `Matryoshka` 512–768 dims cuts another `2–3×`!
- **Lexical Index (OpenSearch BM25):** `~2 KB/chunk` compressed text + inverted index ≈ **`160 GB`** (`RF=2` ≈ `320 GB` SSD).
- **LLM Token Economics:**
  - Without routing/caching: `200 QPS × 3,000 input tokens` = **`600K input tokens/sec`** (massive runaway cost!).
  - With **35% Semantic Cache hit** + **45% routed to SLM** + **prefix caching** → reduces Frontier LLM spend by **`70–80%`**.

---

## 3. High-Level Architecture (Dual Pipeline: Offline Ingest + Online Query)

```mermaid
flowchart TB
    subgraph Ingest["A. Offline / Incremental Ingestion Pipeline"]
        Src["Connectors<br/>(S3, Wiki, Drive, Git)"] --> CDC["Webhook / CDC<br/>(Kafka: docs.raw)"]
        CDC --> Parse["Parser & OCR<br/>(Layout-aware + PII Scrub)"]
        Parse --> Chunk["Hierarchical Chunker<br/>(Semantic + Parent-Child)"]
        Chunk --> Embed["Embedding Workers<br/>(Batched GPU / API)"]
        Embed --> VDB[("Vector DB<br/>(Qdrant / pgvector HNSW)")]
        Chunk --> OS[("Lexical Index<br/>(OpenSearch BM25)")]
        CDC -->|"ACL Metadata Sync"| ACL[("ACL / AuthZ Store<br/>(PostgreSQL / SpiceDB)")]
    end

    subgraph Query["B. Online Low-Latency Query Path"]
        U["User Query + JWT"] --> GW["AI Gateway<br/>(Guardrails, PII Redact,<br/>Token Budget & Rate Limit)"]
        GW --> SC["Semantic Cache<br/>(Redis Vector, sim >= 0.94)"]
        SC -->|"Cache HIT"| Stream["SSE Response Stream"]
        SC -->|"Cache MISS"| Ret["Hybrid Retriever<br/>(Rewrite + BM25 + HNSW)"]
        ACL -.->|"Mandatory Pre-Filter<br/>tenant_id & allowed_roles"| Ret
        VDB --> Ret
        OS --> Ret
        Ret --> RRF["RRF Fusion (Top 50)<br/>+ Cross-Encoder Rerank (Top 8)"]
        RRF --> Route{"Model Router<br/>(Complexity + Budget)"}
        Route -->|"Simple / Extract"| SLM["Local/Fast SLM<br/>(vLLM + Prefix Cache)"]
        Route -->|"Complex Reasoning"| LLM["Frontier LLM API<br/>(Circuit Breaker + Fallback)"]
        SLM --> Post["Output Guardrail<br/>(Citation Check + Grounding)"]
        LLM --> Post
        Post --> Stream
    end

    GW -.-> OTel["OpenTelemetry + FinOps<br/>(Tokens, TTFT, Recall, Cost)"]
```

---

## 4. Online Query Sequence (Security-First Retrieval → Stream)

```mermaid
sequenceDiagram
    autonumber
    participant U as User (Role: eng_backend)
    participant G as AI Gateway
    participant C as Semantic Cache
    participant R as Hybrid Retriever
    participant RR as Cross-Encoder Reranker
    participant M as Model Router (SLM / Frontier)

    U->>G: POST /v1/chat/ask (JWT + query)
    G->>G: Input Guardrail: detect prompt injection, redact PII, check tenant token quota
    G->>C: Vector lookup scoped by (tenant_id, acl_group_hash, query_emb)
    alt Cache HIT (cosine >= 0.94, ACL hash matches!)
        C-->>G: Cached grounded answer + citations
        G-->>U: Stream cached answer (TTFT ~180ms)
    else Cache MISS
        G->>R: Parallel search (300ms timeout):<br/>1. BM25 (exact IDs, error codes)<br/>2. HNSW Vector (semantic meaning)<br/>MANDATORY filter: tenant_id='t1' AND role IN ['eng_backend']
        R-->>G: 50 BM25 + 50 Vector candidates
        G->>RR: RRF merge -> top 50 -> Cross-Encoder rerank -> top 6–8 chunks
        alt Top rerank score < threshold (e.g. 0.25)
            G-->>U: Safe refusal ("No authorized source found to answer accurately.")
        else Sufficient grounded context
            G->>M: Assemble prompt (System + Prefixed Context + User Q)
            M-->>G: SSE token stream + usage counts
            G-->>U: Stream tokens + verified [doc_id#page] citations
            G->>C: Async cache write (TTL 1h, keyed with acl_group_hash)
            G->>G: Emit FinOps metric (model, prompt_tokens, completion_tokens, $)
        end
    end
```

---

## 5. Why Hybrid Search + RRF + Rerank Beats Naive Vector-Only RAG

- **Dense Vector alone fails** on exact error codes (`ORA-12541`, `HTTP 429`), SKUs, function names, and acronyms.
- **BM25 alone fails** on paraphrases, synonyms, and multilingual phrasing.
- **Reciprocal Rank Fusion (RRF)** combines both ranked lists cleanly without fragile score calibration:
  $$\text{RRF\_Score}(d) = \sum_{r \in \{\text{BM25}, \text{Vector}\}} \frac{1}{k + \text{rank}_r(d)} \quad (k = 60)$$
- **Cross-Encoder Reranker** scores `(query, chunk)` jointly for the top ~50 candidates → dramatically lifts **Precision@5**, shrinking LLM prompt size and lowering both cost and hallucination!

---

## 6. Metadata & Hybrid Index Schema (PostgreSQL + `pgvector` Example)

*(For `< 10M` chunks, `pgvector` + `pg_search`/OpenSearch keeps operations ultra-simple; graduate to dedicated `Qdrant` / `Milvus` beyond `~20M–50M` chunks.)*

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE rag_documents (
    doc_id          UUID        PRIMARY KEY,
    tenant_id       UUID        NOT NULL,
    source_uri      TEXT        NOT NULL,
    title           TEXT        NOT NULL,
    content_hash    BYTEA       NOT NULL,   -- SHA-256 skip unchanged re-embedding
    allowed_principals TEXT[]   NOT NULL,   -- e.g. ['role:eng','user:u_42']
    acl_version     BIGINT      NOT NULL DEFAULT 1,
    status          VARCHAR(16) NOT NULL,   -- 'INDEXED','DELETED'
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE rag_chunks (
    chunk_id        UUID        PRIMARY KEY,
    doc_id          UUID        NOT NULL REFERENCES rag_documents(doc_id) ON DELETE CASCADE,
    parent_chunk_id UUID,                   -- Parent-Child: match small, send rich parent!
    tenant_id       UUID        NOT NULL,
    chunk_index     INT         NOT NULL,
    token_count     INT         NOT NULL,
    content         TEXT        NOT NULL,
    allowed_principals TEXT[]   NOT NULL,   -- denormalized for fast pre-filtering!
    embedding       halfvec(768) NOT NULL,  -- FP16 saves 50% storage/RAM
    embedding_model VARCHAR(64) NOT NULL,
    tsv             tsvector    GENERATED ALWAYS AS (to_tsvector('simple', content)) STORED
);

-- Fast HNSW vector index + GIN lexical & ACL indexes
CREATE INDEX idx_chunks_hnsw ON rag_chunks USING hnsw (embedding halfvec_cosine_ops)
    WITH (m = 16, ef_construction = 128);
CREATE INDEX idx_chunks_tsv ON rag_chunks USING gin (tsv);
CREATE INDEX idx_chunks_acl ON rag_chunks USING gin (allowed_principals);
CREATE INDEX idx_chunks_tenant ON rag_chunks (tenant_id);
```

### Mandatory Pre-Filtering Rule (Never Post-Filter!)
- **Wrong (Post-Filtering):** Fetch top-10 global vectors, then strip unauthorized ones → user gets `0` results or subtle leakage via cache.
- **Right (Pre-Filtering):** Apply `tenant_id = :t AND allowed_principals && :user_principals` **inside** the search query itself *before* top-K selection.
- **Cache Key Isolation:** Semantic cache **must** partition by `(tenant_id, acl_group_hash)` so User A (HR) can never receive a cached salary answer asked by User B (Intern)!

---

## 7. Failure Modes, Security & Prompt-Injection Defenses

| Threat / Failure | Risk | Mitigation |
| :--- | :--- | :--- |
| **Indirect Prompt Injection** inside retrieved PDF | Model ignores system rules / leaks prompt | Treat retrieved chunks strictly as untrusted data delimiters; strip instructions; zero unapproved tool calls |
| **Cross-tenant cache poisoning** | Data leak across users | Partition semantic cache by `(tenant_id, acl_group_hash)` + instant purge on `acl_version` bump |
| **Document deleted / ACL revoked** | Stale secret returned | Soft-delete tombstones + live ACL re-check against Postgres before returning citations |
| **Hallucinated citation / answer** | Erodes user trust | Low-confidence refusal gate + verify every `[doc_id]` emitted exists in the retrieved chunk set |
| **Frontier LLM provider `429` / outage** | Assistant completely down | Circuit breaker automatically routes to secondary model/provider or SLM degraded mode |
| **Embedding model upgrade drift** | Broken cosine scores | Always tag `embedding_model` version; dual-index & blue/green alias swap on upgrade |
| **Runaway agent / token cost spike** | Surprise $50K bill | Per-tenant daily token quota + `max_output_tokens` cap + FinOps metering sidecar |

---

## 8. Evaluation Pipeline (RAG Quality Cannot Be Guessed)

Run a golden regression dataset (`200–500` Q&A pairs) in CI on every chunking, embedding, prompt, or model change:
- **Retrieval Metrics:** `Recall@10`, `MRR` (Mean Reciprocal Rank), `NDCG@5`.
- **Generation Metrics (LLM-as-a-Judge):** `Faithfulness / Groundedness`, `Answer Relevance`, `Citation Precision`, `Refusal Accuracy` on unanswerable questions.
- **Operational Metrics:** `TTFT p95`, `Semantic Cache Hit Rate`, `Cost per 1,000 Queries ($)`, `Prompt Injection Block Rate`.

---

## 9. Key Architectural Trade-offs

| Decision | Chosen Approach | Alternative Rejected & Why |
| :--- | :--- | :--- |
| Retrieval Strategy | Hybrid (`BM25` + `HNSW`) + `RRF` + Rerank | **Vector-only:** Misses exact codes/IDs; lower precision |
| Chunking Strategy | Parent-Child hierarchical chunking | **Fixed 2000-token chunks:** Dilutes embedding precision; tiny chunks lose answer context |
| Serving Cost | Semantic Cache + SLM/Frontier Router | **Frontier LLM for every FAQ:** `5×` higher cost and slower TTFT |
| Vector Precision | `halfvec` / `int8` SQ8 quantization | **Raw FP32 at 80M chunks:** Prohibitive RAM footprint (`~640 GB`) |

---

<div align="center">
  <sub>← <a href="./05-event-driven-notification.md">05. Event-Driven Notification Hub</a> · <a href="./README.md">All System Design Blueprints</a></sub>
</div>
