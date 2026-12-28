<div align="center">

<!-- Banner SVG tự host, hỗ trợ Light/Dark mode (không phụ thuộc dịch vụ ngoài) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img width="100%" src="./assets/header-light.svg" alt="Dien Van Cong — Software Engineer & Solutions Architect" />
</picture>

<br/>

<!-- Phụ đề động tương thích Light/Dark mode -->
<a href="https://github.com/rambaldi9x">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1100&color=38BDF8&center=true&vCenter=true&width=720&lines=Software+Engineer+%26+Solutions+Architect;Java+%E2%80%A2+Spring+Boot+%E2%80%A2+Microservices+%E2%80%A2+Cloud;Event-Driven+%26+Distributed+Systems+(Kafka+%E2%80%A2+Redis+%E2%80%A2+PostgreSQL);Thi%E1%BA%BFt+k%E1%BA%BF+h%E1%BB%87+th%E1%BB%91ng+m%E1%BB%9F+r%E1%BB%99ng%2C+b%E1%BB%81n+v%E1%BB%AFng+%26+an+to%C3%A0n" />
    <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1100&color=0369A1&center=true&vCenter=true&width=720&lines=Software+Engineer+%26+Solutions+Architect;Java+%E2%80%A2+Spring+Boot+%E2%80%A2+Microservices+%E2%80%A2+Cloud;Event-Driven+%26+Distributed+Systems+(Kafka+%E2%80%A2+Redis+%E2%80%A2+PostgreSQL);Thi%E1%BA%BFt+k%E1%BA%BF+h%E1%BB%87+th%E1%BB%91ng+m%E1%BB%9F+r%E1%BB%99ng%2C+b%E1%BB%81n+v%E1%BB%AFng+%26+an+to%C3%A0n" />
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1100&color=0369A1&center=true&vCenter=true&width=720&lines=Software+Engineer+%26+Solutions+Architect;Java+%E2%80%A2+Spring+Boot+%E2%80%A2+Microservices+%E2%80%A2+Cloud;Event-Driven+%26+Distributed+Systems+(Kafka+%E2%80%A2+Redis+%E2%80%A2+PostgreSQL);Thi%E1%BA%BFt+k%E1%BA%BF+h%E1%BB%87+th%E1%BB%91ng+m%E1%BB%9F+r%E1%BB%99ng%2C+b%E1%BB%81n+v%E1%BB%AFng+%26+an+to%C3%A0n" alt="Phụ đề động" />
  </picture>
</a>

<br/>

<!-- Chuyển đổi ngôn ngữ & Thông tin tối giản -->
<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/Language-English-1E293B?style=flat-square&logo=googletranslate&logoColor=white" alt="English" /></a>
  <a href="./README.vi.md"><img src="https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-Ti%E1%BA%BFng%20Vi%E1%BB%87t-0284C7?style=flat-square&logo=googletranslate&logoColor=white" alt="Tiếng Việt" /></a>
  <img src="https://img.shields.io/github/followers/rambaldi9x?label=Followers&style=flat-square&color=0F172A&labelColor=1E3A8A" alt="Followers" />
  <img src="https://komarev.com/ghpvc/?username=rambaldi9x&style=flat-square&color=0284C7&label=L%C6%B0%E1%BB%A3t+xem" alt="Lượt xem" />
</p>

</div>

---

## Giới thiệu

Xin chào, tôi là **Điền Văn Công** (`@rambaldi9x`) — **Software Engineer & Solutions Architect**, chuyên sâu về nền tảng Backend, hệ thống phân tán hướng sự kiện (Event-Driven) và triển khai Full-Stack đóng gói bằng container xoay quanh hệ sinh thái **Java / Spring Boot**.

> *"Sự đơn giản là điều kiện tiên quyết của độ tin cậy."* — Tập trung chuyển hóa các yêu cầu nghiệp vụ phức tạp thành ranh giới rõ ràng, kiến trúc bền vững và mã nguồn dễ bảo trì, mở rộng cùng đội ngũ.

- **Định hướng kiến trúc:** Clean Architecture, Domain-Driven Design (DDD), Modular Monolith → Microservices, Event-Driven Systems và Security-by-Design.
- **Hệ công nghệ cốt lõi:** Java 21, Spring Boot 3, PostgreSQL, Redis, Apache Kafka (KRaft), Docker, Nginx, Kubernetes, Python và các SPA hiện đại.
- **Quản trị & Chuẩn mực:** Architecture Decision Records (ADRs), phản biện RFC, hợp đồng OpenAPI, mô hình hóa mối đe dọa (threat modeling) và pipeline CI/CD tự động.

---

## Nguyên tắc Kỹ thuật

- **Ưu tiên sự đơn giản trước độ phức tạp phát sinh:** Thiết kế module hóa, rõ ranh giới trước khi phân tán hệ thống; chỉ tách service theo đúng ranh giới nghiệp vụ thực sự.
- **Bền vững & Cô lập lỗi:** Luôn giả định lỗi cục bộ có thể xảy ra — áp dụng timeout, retry có backoff, circuit breaker, bulkhead và cơ chế suy giảm mềm (graceful degradation).
- **Kiến trúc Tiến hóa:** Quy định rõ quyền sở hữu dữ liệu, đảm bảo tương thích ngược cho hợp đồng API/event và giảm khớp nối để hệ thống thay đổi an toàn theo nghiệp vụ.
- **Bảo mật & Vận hành ngay từ đầu:** Áp dụng đặc quyền tối thiểu, xác thực/ký số chặt chẽ, structured logging, metrics và health check từ ngày đầu tiên — không làm chắp vá về sau.
- **Ra quyết định dựa trên dữ liệu & đánh đổi:** Cân nhắc rõ ràng giữa tính nhất quán, độ trễ (p95/p99), thông lượng, chi phí và tải nhận thức của đội ngũ trong từng thiết kế.

---

## Năng lực Cốt lõi

| Kỹ thuật Phần mềm (SE) | Kiến trúc Giải pháp (SA) | Cloud, Bảo mật & DevOps |
| :--- | :--- | :--- |
| Dịch vụ Java & Python sạch, rõ ràng, dễ kiểm thử & bảo trì | Khóa phân tán, messaging bất đồng bộ & thiết kế CSDL 3NF | Điều phối container (Docker, Kubernetes) & edge proxy Nginx |
| Mô hình Layered, Hexagonal, MVC & Modular Monolith | Idempotency, cô lập lỗi, chiến lược cache & rate-limit | JWT, OAuth2/RBAC, ký số HMAC-SHA256 & vệ sinh OWASP |
| Thiết kế API hướng hợp đồng (REST/gRPC) & build CI | Phân tích đánh đổi kiến trúc & tài liệu hóa ADR/RFC | Vận hành Linux-first, GitHub Actions & triển khai tự động |

---

## Thuộc tính Chất lượng & Chuẩn mực Kiến trúc

| Thuộc tính chất lượng | Thực hành & Mẫu kiến trúc áp dụng |
| :--- | :--- |
| **Độ sẵn sàng & Bền vững** | Health probes, circuit breaker, exponential backoff, graceful shutdown, mở rộng stateless |
| **Hiệu năng & Mở rộng** | Cache Redis (read/write-through), connection pooling, tối ưu index, tách tác vụ bất đồng bộ |
| **Tính nhất quán & Toàn vẹn** | Giao dịch ACID, transactional outbox, idempotency key, khóa phân tán (`SET NX EX`), audit trail |
| **Bảo mật & Ranh giới tin cậy** | Zero-trust boundary, RBAC, ký số HMAC payload, truy vấn tham số hóa, tách biệt secrets |
| **Quan sát & Vận hành** | Structured logs, correlation ID, sẵn sàng distributed tracing, định nghĩa SLI/SLO & runbook |
| **Bảo trì & Quản trị** | Ranh giới Clean/Hexagonal, đặc tả OpenAPI, ADR/RFC, lint tự động & build container tái lập được |

---

## Radar Công nghệ

Đánh giá nhanh mức độ sẵn sàng cho production và độ phù hợp kiến trúc:

| Vòng | Công nghệ & Thực hành |
| :--- | :--- |
| **Adopt** | Java 21 · Spring Boot 3 · Spring Security · PostgreSQL · Redis · Apache Kafka (KRaft) · Docker · Nginx · GitHub Actions · REST/OpenAPI |
| **Trial** | Kubernetes · gRPC · OpenTelemetry · Framework Modular Monolith · Công cụ tự động hóa & đa ngôn ngữ hỗ trợ AI |
| **Assess** | GraalVM Native Image · Virtual Threads quy mô lớn · Service Mesh (Istio/Linkerd) · Mô hình multi-region active-active |
| **Hold** | Microservices dùng chung CSDL gắn chặt · Viết lại toàn bộ ("big-bang rewrite") thiếu lộ trình strangler từng bước |

---

## Công nghệ sử dụng

<div align="center">

**Ngôn ngữ**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=0F172A)
![SQL](https://img.shields.io/badge/SQL-0F172A?style=for-the-badge&logo=postgresql&logoColor=38BDF8)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

**Backend & Hệ thống phân tán**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Jakarta EE](https://img.shields.io/badge/Java%20EE%20%2F%20Servlet-1E3A8A?style=for-the-badge&logo=eclipseide&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge&logo=grpc&logoColor=white)

**Cơ sở dữ liệu & Cache**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Cloud, DevOps & Công cụ**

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

## Bản thiết kế Hệ thống End-to-End (System Design Blueprints)

*Bộ tài liệu kiến trúc production chuyên sâu, độc lập với các repo công khai — trình bày đầy đủ SLO, ước lượng tải (capacity math), sơ đồ kiến trúc & sequence, máy trạng thái, lược đồ SQL/CQL/Lua, ma trận lỗi, bảo mật và phân tích đánh đổi.*

<div align="center">
  <a href="./docs/system-designs/README.md">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/system-designs-overview-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/system-designs-overview-light.svg" />
      <img width="100%" src="./assets/system-designs-overview-light.svg" alt="Kiến trúc tham chiếu End-to-End" />
    </picture>
  </a>
</div>

<br/>

| # | Bản thiết kế (Tài liệu chi tiết) | Mẫu kiến trúc & Cơ chế cốt lõi | Quy mô / Mục tiêu SLO |
| :-: | :--- | :--- | :--- |
| **01** | **[Payment Processing & Double-Entry Ledger](./docs/system-designs/01-payment-ledger-platform.md)** | Idempotency state machine · Sổ cái kép bất biến · Outbox + Debezium CDC · Saga · Đối soát 3 bên | `5K TPS` · `99.99%` · `0` lệch sổ |
| **02** | **[High-Concurrency Flash-Sale & Seat Booking](./docs/system-designs/02-high-concurrency-booking.md)** | Virtual Waiting Room · Redis Lua giữ chỗ nguyên tử + TTL · Fencing token · CAS PostgreSQL · Expiry sweeper | `100K+` hàng đợi · `p99 < 150ms` · `0` oversell |
| **03** | **[Global Distributed Rate Limiter & API Gateway](./docs/system-designs/03-distributed-rate-limiter.md)** | Token Bucket & Sliding Window · Redis Cluster Lua (`{hash_tags}`) + `EVALSHA` · L1+L2 · Fail-open/closed | `1M+ RPS` · `p99 < 3ms` chi phí |
| **04** | **[Real-Time Chat & Multi-Device Presence](./docs/system-designs/04-realtime-chat-presence.md)** | Stateful WebSocket Gateway · Redis Set sessions · Hybrid fan-out · ScyllaDB bucketed · Cursor sync | `10M` WS · `p99 < 100ms` gửi nhận |
| **05** | **[Multi-Channel Event-Driven Notification Hub](./docs/system-designs/05-event-driven-notification.md)** | Tách ưu tiên (`P0/P1/P2`) · Giờ yên lặng & chống spam · Circuit breaker · Webhook HMAC · Retry/DLQ | `50K msg/s` · `P0 < 2s p99` |
| **06** | **[Enterprise AI-Native Hybrid RAG & Search](./docs/system-designs/06-ai-hybrid-rag-platform.md)** | Semantic cache · Hybrid BM25 + HNSW + RRF · Rerank · ACL pre-filter · SLM/Frontier router + FinOps | `1K QPS` · `TTFT < 800ms` |

> Xem **[Mục lục tổng & Ma trận mẫu kiến trúc liên hệ thống →](./docs/system-designs/README.md)**

---

## Phạm vi Công việc & Hệ thống Thực tế

*Phần lớn mã nguồn lõi, bản thiết kế kiến trúc và hệ thống production được triển khai trong môi trường riêng tư (private). Dưới đây là các nhóm bài toán và phạm vi kỹ thuật trọng tâm:*

- **Nền tảng Backend & API:** Thiết kế dịch vụ REST/gRPC có versioning, luồng giao dịch an toàn và mô hình dữ liệu quan hệ toàn vẹn (3NF, indexing, audit log).
- **Hệ thống Phân tán & Hướng sự kiện:** Tách đường xử lý trọng yếu bằng event streaming bất đồng bộ, khóa phân tán, consumer idempotent và xử lý dead-letter.
- **Định danh, Bảo mật & Ranh giới tin cậy:** Triển khai xác thực JWT/RBAC, ký số HMAC-SHA256, rate-limit và kiến trúc reverse-proxy an toàn.
- **Đóng gói Container & Vận hành Cloud:** Xây dựng hạ tầng Docker đa dịch vụ tái lập được, pipeline CI/CD tự động và triển khai dịch vụ/webhook cloud bền vững.

---

## Chứng chỉ & Lộ trình Học tập

- **Oracle Certified Professional: Java SE** — Đang ôn tập (`1Z0-829` / `1Z0-830` / `1Z0-831`)
- **Google for Education & Gemini Certifications** — Lộ trình ôn tập chứng chỉ & ứng dụng công cụ AI
- **System Design & Cloud-Native Architecture** — Thực hành chuyên sâu về microservices, event streaming, điều phối container & độ tin cậy hệ thống phân tán

---

## Biểu đồ Đóng góp

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rambaldi9x/rambaldi9x/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rambaldi9x/rambaldi9x/output/github-contribution-grid-snake.svg" />
    <img alt="Biểu đồ rắn đóng góp GitHub" src="https://raw.githubusercontent.com/rambaldi9x/rambaldi9x/output/github-contribution-grid-snake.svg" />
  </picture>
</div>

---

<div align="center">

<!-- Bỏ chú thích & điền link thật khi bạn muốn công khai kênh liên hệ:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-HANDLE)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0284C7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://YOUR-DOMAIN.com)
[![Email](https://img.shields.io/badge/Email-Contact-1E3A8A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL)
-->

<sub>Thiết kế tinh gọn, tư duy kiến trúc rõ ràng và không ngừng học hỏi.</sub>

</div>
