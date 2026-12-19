<p align="center">
  <img src="assets/terminal-banner.svg" alt="ahmed-jamal-dev" width="100%" style="max-width: 100%;">
</p>

---

```bash
$ whoami
ahmed-jamal-dev
$ echo $ROLE
Full-Stack Developer · AI & Systems Engineer
$ cat focus_areas.txt
AI/ML Integration      → Python, FastAPI, n8n, Qdrant, Gemini API
Backend & Systems      → C#/.NET 10, TypeScript, Node.js, Docker
Data & Infrastructure  → PostgreSQL, Redis, Vector DBs, Docker Compose
Frontend & DX          → React, Vanilla JS, HTML/CSS, Design Systems
```

---

## `featured_projects/`

### `nexus-home/` ⭐ 1
```
AI-Powered Smart Home Management System
Stack: C# · .NET 10 · Clean Architecture · Vertical Slice · MediatR · EF Core · PostgreSQL
```
**Implemented:**
- Vertical Slice + Clean Architecture with MediatR, Entity Framework Core, PostgreSQL
- AI action auditing (`AIActionAudit`), AI-initiated device commands (`InitiatorType.Ai`)
- JWT Bearer tokens, role-based access control (PlatformRole, UserPlatformRole)
- Platform audit logging, AI action outcome tracking (Success/Failure/Denied/Error)
- EF Core with PostgreSQL, durable device command lifecycle (7 states, idempotency)
- Docker Compose, automated migrations, health checks (liveness/readiness)

**Exploratory / Planned:**
- Real-time telemetry streaming (SignalR — not yet implemented)
- Redis caching layer (health check reference only)
- Natural language device control & predictive automation routines

[`github.com/ahmed-jamal-dev/Nexus-Home`](https://github.com/ahmed-jamal-dev/Nexus-Home)

---

### `book-agent/`
```
Local-First AI Document Intelligence
Stack: Python · FastAPI · n8n · Qdrant · PyMuPDF · Docker Compose
```
- RAG Pipeline: n8n workflow orchestration + Qdrant vector search + Gemini embeddings
- PDF Processing: PyMuPDF for text extraction, page rendering, coordinate mapping
- Architecture: Microservices via Docker Compose (UI, n8n, PDF Worker, Qdrant, PostgreSQL)
- Evidence-Based Answers: Answers cite exact page numbers with visual highlights
- Privacy-First: Zero external dependencies for document processing

[`github.com/ahmed-jamal-dev/book-agent`](https://github.com/ahmed-jamal-dev/book-agent)

---

### `zakerly/` ⭐ 1
```
Full-Stack Application Platform
Stack: TypeScript · C# · Docker · Clean Architecture
```
- Architecture: Clean Architecture with API, Application, Domain, Infrastructure, CLI projects
- Frontend: TypeScript-based SPA with component-driven architecture (separate `frontend` directory)
- Backend: C#/.NET 10 API with structured project layout and health checks
- DevOps: Multi-stage Docker builds (build → runtime), docker-compose, non-root container user
- Planning: Documented frontend architecture and component specifications (`frontend-plan`)

[`github.com/ahmed-jamal-dev/Zakerly`](https://github.com/ahmed-jamal-dev/Zakerly)

---

### `eldokkan/`
```
E-Commerce Backend System
Stack: TypeScript · Node.js · Express · Prisma · PostgreSQL
```
- Architecture: Modular monolith with clear domain boundaries (Controllers, APIs, middleware, routes, types)
- API Design: RESTful endpoints with Express, consistent error handling, JWT authentication
- Data Layer: Type-safe database operations with Prisma ORM, PostgreSQL, migration management
- Security: bcryptjs password hashing, jsonwebtoken for auth, CORS configuration
- DevOps: Docker (prod + dev), docker-compose, pnpm, TypeScript strict mode

[`github.com/ahmed-jamal-dev/Eldokkan`](https://github.com/ahmed-jamal-dev/Eldokkan)

---

## `tech_stack/`

```
├── languages/
│   ├── csharp      ████████████████████  Primary (.NET 10)
│   ├── typescript  ██████████████████    Daily driver
│   ├── python      ████████████████      AI/ML, scripting
│   ├── javascript  ██████████████        Node.js, browser
│   └── dockerfile  ████████████          Containerization
│
├── frameworks/
│   ├── dotnet      ████████████████████  .NET 10, EF Core, MediatR
│   ├── fastapi     ████████████████      Python APIs
│   ├── express     ████████████████      Node.js APIs
│   ├── n8n         ████████████████      Workflow orchestration
│   └── prisma      ████████████████      Type-safe ORM
│
├── data_ai/
│   ├── postgresql  ████████████████████  Primary datastore
│   ├── qdrant      ██████████████████    Vector search
│   ├── redis       ████████████████      Caching, sessions
│   └── gemini      ████████████████      Embeddings, LLM
│
└── architecture/
    ├── clean_arch  ████████████████████  Domain-driven, testable
    ├── vertical    ██████████████████    Feature-first slices
    ├── ddd         ██████████████████    Rich domain models
    ├── event_driven████████████████      Decoupled services
    └── rag         ██████████████████    Retrieval-augmented gen
```

---

## `github_stats/`

```
┌─────────────────────────────────────────────────────────────┐
│  GitHub Overview                                            │
├─────────────────────────────────────────────────────────────┤
│  ![GitHub Stats](https://github-readme-stats.vercel.app/   │
│   api?username=ahmed-jamal-dev&show_icons=true&            │
│   theme=github_dark_dimmed&hide_border=true&               │
│   count_private=true&include_all_commits=true&             │
│   custom_title=GitHub%20Overview)                          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  Most Used Languages                                        │
├─────────────────────────────────────────────────────────────┤
│  ![Top Languages](https://github-readme-stats.vercel.app/  │
│   api/top-langs/?username=ahmed-jamal-dev&                 │
│   layout=compact&theme=github_dark_dimmed&hide_border=true │
│   &langs_count=8&custom_title=Most%20Used%20Languages)     │
└─────────────────────────────────────────────────────────────┘
```

---

## `contribution_graph/`

```
![Contribution Snake](https://raw.githubusercontent.com/ahmed-jamal-dev/ahmed-jamal-dev/dist/github-contribution-grid-snake.svg)
```

---

## `contacts/`

```
┌─────────────────────────────────────────────────────────────┐
│  $ cat contacts.json                                       │
├─────────────────────────────────────────────────────────────┤
│  {                                                         │
│    "github":  "https://github.com/ahmed-jamal-dev",        │
│    "linkedin": "https://www.linkedin.com/in/dev-ahmed-jamal/", │
│    "email":   "dev.ahmed.jamal@gmail.com"                  │
│  }                                                         │
└─────────────────────────────────────────────────────────────┘
```

---

```bash
$ echo "Built with intention · Designed for clarity · Shipped with pride"
Built with intention · Designed for clarity · Shipped with pride
$ date
December 2026
```