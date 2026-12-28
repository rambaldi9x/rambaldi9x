<div align="center">

<!-- Self-hosted Theme-Aware Header Banner (zero external SVG failure risk) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img width="100%" src="./assets/header-light.svg" alt="Dien Van Cong — Software Engineer & Solutions Architect" />
</picture>

<br/>

<!-- Theme-Aware Typing Subtitle -->
<a href="https://github.com/rambaldi9x">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1100&color=38BDF8&center=true&vCenter=true&width=720&lines=Software+Engineer+%26+Solutions+Architect;Java+%E2%80%A2+Spring+Boot+%E2%80%A2+Microservices+%E2%80%A2+Cloud;Event-Driven+%26+Distributed+Systems+(Kafka+%E2%80%A2+Redis+%E2%80%A2+PostgreSQL);Designing+Scalable%2C+Resilient+%26+Secure+Systems" />
    <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1100&color=0369A1&center=true&vCenter=true&width=720&lines=Software+Engineer+%26+Solutions+Architect;Java+%E2%80%A2+Spring+Boot+%E2%80%A2+Microservices+%E2%80%A2+Cloud;Event-Driven+%26+Distributed+Systems+(Kafka+%E2%80%A2+Redis+%E2%80%A2+PostgreSQL);Designing+Scalable%2C+Resilient+%26+Secure+Systems" />
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1100&color=0369A1&center=true&vCenter=true&width=720&lines=Software+Engineer+%26+Solutions+Architect;Java+%E2%80%A2+Spring+Boot+%E2%80%A2+Microservices+%E2%80%A2+Cloud;Event-Driven+%26+Distributed+Systems+(Kafka+%E2%80%A2+Redis+%E2%80%A2+PostgreSQL);Designing+Scalable%2C+Resilient+%26+Secure+Systems" alt="Typing Subtitle" />
  </picture>
</a>

<br/>

<!-- Language Switcher & Minimal Profile Metadata -->
<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/Language-English-0284C7?style=flat-square&logo=googletranslate&logoColor=white" alt="English" /></a>
  <a href="./README.vi.md"><img src="https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-Ti%E1%BA%BFng%20Vi%E1%BB%87t-1E293B?style=flat-square&logo=googletranslate&logoColor=white" alt="Tiếng Việt" /></a>
  <img src="https://img.shields.io/github/followers/rambaldi9x?label=Followers&style=flat-square&color=0F172A&labelColor=1E3A8A" alt="Followers" />
  <img src="https://komarev.com/ghpvc/?username=rambaldi9x&style=flat-square&color=0284C7&label=Profile+Views" alt="Profile Views" />
</p>

</div>

---

## About Me

I am **Dien Van Cong** (`@rambaldi9x`), a **Software Engineer & Solutions Architect** specializing in backend platforms, distributed event-driven systems, and containerized full-stack delivery centered on the **Java / Spring Boot** ecosystem.

> *"Simplicity is a prerequisite for reliability."* — I focus on turning complex domain requirements into clear boundaries, resilient architectures, and maintainable software that scales with teams.

- **Architecture Focus:** Clean Architecture, Domain-Driven Design (DDD), Modular Monolith → Microservices, Event-Driven Systems, and Security-by-Design.
- **Core Stack:** Java 21, Spring Boot 3, PostgreSQL, Redis, Apache Kafka (KRaft), Docker, Nginx, Kubernetes, Python, and modern SPA frontends.
- **Governance & Standards:** Architecture Decision Records (ADRs), RFC reviews, OpenAPI contracts, threat modeling, and automated CI/CD pipelines.

---

## Engineering Principles

- **Simplicity Over Accidental Complexity:** Favor modular, well-bounded designs before introducing distributed overhead; split services along true domain seams.
- **Resilience & Failure Isolation:** Design assuming partial failures—apply timeouts, retries with backoff, circuit breakers, bulkheads, and graceful degradation.
- **Evolutionary Architecture:** Keep data ownership explicit, contracts backward-compatible, and modules decoupled so systems can evolve safely as business needs change.
- **Security & Operability by Design:** Enforce least privilege, strong auth/signing, structured logging, metrics, and health checks from day one—never as an afterthought.
- **Evidence-Based Trade-offs:** Evaluate consistency, latency (p95/p99), throughput, cost, and team cognitive load explicitly in every design decision.

---

## Core Capabilities

| Software Engineering | Solutions & System Architecture | Cloud, Security & DevOps |
| :--- | :--- | :--- |
| Clean, testable, maintainable Java & Python services | Distributed locking, async messaging & 3NF data modeling | Container orchestration (Docker, Kubernetes) & Nginx edge |
| Layered, Hexagonal, MVC & Modular Monolith patterns | Idempotency, fault isolation, caching & rate-limiting design | JWT, OAuth2/RBAC, HMAC-SHA256 signing & OWASP hygiene |
| Contract-first REST/gRPC APIs & CI-friendly builds | Cross-cutting trade-off analysis & ADR/RFC documentation | Linux-first operations, GitHub Actions & automated delivery |

---

## Quality Attributes & Architecture Standards

| Quality Attribute | Standard Practices & Patterns |
| :--- | :--- |
| **Availability & Resilience** | Health probes, circuit breakers, exponential backoff, graceful shutdown, stateless scaling |
| **Performance & Scalability** | Read-through/write-through caching (Redis), connection pooling, indexing, async event offloading |
| **Consistency & Integrity** | ACID transactions, transactional outbox, idempotency keys, distributed locks (`SET NX EX`), audit trails |
| **Security & Trust** | Zero-trust boundaries, RBAC, HMAC payload signing, parameterized queries, secrets externalization |
| **Observability & Operations** | Structured logs, correlation IDs, distributed tracing readiness, clear SLIs/SLOs & runbooks |
| **Maintainability & Governance** | Clean/Hexagonal boundaries, OpenAPI specs, ADRs/RFCs, automated linting & reproducible container builds |

---

## Tech Radar

A snapshot of technologies based on production readiness and architectural fit:

| Ring | Technologies & Practices |
| :--- | :--- |
| **Adopt** | Java 21 · Spring Boot 3 · Spring Security · PostgreSQL · Redis · Apache Kafka (KRaft) · Docker · Nginx · GitHub Actions · REST/OpenAPI |
| **Trial** | Kubernetes · gRPC · OpenTelemetry · Modular Monolith frameworks · AI-assisted multilingual & workflow tooling |
| **Assess** | GraalVM Native Image · Virtual Threads at scale · Service Mesh (Istio/Linkerd) · Multi-region active-active patterns |
| **Hold** | Tightly coupled shared-database microservices · Big-bang rewrites without incremental strangler boundaries |

---

## Tech Stack

<div align="center">

**Languages**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=0F172A)
![SQL](https://img.shields.io/badge/SQL-0F172A?style=for-the-badge&logo=postgresql&logoColor=38BDF8)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

**Backend & Distributed Systems**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Jakarta EE](https://img.shields.io/badge/Java%20EE%20%2F%20Servlet-1E3A8A?style=for-the-badge&logo=eclipseide&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge&logo=grpc&logoColor=white)

**Data & Caching**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Cloud, DevOps & Tooling**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=0F172A)

</div>

---

## End-to-End System Design Blueprints

*Comprehensive, vendor-neutral production architecture blueprints covering SLOs, capacity math, component & sequence diagrams, state machines, SQL/CQL/Lua implementations, failure matrices, security, and trade-offs — independent of any public repository.*

<div align="center">
  <a href="./docs/system-designs/README.md">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/system-designs-overview-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/system-designs-overview-light.svg" />
      <img width="100%" src="./assets/system-designs-overview-light.svg" alt="End-to-End Production Reference Topology" />
    </picture>
  </a>
</div>

<br/>

| # | Blueprint | Core Patterns & Mechanisms | Scale / SLO Target |
| :-: | :--- | :--- | :--- |
| **01** | **[Payment Processing & Double-Entry Ledger](./docs/system-designs/01-payment-ledger-platform.md)** | Idempotency state machine · Immutable ledger · Transactional Outbox + CDC · Orchestration Saga · 3-way reconciliation | `5K TPS` · `99.99%` · `0` drift |
| **02** | **[High-Concurrency Flash-Sale & Seat Booking](./docs/system-designs/02-high-concurrency-booking.md)** | Virtual Waiting Room · Atomic Redis Lua hold + TTL · Fencing tokens · PostgreSQL CAS guard · Expiry sweeper | `100K+` queue · `p99 < 150ms` · `0` oversell |
| **03** | **[Global Distributed Rate Limiter & API Gateway](./docs/system-designs/03-distributed-rate-limiter.md)** | Token Bucket & Sliding Window · Redis Cluster Lua (`{hash_tags}`) + `EVALSHA` · L1+L2 hybrid · Fail-open/closed | `1M+ RPS` · `p99 < 3ms` overhead |
| **04** | **[Real-Time Chat & Multi-Device Presence](./docs/system-designs/04-realtime-chat-presence.md)** | Stateful WebSocket Gateway · Redis Set sessions · Hybrid fan-out · ScyllaDB bucketed schema · Cursor sync | `10M` WS · `p99 < 100ms` delivery |
| **05** | **[Multi-Channel Event-Driven Notification Hub](./docs/system-designs/05-event-driven-notification.md)** | Priority isolation (`P0/P1/P2`) · Quiet hours & freq cap · Provider circuit breaker · HMAC webhooks · Retry/DLQ | `50K msg/s` · `P0 < 2s p99` |
| **06** | **[Enterprise AI-Native Hybrid RAG & Search](./docs/system-designs/06-ai-hybrid-rag-platform.md)** | Semantic cache · Hybrid BM25 + HNSW + RRF · Cross-encoder rerank · Pre-filter ACL · SLM/Frontier router + FinOps | `1K QPS` · `TTFT < 800ms` |

> Explore the **[Master Index & Cross-System Pattern Matrix →](./docs/system-designs/README.md)**

---

## Private & Production Engineering Scope

*Most core engineering work, architecture blueprints, and production systems I build live in private environments. Below is the high-level scope of domains and problems I focus on:*

- **Backend & API Platforms:** Designing versioned REST/gRPC services, transactional workflows, and high-integrity relational data models (3NF, indexing, auditability).
- **Distributed & Event-Driven Workflows:** Decoupling critical paths with asynchronous event streaming, distributed locking, idempotent consumers, and dead-letter handling.
- **Identity, Security & Trust Boundaries:** Implementing JWT/RBAC authorization, cryptographic request signing (HMAC-SHA256), rate limiting, and secure reverse-proxy topologies.
- **Containerized Delivery & Operations:** Building reproducible multi-service Docker stacks, automated CI/CD workflows, and resilient cloud webhook/service deployments.

---

## Certifications & Continuous Learning

- **Oracle Certified Professional: Java SE** — Active preparation (`1Z0-829` / `1Z0-830` / `1Z0-831`)
- **Google for Education & Gemini Certifications** — Structured certification study & AI tooling track
- **System Design & Cloud-Native Architecture** — Ongoing practice across microservices, event streaming, container orchestration & distributed reliability

---

## Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rambaldi9x/rambaldi9x/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rambaldi9x/rambaldi9x/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/rambaldi9x/rambaldi9x/output/github-contribution-grid-snake.svg" />
  </picture>
</div>

---

<div align="center">

<!-- Uncomment & replace once you want public contact links:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-HANDLE)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0284C7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://YOUR-DOMAIN.com)
[![Email](https://img.shields.io/badge/Email-Contact-1E3A8A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL)
-->

<sub>Built with clarity, architectural discipline, and continuous learning.</sub>

</div>
