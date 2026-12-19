<p align="center">
  <img src="assets/hero-banner-static.svg" alt="Ahmed Jamal - Full-Stack Developer · AI & Systems Engineer" width="100%" style="max-width: 1280px; border-radius: 12px; border: 1px solid #272F42;">
</p>

<details>
<summary><strong>🎨 View animated source asset</strong> (animations disabled on GitHub)</summary>
<p>The original animated hero banner with gradient cycling, floating brackets, and blinking cursor is preserved at <code>assets/hero-banner.svg</code>. GitHub's Markdown renderer strips SMIL animations, CSS keyframes, and custom fonts — this static version ensures consistent rendering.</p>
</details>

---

## 🎯 About Me

I'm a **Full-Stack Developer** specializing in **AI-powered applications**, **distributed systems**, and **developer tooling**. My work sits at the intersection of **machine learning**, **systems programming**, and **clean architecture** — building products that are both technically rigorous and genuinely useful.

### What I Focus On

| Domain | Technologies | Highlights |
|--------|--------------|------------|
| **AI & ML Integration** | Python, FastAPI, n8n, Qdrant, Gemini API | RAG pipelines, semantic search, agentic workflows |
| **Backend & Systems** | C#/.NET 8, TypeScript, Node.js, Docker | Clean Architecture, Vertical Slice, Domain-Driven Design |
| **Data & Infrastructure** | PostgreSQL, Redis, Vector DBs, Docker Compose | Scalable data models, event-driven architectures |
| **Frontend & DX** | React, Vanilla JS, HTML/CSS, Design Systems | Accessible, performant, developer-friendly interfaces |

---

## 🏗️ Featured Projects

### [Nexus-Home](https://github.com/ahmed-jamal-dev/Nexus-Home) ⭐ 1
**AI-Powered Smart Home Management System** · C# · .NET 10 · Clean Architecture · Vertical Slice

> A comprehensive home automation platform with AI-driven device orchestration, real-time telemetry, and multi-tenant permissions.

**Implemented:**
- **Architecture**: Vertical Slice + Clean Architecture with MediatR, Entity Framework Core, PostgreSQL
- **AI Integration**: AI action auditing (`AIActionAudit`), AI-initiated device commands (`InitiatorType.Ai`), command lifecycle management
- **Authentication & Authorization**: JWT Bearer tokens, role-based access control (PlatformRole, UserPlatformRole), granular permission policies
- **Audit & Observability**: Platform audit logging, AI action outcome tracking (Success/Failure/Denied/Error), OpenAPI/Swagger
- **Data Layer**: EF Core with PostgreSQL, durable device command lifecycle (7 states, idempotency), device telemetry entities
- **Deployment**: Docker Compose, automated migrations, health checks (liveness/readiness)

**Exploratory / Planned:**
- Real-time telemetry streaming (SignalR — not yet implemented)
- Redis caching layer (health check reference only)
- Natural language device control & predictive automation routines (planned)

---

### [book-agent](https://github.com/ahmed-jamal-dev/book-agent)
**Local-First AI Document Intelligence** · Python · FastAPI · n8n · Qdrant · PyMuPDF

> Upload PDFs, ask questions in natural language, get answers with highlighted evidence from exact source pages — all running locally.

- **RAG Pipeline**: n8n workflow orchestration + Qdrant vector search + Gemini embeddings
- **PDF Processing**: PyMuPDF for text extraction, page rendering, and coordinate mapping
- **Architecture**: Microservices via Docker Compose (UI, n8n, PDF Worker, Qdrant, PostgreSQL)
- **Evidence-Based Answers**: Answers cite exact page numbers with visual highlights
- **Privacy-First**: Zero external dependencies for document processing

---

### [Zakerly](https://github.com/ahmed-jamal-dev/Zakerly) ⭐ 1
**Full-Stack Application Platform** · TypeScript · C# · Docker

> Modern application with separated frontend/backend architecture, containerized deployment, and CI/CD readiness.

- **Architecture**: Clean Architecture with API, Application, Domain, Infrastructure, CLI projects
- **Frontend**: TypeScript-based SPA with component-driven architecture (separate `frontend` directory)
- **Backend**: C#/.NET 10 API with structured project layout and health checks
- **DevOps**: **Multi-stage Docker builds** (build → runtime), docker-compose for local development, non-root container user
- **Planning**: Documented frontend architecture and component specifications (`frontend-plan`)

---

### [Eldokkan](https://github.com/ahmed-jamal-dev/Eldokkan)
**E-Commerce Backend System** · TypeScript · Node.js · Express · Prisma

> Scalable e-commerce server with modular architecture, built for extensibility and maintainability.

- **Architecture**: Modular monolith with clear domain boundaries (Controllers, APIs, middleware, routes, types)
- **API Design**: RESTful endpoints with Express, consistent error handling, JWT authentication
- **Data Layer**: **Type-safe database operations** with Prisma ORM, PostgreSQL, migration management
- **Security**: bcryptjs password hashing, jsonwebtoken for auth, CORS configuration
- **DevOps**: Docker (prod + dev), docker-compose, pnpm package management, TypeScript strict mode

---

## 🛠️ Tech Stack

### Languages & Runtimes
<div align="center">

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

### Frameworks & Libraries
<div align="center">

![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Entity Framework](https://img.shields.io/badge/EF_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![MediatR](https://img.shields.io/badge/MediatR-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)

</div>

### Data & AI
<div align="center">

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-2BB54D?style=for-the-badge&logo=qdrant&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=google&logoColor=white)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

### Architecture & Practices
<div align="center">

![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Vertical Slice](https://img.shields.io/badge/Vertical_Slice-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Domain-Driven Design](https://img.shields.io/badge/DDD-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Event-Driven](https://img.shields.io/badge/Event_Driven-512BD4?style=for-the-badge&logo=apachekafka&logoColor=white)
![RAG](https://img.shields.io/badge/RAG_Pipelines-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## 📊 GitHub Analytics

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=ahmed-jamal-dev&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true&custom_title=GitHub%20Overview)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=ahmed-jamal-dev&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&custom_title=Most%20Used%20Languages)

</div>

<div align="center">

![Contribution Snake](https://raw.githubusercontent.com/ahmed-jamal-dev/ahmed-jamal-dev/dist/github-contribution-grid-snake.svg)

</div>

---

## 🤝 Let's Connect

<div align="center">

| Platform | Handle | Purpose |
|----------|--------|---------|
| **GitHub** | [@ahmed-jamal-dev](https://github.com/ahmed-jamal-dev) | Code, projects, contributions |
| **LinkedIn** | [dev-ahmed-jamal](https://www.linkedin.com/in/dev-ahmed-jamal/) | Professional network, opportunities |
| **Email** | [dev.ahmed.jamal@gmail.com](mailto:dev.ahmed.jamal@gmail.com) | Direct contact, collaborations |

</div>

---

<div align="center">

*Built with intention · Designed for clarity · Shipped with pride*

**Last updated**: December 2026

</div>