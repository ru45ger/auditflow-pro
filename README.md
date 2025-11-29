# AuditFlow Pro

Enterprise audit & compliance management platform designed for aerospace and high-reliability organisations.  
AuditFlow Pro connects ISO 19011 audit workflows with AS9100 / AS9110, ISO 9001, ISO 14001, ISO 45001, and MAR / military aviation requirements.

## Key features

- Audit lifecycle management: planning, execution, reporting, follow-up and closure
- Nonconformity, CAPA and opportunity tracking
- Risk-based audit planning aligned with ISO 19011 and ISO 31000 principles
- Training & certification tracking for auditors and staff
- Management review inputs and executive dashboards
- Multi-site and multi-standard support (ISO, AS91xx, MAR / military)

## Tech stack

- Frontend: React, TypeScript, Tailwind CSS, shadcn/ui
- Backend: Node.js, Express, TypeScript
- Database: PostgreSQL with Drizzle ORM
- APIs: REST JSON, integration hooks for external systems
- Tooling: Docker, GitHub, Replit, OpenAI / Anthropic for AI-assisted features

## Repository structure

Planned high-level structure for this monorepo:

```text
auditflow-pro/
├─ frontend/          # React + TypeScript + Tailwind + shadcn/ui app
│  ├─ src/
│  └─ public/
├─ backend/           # Node + Express + TypeScript API
│  ├─ src/
│  └─ prisma-or-drizzle/
├─ docs/              # Architecture, data model, ISO mappings, diagrams
├─ infra/             # Docker, deployment and environment configs
├─ .github/           # Workflows (CI, lint, tests) and issue templates
├─ README.md
├─ LICENSE
└─ package.json or workspace config

