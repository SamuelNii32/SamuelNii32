# Samuel Owusu Nii

**Backend Software Engineer** · C# / .NET · PostgreSQL · Distributed Workflows & Production AI Systems

I design and build reliable backend services—APIs, relational data models, durable background workers, real-time state engines, and guarded LLM pipelines. BSc in Computer Engineering (University of Ghana).

---

## Featured Systems

### [SportsQuiz (SportsArena)](https://github.com/SamuelNii32/SportsQuiz)
*Real-time competitive quiz & tournament backend with group stages, knockout progression, and NSMQ-style turn-based gameplay.*

- **Stack:** ASP.NET Core 9 Minimal APIs, EF Core 9, PostgreSQL 16 (Npgsql), SignalR, Redis (optional backplane), OpenAI .NET SDK, OpenTelemetry, Docker, k6
- **Concurrency & Realtime:** Optimistic concurrency control (`StateVersion`), SignalR match/tournament hubs, and a transactional outbox (`OutboxMessages` + background dispatcher) for reliable event delivery.
- **Operational Workers:** Six hosted background services driving match turn/reveal timers, no-show timeouts, tournament stage progression, quick-match cleanup, outbox dispatch, and durable leased/retried AI question generation jobs.
- **Hardening & Verification:** PostgreSQL-backed distributed rate limiting, JWT auth with refresh tokens and role policies, `--migrate-only` release mode, SQLite unit + PostgreSQL/Redis concurrency integration tests, and k6 CI read-performance gates.

---

### [ai-case-learning-assistant (CasePilot)](https://github.com/SamuelNii32/ai-case-learning-assistant)
*Classroom-scale PDF ingestion, retrieval, and guided AI tutoring platform built for horizontal scaling.*

- **Stack:** ASP.NET Core 10 Minimal APIs, Dapper, PostgreSQL & SQLite, Azure Blob Storage, Redis, OpenAI SDK, Auth0 (OIDC / BFF + JWT), PdfPig, iText 7, OpenTelemetry, k6
- **Durable Queue & Process Split:** Separates web and worker roles (`--worker` / `RUN_BACKGROUND_WORKER=false`) over an `IndexJobs` queue using PostgreSQL `FOR UPDATE SKIP LOCKED` atomic job claiming and stale-lease readiness detection.
- **Document & Vector Pipeline:** PDF layout analysis, classification, embedding/vector index generation with memory-bounded caching (`BoundedCache`), and shared Azure Blob artifact storage (verified in CI with Azurite).
- **Resilience & Observability:** Redis atomic fixed-window rate limiting with fail-open local fallback, Auth0 BFF with Azure Blob/Key Vault Data Protection, dependency-aware `/health/live` & `/health/ready` probes, OTLP metrics/traces (AI latency, token usage, queue depth), and k6 capacity/spike profiles up to 1,000 authenticated users.

---

### [Margin](https://github.com/SamuelNii32/margin)
*Personal nonfiction PDF reader backend with coordinate-based text extraction, chapter mapping, contextual vocabulary, and AI comprehension reviews.*

- **Stack:** ASP.NET Core 10 Minimal APIs, EF Core 10, PostgreSQL 16+, UglyToad PdfPig, Supabase Auth (JWT/OIDC) & private Storage, OpenAI-compatible Chat Completions, xUnit v3, Docker, Render
- **PDF & Storage Pipeline:** Coordinate-level PDF text extraction, running header/footer detection, bookmark/heuristic chapter boundary detection, and backend-authorized private PDF streaming with HTTP range support.
- **AI Guardrails & Cost Control:** `GuardedAiClient` enforcing PostgreSQL-persisted daily call budgets, strict structured JSON schema validation, input/timeout caps, no automatic retries, and signed Data Protection recovery payloads.
- **Security Boundaries & Testing:** Server-side JWT `sub` enforcement with direct EF Core/Npgsql access (bypassing Supabase Data API), fail-fast production config validation, persistent Data Protection key ring, and deterministic AI test doubles across an xUnit v3 integration test suite.

---

## Core Backend Focus

- **API & Domain Architecture:** Minimal APIs, clean repository/service boundaries, explicit error contracts, optimistic concurrency, and fail-fast production configuration.
- **Async & Distributed Reliability:** Transactional outbox, `FOR UPDATE SKIP LOCKED` durable job queues, leased background workers, distributed rate limiting, and Redis coordination.
- **Production AI Engineering:** Structured output validation, token/call budget enforcement, bounded caching, retrieval pipelines, and deterministic test harnesses.
- **Observability & Verification:** OpenTelemetry (OTLP traces/metrics), dependency-aware health probes, PostgreSQL/Redis/Azurite integration testing, and k6 load/capacity gating.

---

## Technical Stack

| Area | Technologies |
| --- | --- |
| **Core Backend** | C#, .NET 9 / .NET 10, ASP.NET Core Minimal APIs, SignalR |
| **Data & Caching** | PostgreSQL, EF Core, Dapper, Redis, SQLite, MongoDB |
| **Cloud, Storage & Auth** | Azure (Blob Storage, App Service, Key Vault), Supabase Auth & Storage, Auth0 (OIDC / BFF), JWT, Docker, Render |
| **AI & Document Processing** | OpenAI .NET SDK, OpenAI-compatible Chat Completions, PdfPig, iText 7, `System.Numerics.Tensors` |
| **Testing & Observability** | xUnit v3, k6, OpenTelemetry (OTLP), Sentry, GitHub Actions |
| **Additional / Frontend** | TypeScript, React, Vite, Node.js / Express, Python (Django REST Framework), PHP (Laravel) |

---

## Contact

- **GitHub:** [github.com/SamuelNii32](https://github.com/SamuelNii32)
- **LinkedIn:** [linkedin.com/in/samuel-nii-owusu-909832239](https://www.linkedin.com/in/samuel-nii-owusu-909832239)
- **Email:** [samuelnii6000@gmail.com](mailto:samuelnii6000@gmail.com)
