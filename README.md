<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Vanderson Santos — Principal Engineer & Tech Lead" src="./assets/header-light.svg" width="100%" />
</picture>

<p align="left">
  <a href="https://www.linkedin.com/in/vandersonsantos">LinkedIn</a> &nbsp;/&nbsp;
  <a href="https://talvoro.app">Talvoro</a> &nbsp;/&nbsp;
  <a href="mailto:vcsantos@gmail.com">vcsantos@gmail.com</a> &nbsp;/&nbsp;
  <strong>Open to global remote opportunities</strong> (Brazil, UTC-3 — US &amp; EU overlap)
</p>

I am a **Principal Engineer & Tech Lead** based in Brazil with 20+ years in software engineering and 7+ years leading development teams. Over the past decade my work has focused on multi-tenant SaaS products (HR Tech / ATS and Healthcare), Kubernetes infrastructure, and practical AI systems in production.

Most of my day-to-day commits live in private company repositories, which is why the activity graph is mostly private work. Publicly, I lead the architecture and engineering of **Talvoro** ([talvoro.app](https://talvoro.app)), an open-source AI-native ATS written in Rust and React, alongside smaller tools from my own engineering workflow.

---

### Open Source

#### [talvoro/talvoro](https://github.com/talvoro/talvoro) — Open-Source AI-Native ATS
Global-first Applicant Tracking System under an open-core model (`AGPL-3.0` + Enterprise), at [talvoro.app](https://talvoro.app).

- **Stack:** Rust workspace (`Axum`, `SQLx`, `Tokio`, `Underway`, `utoipa` OpenAPI 3.1, `rustls`), PostgreSQL 17 with `pgvector`, and React 19 + TanStack + Tailwind CSS v4.
- **Compliance & auditability:** Built around candidate consent, explainable match criteria with citations, hash-chained AI audit logs, blind scorecards, and modular country packs (US/FCRA, EU/GDPR & AI Act, Brazil/LGPD).
- **Engineering rigor:** Documented with [ADRs](https://github.com/talvoro/talvoro/tree/main/docs/adr) and formal specs, with property-based tests (`proptest`), transactional outbox events, Playwright E2E suites, and merge-queue CI checks.

#### Additional Public Repositories
- **[unified-ai-memory](https://github.com/vandersoncostasantos/unified-ai-memory)** — Local semantic memory indexer (Python + Qdrant) that indexes conversations across coding agents (Claude Code, OpenCode, Cursor, Antigravity) for cross-tool natural-language search.
- **[zendesk-exporter](https://github.com/vandersoncostasantos/zendesk-exporter)** — Bun/TypeScript CLI for exporting Zendesk users and tickets to CSV/JSON with cursor pagination, rate-limit backoff, resumable failure logs, and standalone cross-platform binaries.
- **[agent-skills](https://github.com/vandersoncostasantos/agent-skills)** — Small set of coding-agent workflows I wrote for daily production work (adversarial code review, static maintainability audits, structured UI design, and git worktree cleanup).

---

### Production & Enterprise Experience

| Product / Role | What I Build & Own | Stack |
| :--- | :--- | :--- |
| **[Compleo](https://compleo.com.br)**<br>Principal Software Engineer *(2017–Present)* | Principal engineer on a multi-tenant recruitment SaaS (ATS). Built a bare-metal Kubernetes platform (Proxmox, RKE2) managed with Argo CD GitOps, then moved production to DigitalOcean Kubernetes with Terraform and workload-isolated node pools (memory, CPU, and scale-to-zero batch/migration pools). Built a remote MCP server with its own OAuth authorization server so AI assistants can query jobs, candidates, and analytics securely, plus an isolated AI resume-parsing service, WhatsApp candidate messaging, career portals, and client data migrations. | TypeScript, Bun, Elysia, Next.js, React, MongoDB, Elasticsearch, Redis, BullMQ, RabbitMQ, MCP, Kubernetes, Terraform, Argo CD, AWS |
| **[Clinivio](https://clinivio.com.br)**<br>Founder *(2026–Present)* | Founded and architected a multi-tenant healthcare SaaS: clinical CRM, patient portal, and an isolated real-time WhatsApp messaging product. Built tenant isolation with PostgreSQL Row-Level Security (RLS), KMS-backed encryption of patient data, billing and scheduling workflows, and automated Playwright E2E suites, delivered through an AI multi-agent development workflow with an in-house PR review bot. | TypeScript, Bun, Elysia, Next.js, React 19, Astro, PostgreSQL (RLS), Redis, BullMQ, WebSockets, Docker |
| **Earlier Leadership**<br>Adaptworks · Groupon · Emphasys *(2005–2017)* | Tech Lead at Adaptworks (team of 5) and Software Engineering Team Lead at Groupon Brazil (4+ years leading engineering teams, hiring, and e-commerce architecture), preceded by enterprise and foreign-trade systems at Emphasys. | C#, .NET, ASP.NET, SQL Server, JavaScript, Azure DevOps, Scrum / Kanban |

---

### Technical Stack

- **Languages:** TypeScript, Rust, Python, SQL, C#
- **Backend & Distributed Systems:** Axum, Elysia, Bun, Node.js, Express, OpenAPI 3.1, WebSockets, BullMQ, RabbitMQ, Transactional Outbox, PostgreSQL RLS
- **Frontend:** React 19, Next.js, TanStack (Router, Query, Start), Vite, Astro, Tailwind CSS, Playwright
- **Data & Search:** PostgreSQL (`pgvector`), MongoDB, Elasticsearch, Redis, DynamoDB, Qdrant
- **Cloud, Kubernetes & Ops:** Kubernetes (DOKS, RKE2), Terraform, ArgoCD, Helm, Docker, AWS (S3, Lambda, KMS, Cognito, CloudFormation), DigitalOcean, GitHub Actions, Prometheus, Loki, Grafana, OpenTelemetry, Sentry
- **AI Engineering:** Auditable LLM gateways, structured extraction, semantic retrieval (`pgvector`, `Qdrant`), multi-agent review workflows, and evaluation pipelines

---

### Background & Contact

- **Languages:** Portuguese (Native), English (Upper-Intermediate, B2), Spanish (Intermediate, B1)
- **Certifications:** Professional Scrum Master I (PSM I), ITIL Foundation; PMP (held 2015–2018)
- **Reach me:** [linkedin.com/in/vandersonsantos](https://www.linkedin.com/in/vandersonsantos) or [vcsantos@gmail.com](mailto:vcsantos@gmail.com)
