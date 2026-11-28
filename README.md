# Samuel Nii Owusu

**Backend Software Engineer** | C# · ASP.NET Core · PostgreSQL · Python  
Toronto, Ontario · [Email](mailto:Samuelnii6000@gmail.com) · [LinkedIn](https://www.linkedin.com/in/samuel-nii-owusu-909832239)

I build backend systems with a focus on data integrity, reliability, concurrency, and performance.  
I bring over two years of professional experience working with SQL databases and Python automation at BOST. My current projects explore backend architecture, asynchronous processing, real-time applications, and reliable AI integration.

---

## Featured Projects

### [CasePilot](https://github.com/SamuelNii32/ai-case-learning-assistant)
An AI-powered case-based learning platform for students and instructors. Students engage with educational case studies through an interactive AI reading coach, while instructors manage classes, assign learning materials, and create custom questions to guide student learning.  
*Tested in a Humber College Web Development classroom and refined based on real user feedback.*

**Engineering highlights:**
- Retrieval-Augmented Generation (RAG) for document-grounded AI tutoring, supported by PDF extraction, vector indexing, and semantic retrieval.
- Separate API and background worker architecture for asynchronous document processing.
- PostgreSQL-backed job queues using `FOR UPDATE SKIP LOCKED` for concurrent job processing.
- Auth0 authentication, role-based authorization, and Redis-backed distributed rate limiting.
- Performance and scalability testing using `k6`.

**Stack:** .NET 10, Dapper, PostgreSQL, Redis, Azure Blob Storage, Auth0, React, k6.

### [SportsArena](https://github.com/SamuelNii32/SportsQuiz)
A real-time multiplayer sports trivia platform with tournament progression, live matches, and competitive gameplay.

**Engineering highlights:**
- Real-time match communication using SignalR.
- Optimistic concurrency for conflicting state updates.
- Transactional outbox for reliable event delivery.
- Background workers, automated testing, and CI performance gates.

**Stack:** .NET 9, EF Core, PostgreSQL, SignalR, Redis, Docker, k6.

### [Margin](https://github.com/SamuelNii32/margin)
A nonfiction reading platform designed to improve vocabulary, reading comprehension, and knowledge retention.

**Engineering highlights:**
- Coordinate-based PDF text extraction and source-page mapping.
- Authenticated private PDF streaming with HTTP range support.
- PostgreSQL-backed daily AI usage budgets.
- Deterministic integration testing and structured AI response validation.

**Stack:** .NET 10, EF Core, PostgreSQL, Supabase, Docker, xUnit v3.

---

## Professional Experience

**Data Systems & Analytics** — *Bulk Oil Storage and Transportation Company Ltd (BOST)* (2+ Years)
- Designed relational database systems for document tracking and operational monitoring, reducing document processing time by 45%.
- Automated reporting workflows using Python and SQL, reducing report generation time by 50%.
- Implemented database validation and auditing checks to improve data integrity and support regulatory compliance.

---

## Technical Skills

- **Backend:** C#, ASP.NET Core, Python, REST APIs, SQL
- **Data:** PostgreSQL, SQL Server, EF Core, Dapper, Redis
- **Real-time systems:** SignalR, background processing, event delivery
- **Infrastructure:** Docker, Azure, GitHub Actions
- **Testing & observability:** xUnit, k6, OpenTelemetry

---

## Education

- **Advanced Web Development** — Humber College
- **Postgraduate Diploma in Artificial Intelligence** — CIMT College
- **BSc Computer Engineering** — University of Ghana

---

Open to backend and software engineering opportunities in Toronto and across Canada.
