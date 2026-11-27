# Anže Osterveršnik Črešnar: Technical Portfolio

I am a grant and business consultant who also designs, builds and runs software. My work combines national and international project applications, business analysis and project management with hands-on engineering: AI and LLM systems, process automation, API integrations, data pipelines and cloud deployment. I deliver software with AI coding agents inside a controlled, milestone-based process (see [How I work](#how-i-work)).

The value of this combination is that I can take a domain problem from the business side, such as procurement eligibility rules, grant scoring rubrics or B2B lead qualification, and turn it into a data model, deterministic rules, bounded AI steps and a deployed system. No hand-off between a business analyst and a separate engineering team is needed along the way.

This repository documents five projects in technical case studies, with screenshots from the running applications and architecture diagrams. The source repositories are private.

## Selected projects

| Project | What it is | Status | Main technologies |
|---|---|---|---|
| [**TenderPilot**](projects/tenderpilot/README.md) | Public procurement intelligence: tender discovery, matching to company profiles, AI document analysis and evidence-based bid/no-bid support. Winner of the public procurement challenge at a 48-hour AI hackathon (team MAVengers, November 2026), now being developed towards a marketable product. | Working prototype, deployed to test | Python, FastAPI, Next.js, PostgreSQL + pgvector, Gemini, Docker, GitHub Actions |
| [**P2 Grant Application Automation**](projects/grant-automation/README.md) | Task-driven, human-approved preparation of grant applications on a self-hosted n8n platform, with a Google Sheets task board | M0–M3 implemented and tested against fake services, including AI drafting (off by default); review and export planned | n8n, PostgreSQL, Google Sheets/Docs/Drive, Docker, Python tooling, GitHub Actions |
| [**Lead Agent**](projects/lead-agent/README.md) | Company-agnostic opportunity discovery for business development and marketing: lead search, entity resolution, ICP assessment with evidence, cost budgets | V1 complete and deployed; further agents planned | TypeScript, NestJS, PostgreSQL, Drizzle, Apify, LLM APIs, Google Sheets API |
| [**Kassa Agent**](projects/kassa-agent/README.md) | Daily revenue agent for a small retail chain: collects yesterday's revenue per shop from the POS reporting portal, keeps the history in Google Sheets, compares each shop with its own baseline and reports on Telegram | Implemented and unit-tested; daily schedule prepared | Python, Selenium, Google Sheets API, Telegram Bot API, Claude, GitHub Actions |
| [**OpenGrants**](projects/opengrants/README.md) | Product concept for digitalising grant acquisition, from call discovery to application preparation | Concept and engineering plan; P2 funding application not approved | Product design, business planning; proposed Angular + Django |

### TenderPilot

<a href="projects/tenderpilot/README.md"><img src="projects/tenderpilot/assets/08-eligibility-analysis.png" alt="TenderPilot detailed eligibility analysis with per-requirement evidence and dated steps" width="720"></a>

The application keeps three questions apart: *is the tender relevant* (score), *are we eligible* (GO / REVIEW / NO-GO, computed in code from cited per-requirement checks) and *do we want to bid* (user decision). Every open tender is digested from its documentation once and ranked for every company. A detailed eligibility analysis runs only on request, within a monthly quota. → [Case study](projects/tenderpilot/README.md)

### P2 Grant Application Automation

<a href="projects/grant-automation/README.md"><img src="projects/grant-automation/assets/05-action-core-execution.png" alt="n8n execution of the P2 task action core handling a brief extraction" width="720"></a>

A private, hardened n8n runtime with CI that imports and runs every workflow on a throwaway instance, with Google and Telegram replaced by a fake service. On top of it runs the P2 process: people request actions on a Google Sheets task board, and a dispatcher handles each request exactly once, with the rules in the project's own database. A project brief becomes candidate facts that only people confirm, contradictions open question tasks instead of overwriting, evidence is verified by a named person, and a daily digest summarises open work. AI drafts sections from confirmed facts only, into new documents, with spending caps checked before every call. → [Case study](projects/grant-automation/README.md)

### Lead Agent

A modular backend that discovers companies and buying signals, resolves them into deduplicated entities with provenance and assesses them per business with immutable evidence. Every paid data or AI call passes a budget check first. AI can only raise a score and route the company to a person; it never qualifies a lead by itself. There is no UI; see the architecture and data-flow diagrams. → [Case study](projects/lead-agent/README.md)

### Kassa Agent

A scheduled agent that replaces a daily portal login with a Telegram summary. Every shop is compared with its own normal (the same weekday in previous weeks, the trailing open-day average, month to date), and missing or zero-revenue days are flagged instead of dropped. Re-runs are idempotent and fill in missed days. All figures are computed in code; an optional Claude note only interprets them and cannot change a number. → [Case study](projects/kassa-agent/README.md)

### OpenGrants

<a href="projects/opengrants/README.md"><img src="projects/opengrants/assets/01-landing-page-2025.png" alt="OpenGrants 2025 concept landing page" width="720"></a>

Product design and business planning for a grant acquisition platform: problem hypotheses, user segments, feature catalogue, risk register, roadmap and a composable application-blueprint model that lets new funding calls be added as data rather than code. → [Case study](projects/opengrants/README.md)

## How the projects relate

```mermaid
flowchart LR
    consult["Grant and business<br/>consulting practice"] --> og["OpenGrants concept<br/>(2025)"]
    consult --> p2["P2 Grant Application<br/>Automation (n8n)"]
    consult --> bdo["Lead Agent<br/>(business development<br/>and marketing)"]
    retail["Small retail chain<br/>daily operations"] --> ka["Kassa Agent<br/>(daily revenue reporting)"]
    hack["AI hackathon<br/>public procurement challenge"] --> tp["TenderPilot<br/>(procurement, 2026)"]
    og --> og3["OpenGrants v3 plan<br/>(2026)"]
    tp -->|"proven patterns:<br/>ingest, cited digest,<br/>relevance vs eligibility,<br/>cost guards"| og3
```

The procurement and grant projects share one pattern:

1. Ingest official sources.
2. Read their documents once, with citations.
3. Match them to an organisation.
4. Separate relevance from eligibility.
5. Keep humans in charge of decisions and submissions.

## How I work

I build with AI coding agents (Claude Code) as a normal part of engineering, inside a delivery process I control.

| My responsibility | Agent's responsibility |
|---|---|
| Product definition, domain rules and architecture decisions | Implementation of an approved milestone plan |
| Milestone plans with scope, acceptance criteria and open questions | One milestone per branch and pull request, with tests and a written report |
| Review of every pull request; merge and deploy decisions | Never merges, deploys or changes production |
| Approval of anything with cost or external effect: paid AI or data calls, live scraping, emails, migrations | Uses fakes, synthetic data and dry runs until approved |
| Real-data verification and measurement | Records measurements and decisions in the repository |

The guardrails are written into each repository: agent instructions, decision records, CI gates and cost budgets. The approach is fast, and accountability stays with me.

## Core competencies

| Area | Evidence in this portfolio |
|---|---|
| **Grant and business consulting** | P2 rubric interpretation, evidence rules per scoring criterion and application lifecycle ([P2](projects/grant-automation/README.md)); funder landscape and application workflow design ([OpenGrants](projects/opengrants/README.md)) |
| **Business analysis and product design** | Relevance, eligibility and decision kept as separate concepts; provenance model; quota and fair-use rules ([TenderPilot](projects/tenderpilot/README.md)); feature catalogue, risk register, pilot metrics ([OpenGrants](projects/opengrants/README.md)) |
| **Project management** | Milestone plans with acceptance criteria and measured outcomes, one reviewed pull request per milestone, risk and decision logs (all projects) |
| **AI-augmented software delivery** | Directing AI coding agents through specifications, milestone plans, reviews and approval gates (all projects; see [How I work](#how-i-work)) |
| **Software development** | Multi-tenant web application (FastAPI, Next.js); modular NestJS backend with architecture tests; 180+ and 250+ automated tests respectively; scheduled Python agent with unit-tested pure analytics |
| **AI, LLM and retrieval** | Embedding-based ranking, cited document digests, structured outputs, provider-agnostic AI layer, deterministic verdicts on top of LLM checks, LLM commentary restricted to precomputed figures, prompt-injection containment, AI cost ledgers and budget guards |
| **Agentic and workflow systems** | Task-driven orchestration with exactly-once request handling, rules in SQL and human gates (n8n); bounded AI assistance inside deterministic pipelines (Lead Agent, Kassa Agent) |
| **Process automation and integrations** | Public procurement portal, business register lookups, data providers (Apify), POS reporting portal via browser automation, Google Sheets, Telegram bots, transactional email, n8n |
| **Data engineering** | Immutable source records vs effective state, versioning and change events, entity resolution, idempotent appends with gap filling, document extraction (PDF, DOCX, XLSX, ESPD XML), safe archive handling |
| **Cloud infrastructure and DevOps** | Docker Compose deployments on a shared Linux server, CI/CD to a container registry with migration and health gates, shared PostgreSQL and object storage, loopback-only services behind SSH tunnels or a reverse proxy |

## Technology overview

| Category | Technologies used across the projects |
|---|---|
| Languages | Python, TypeScript, SQL |
| Backend | FastAPI, SQLAlchemy, Alembic, Pydantic; NestJS, Drizzle ORM, Zod |
| Frontend | Next.js, React |
| Data | PostgreSQL 17, pgvector, PostgreSQL-backed job queues, S3-compatible object storage |
| AI | Google Gemini (generation and embeddings); OpenAI and Anthropic adapters; Anthropic Claude for report commentary; structured outputs |
| Automation | n8n (self-hosted), Apify, Selenium |
| Integrations | National procurement portal API, business register lookups, Google Sheets API, Telegram Bot API, transactional email API |
| DevOps | Docker, Docker Compose, GitHub Actions (CI/CD and scheduled jobs), container registry, Caddy, SSH-based deploys |
| Quality | pytest, Jest, ruff, ESLint, TypeScript type checks, architecture tests, CI migration checks |

## Implementation status at a glance

| Project | Implemented | Specified or planned |
|---|---|---|
| TenderPilot | Ingest, documents, profiles, matching, AI digest and screening, on-request eligibility analysis, notifications, admin, CI/CD, test deployment | Claude adapter, batch processing, evaluation set, row-level security, OCR, off-site backups |
| P2 Grant Automation | Hardened n8n platform, CI with import-and-run tests, publication guardrails; Google Sheets task board, exactly-once dispatcher, brief intake, fact and evidence registers, daily digest, AI section drafting under spending caps (tested against fakes; AI off by default) | Section review, cross-checks, approval and export, first run against the real services |
| Lead Agent | Opportunity Discovery V1 (WP0–WP12) with AI assistance, in production | Search continuation, scheduler, outreach agents |
| Kassa Agent | Portal collection, Sheets history with gap filling, baseline analytics, Telegram report and failure alerts, optional AI note, dry-run and demo modes, scheduled workflow | No further development planned at the moment |
| OpenGrants | 2025 landing page and mockup; 2026 planning package and contract proposal | All application functionality (M0–M8) |

## About this repository

- **Documentation only.** No source code from the private repositories is included.
- **Screenshots** were captured from locally running instances of the applications with Playwright at a desktop width of 1440 px. They show fictional companies and users, synthetic workflow data, and public procurement notices. Nothing in them is generated or reconstructed. Concept artefacts are labelled as such. The Kassa Agent example is the text output of its demo mode with synthetic data.
- **Diagrams** are written in Mermaid and rendered by GitHub. Diagrams of planned functionality are labelled as planned.
- **Numbers** (test counts, costs, volumes) come from the repositories and their recorded measurements at the time of writing (November 2026).

## Contact

**Anže Osterveršnik Črešnar**

- LinkedIn: [linkedin.com/in/anzeoc](https://www.linkedin.com/in/anzeoc)
- Email: [anze.oster@gmail.com](mailto:anze.oster@gmail.com)

---

© 2026 Anže Osterveršnik Črešnar. All rights reserved. See [LICENSE](LICENSE).
