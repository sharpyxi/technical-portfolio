# TenderPilot: public procurement intelligence

> **Status:** working prototype, deployed to a test environment. Milestones M0–M4 are complete and M5 (hardening) is in progress. Development continues towards a marketable product.
> **Recognition:** winning solution of the public procurement challenge at a 48-hour AI hackathon (13–15 November 2026, team MAVengers).
> **UI and AI output language:** Slovenian. Screenshots use fictional companies and users, and public procurement notices.

[← Back to portfolio](../../README.md)

## Contents

- [Executive overview](#executive-overview)
- [Business problem and target users](#business-problem-and-target-users)
- [Product design and functional scope](#product-design-and-functional-scope)
- [My contribution](#my-contribution)
- [Implemented functionality](#implemented-functionality)
- [Technology stack](#technology-stack)
- [High-level architecture](#high-level-architecture)
- [Data flows and integrations](#data-flows-and-integrations)
- [AI implementation and orchestration](#ai-implementation-and-orchestration)
- [Infrastructure and deployment](#infrastructure-and-deployment)
- [Security and reliability](#security-and-reliability)
- [Screenshots and demonstration](#screenshots-and-demonstration)
- [Current development status](#current-development-status)
- [Planned improvements](#planned-improvements)

## Executive overview

TenderPilot is a multi-tenant web application for Slovenian companies that bid for public contracts. Twice a day it collects new tenders from the national procurement portal (e-Naročanje) and downloads and reads their documentation. It then ranks every open tender for each company profile. On request, it produces an evidence-based eligibility assessment and a dated preparation checklist for a specific tender.

The product rests on one design decision: three questions are kept apart and never merged into a single score.

| Question | Answered by | Output |
|---|---|---|
| Is this tender relevant to us? | Rules, embeddings and a low-cost LLM screening | Relevance score 0–100 |
| Are we eligible to bid? | Per-requirement checks by an LLM; the verdict is **computed in code** | GO / REVIEW / NO-GO |
| Do we want to bid? | The user | interested / dismissed / preparing / submitted |

A high relevance score never implies eligibility. A GO verdict needs every mandatory requirement to be met *and evidenced*, plus complete tender documentation.

## Business problem and target users

**Problem.** The national portal lists about 900 open calls for tenders at any time and about 50 new ones per working day (measured on 12 November 2026: 7,740 notices in 90 days). The requirements that decide whether a company can bid are not in the notice. They sit in ZIP archives of DOCX, PDF, XLSX and ESPD files, often dozens of pages per tender. Small and mid-sized bidders therefore either miss suitable tenders or spend hours reading documentation for tenders they cannot win.

**Target users**

- SMEs that bid for public contracts themselves, typically in construction, IT, services and supply.
- Bid managers and owners in those companies who need a shortlist and a go/no-go basis, not another search screen.
- Later: consultants who prepare bids for several client companies. Multi-company users are already supported.

## Product design and functional scope

The user journey runs from company profiling to a bid decision:

```mermaid
flowchart LR
    A["Company profile<br/>services, CPV codes, references,<br/>staff certificates, compliance"] --> B["Tender discovery<br/>all open tenders,<br/>ranked per company"]
    B --> C["Matching<br/>relevance score +<br/>AI screening"]
    C --> D["Document analysis<br/>shared AI digest with<br/>cited requirements"]
    D --> E["Decision support<br/>eligibility checklist,<br/>risks, dated to-dos"]
    E --> F["User decision<br/>interested / preparing /<br/>submitted"]
```

Product rules that shape the scope:

- **Explicit request for expensive work.** The detailed eligibility analysis runs only when a user asks for it ("Podrobna analiza"). It is limited by a monthly quota per company and is never started by scores, pins or schedules.
- **Provenance on every fact.** Profile facts are *self-declared*, *evidence attached* or *verified*. Tender facts are *official* (notice data) or *AI interpretation* with a document and section reference. The UI labels each one.
- **Change handling.** Corrections, deadline extensions and Q&A answers create a new tender version. Profile edits create a new profile version. Both mark affected assessments as STALE instead of silently re-running AI.
- **Shared reading, private judgement.** Each tender's documents are digested once and the digest is shared by all companies. Assessments, analyses and decisions belong to a single company.

## My contribution

**Roles:** product owner, domain and business analyst, solution architect, and reviewer of all implementation work.

**Delivery approach.** AI-augmented engineering with an AI coding agent (Claude Code):

- I defined the product, the business rules and the architecture, and approved a plan with acceptance criteria for each milestone.
- The agent implemented one milestone per branch and pull request.
- I reviewed and merged every pull request, ran the real-data verifications and decided what was deployed.

**Timeline:**

| Phase | Dates | Scope (from the repository history) |
|---|---|---|
| Hackathon | 13–15 Nov 2026 | Product plan, portal scraper proof of concept, foundation (M0), scheduled ingest (M1), document pipeline (M2) |
| Post-hackathon development | 18–25 Nov 2026, ongoing | Shared-server deployment, profiles and AI matching (M3), on-request eligibility analysis and notifications (M4), company onboarding and hardening (M5), aimed at a marketable product |

**Hackathon team (MAVengers):** Vuk Papić, Marko Spasovski, Andrej Bokonjić and Anže Osterveršnik Črešnar.

**Verified from the repository:**

- All 31 commits and 10 merged pull requests in the development repository this case study is based on are under my account. They cover the hackathon milestones and all post-hackathon development.
- The plan document covers:
  - product scope;
  - business rules (relevance / eligibility / decision);
  - architecture and data model;
  - cost estimates and milestone acceptance criteria;
  - the decisions taken at each milestone.

## Implemented functionality

Verified against the code, migrations and tests (183 test functions, 12 database migrations).

| Area | Implemented |
|---|---|
| **Ingest** | Scheduled runs twice a day with an incremental search window and a request budget per run. Immutable official notices are kept apart from each tender's current effective state. Corrections are versioned and a deadline extension reopens a tender. Change history, hourly expiry and Q&A polling for watched tenders are included. |
| **Admin ingestion** | Ingest a single notice by number, URL or id. Manual tender entry and manual document upload cover restricted or external documentation. A manual run button shares the portal's daily limit and has a cooldown. |
| **Documents** | Every open tender's archives are downloaded and deduplicated by hash. Safe unzip, then text extraction per PDF page, per DOCX section, per XLSX/XLS sheet and from legacy .doc. ESPD XML is parsed into structured criteria. A completeness status per tender (complete / partial / missing / external) blocks GO when documentation is incomplete. |
| **Company profile** | A versioned profile with services, CPV codes (searchable picker), regions, value range, references, staff with certificate expiry dates, partnerships, financials, compliance and evidence uploads. Each fact has a verification level. |
| **Company onboarding** | Users can manage several companies and switch between them. Register lookup by company registration number uses the official business register plus a business directory. AI reads up to three pages of the company website and suggests CPV codes, validated against the official code list. |
| **Matching** | A preliminary relevance score for every open tender × company. It combines embedding similarity with CPV-hierarchy, region and value fit, and CPV acts as a score, not a filter, because tenders are often miscoded. LLM screening then gives the AI relevance, reasons, blockers and unknowns. |
| **Detailed analysis** | Per-requirement checks with evidence and provenance. GO / REVIEW / NO-GO is computed in code. Risks, and to-dos with due dates computed from the tender's key dates. Monthly quota with idempotent reservation and refund on failure. |
| **Views** | All-open-tenders table with server-side filters, plus opportunity cards (top 10 + pinned, max 10 pins per company) and a tender detail view. The detail view shows the relevance explanation, eligibility checklist, digest, documents, assessment history and change history. |
| **Collaboration** | Organisations with owner and member roles, invitations by link or email. A platform-admin role is kept separate from organisation roles. |
| **Notifications** | Daily overview (skipped when empty), high-relevance alerts sent once per member and tender, invitations and password reset. Toggles per member. |
| **Operations** | AI cost report by task and company, daily budget guard, ingest-run history, per-company AI switch and a health endpoint. |

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | Python 3.12+, FastAPI, SQLAlchemy 2, Alembic, Pydantic v2 |
| Background jobs | Procrastinate (PostgreSQL-backed job queue and periodic tasks, no Redis) |
| Database | PostgreSQL 17 with pgvector, `pg_trgm` and `unaccent` (accent-insensitive Slovenian search) |
| File storage | S3-compatible object storage (Garage), private bucket, accessed with boto3 |
| Document processing | pypdf, python-docx, openpyxl, xlrd, defusedxml, legacy .doc conversion |
| Frontend | Next.js 16, React 19, TypeScript |
| AI | Google Gemini (generation and embeddings) behind a provider-agnostic interface |
| Email | Transactional email HTTP API in production, Mailpit in development, Jinja templates |
| Auth | Argon2 password hashing, signed session tokens in httpOnly cookies, session invalidation on password reset |
| Delivery | Docker Compose, Caddy (internal routing), GitHub Actions CI/CD, GitHub Container Registry |
| Quality | pytest (unit and integration against a real PostgreSQL), ruff, ESLint, TypeScript type checks |

## High-level architecture

```mermaid
flowchart LR
    portal[("e-Naročanje<br/>public procurement portal")]
    register[("Business register<br/>lookup provider")]
    llm[("LLM and embedding API")]
    mail[("Transactional<br/>email API")]

    subgraph app["TenderPilot (Docker Compose)"]
        direction TB
        ui["Next.js UI<br/>(Slovenian)"]
        api["FastAPI<br/>REST API"]
        worker["Worker<br/>scheduled and queued jobs"]
        router["Caddy<br/>internal router"]
    end

    subgraph data["Shared data services"]
        pg[("PostgreSQL<br/>+ pgvector<br/>+ job queue")]
        s3[("S3-compatible<br/>object storage")]
    end

    user(["Company users"]) --> router
    router --> ui
    router --> api
    ui --> api
    api --> pg
    api --> s3
    worker --> pg
    worker --> s3
    worker -->|"max 2 runs/day,<br/>request budget"| portal
    worker --> llm
    api -->|"on explicit request"| llm
    api --> register
    worker --> mail
```

- The API and the worker run from the same backend image. The worker hosts scheduled ingest, document processing, the AI pass, emails and retention jobs.
- PostgreSQL holds both the application data and the job queue, so there is no separate broker.
- Original documents are stored once per content hash in a private bucket. Users download them only through the API.

## Data flows and integrations

```mermaid
flowchart TD
    subgraph shared["Shared by all companies (once per tender version)"]
        I["Step 1: Ingest<br/>new and corrected notices"] --> N["Immutable notices<br/>+ effective tender state"]
        N --> D["Step 2: Documents<br/>download, safe unzip,<br/>extract text per page/section"]
        D --> G["Step 3: AI digest<br/>requirements, forms, guarantees,<br/>key dates, award criteria,<br/>inconsistencies, with sources"]
        G --> X["Code cross-check<br/>against ESPD criteria"]
    end

    subgraph perorg["Per company"]
        P["Company profile<br/>(versioned, with provenance)"] --> F
        F["Step 4: Prefilter<br/>rules + embeddings, no LLM"] --> S["Step 5: AI screening<br/>relevance, blockers, unknowns"]
        S --> R{"User requests<br/>detailed analysis?"}
        R -- yes --> A["Step 6: Eligibility analysis<br/>per-requirement checks"]
        A --> E["Eligibility computed in code<br/>GO / REVIEW / NO-GO<br/>+ dated to-do list"]
    end

    N --> F
    X --> S
    X --> A
```

| Integration | Purpose | Notes |
|---|---|---|
| e-Naročanje (national procurement portal) | Notices, dossiers, corrections, Q&A, document archives, code lists | The portal asks for at most 2 automated runs per day. Polite request rate, a request budget per run, and partial runs that resume. |
| Business register and directory lookup (via Apify actors) | Company data from the registration number during onboarding | Results cached for 30 days. Runs only on an explicit lookup. |
| Gemini API | Digest, screening, company suggestions, eligibility analysis, embeddings | Every call is logged with tokens, latency and cost. |
| Transactional email API | Invitations, password reset, daily overview, alerts | Own templates. Mailpit in development. |

## AI implementation and orchestration

**Retrieval-augmented, grounded pipeline.** Tender and profile texts are embedded and stored with pgvector. Semantic similarity, combined with rule-based components, ranks every open tender for every company. The LLM steps that follow work only on grounded inputs: the extracted tender documentation and the company profile. Each extracted requirement carries a reference to the source document and section.

| Task | Tier | Model in the current build | Trigger |
|---|---|---|---|
| Tender digest | Low-cost model | `gemini-3.1-flash-lite` | Once per tender version, shared |
| Screening | Low-cost model | `gemini-3.1-flash-lite` | New tenders matching enabled test companies; manual "rate with AI" |
| Company suggestions | Low-cost model | `gemini-3.1-flash-lite` | On onboarding |
| Eligibility analysis + to-dos | Stronger reasoning model | `gemini-3-flash-preview` | Explicit user request only |
| Embeddings | Embedding model | `gemini-embedding-001` | Changed tender or profile text |

Design choices:

- **Provider-agnostic interface.** The pipeline names a *task*, and a registry maps each task to a provider and model from configuration. A fake provider serves tests and CI. Gemini is the provider in use; a Claude adapter is planned behind the same interface.
- **Structured outputs only.** Every AI result is validated against a typed schema, and prompts are versioned files. Results store the prompt, profile and tender versions they were based on.
- **Decisions stay in code.** The model returns per-requirement checks. The GO / REVIEW / NO-GO verdict, the blocking rules (incomplete documents, certificates that expire before the deadline) and to-do due dates are computed deterministically. Screening can never return GO.
- **Recall before precision.** A code cross-check against the structured ESPD criteria adds requirement categories the digest missed. They appear as "unverified", so the user checks them.
- **Prompt-injection containment.** Document text is wrapped as data, the model gets no tools, and only schema-valid output is accepted.
- **Cost control.** Daily and per-minute request caps, a daily budget guard that pauses background AI, and a monthly analysis quota per company. The quota is reserved when a job is queued, confirmed on success and refunded on failure.

**Measured on real tenders** (paid-tier price equivalents, development runs on the free tier):

| Step | Typical input | Latency (median) | Cost per item |
|---|---|---|---|
| Digest | ~22k tokens of document text | ~9 s | ~$0.009 |
| Screening | ~3k tokens | ~5 s | ~$0.0015 |
| Eligibility analysis | ~25k tokens | 17 s (first run) | ~$0.02 |

Example of a decision the AI layer supports: an IBM licence-renewal tender scored 83 in the rule-based prefilter for an IT test company. AI screening lowered it to 35 because the tender required an authorised IBM partner, which the profile did not list.

## Infrastructure and deployment

```mermaid
flowchart LR
    dev["Feature branch<br/>one milestone = one PR"] --> ci["CI<br/>lint, typecheck, tests,<br/>migration checks, image build"]
    ci --> review["Review and merge<br/>to main"]
    review --> cd["CD<br/>build images, push to registry"]
    cd --> deploy["Deploy script on server<br/>checks, pull, migrations,<br/>restart, health check"]
    deploy --> server[("Shared Linux server<br/>reverse proxy with TLS")]
```

- **Environments.** Local development uses its own PostgreSQL, object storage and Mailpit with hot reload, and never runs scheduled portal ingest. The test deployment runs on a shared server next to other applications. It uses a shared PostgreSQL instance and a shared object store, each with an app-specific database, user and bucket.
- **CI** runs four checks. It verifies that migrations are in sync with the models and that they run **without superuser rights**, as on the shared server. It also runs backend tests against a real PostgreSQL and the frontend lint, typecheck and build.
- **Deploy** happens on every merge to `main`. Images are built and pushed to the registry, then a deploy script on the server runs checks, pulls images, runs one-off migrations, restarts with `--wait` and verifies `/health`.
- **Shared-server rules.** The production compose has no database service. The connection comes only from configuration, connection pools are small, ports are bound to localhost only, and secrets exist only in the server's environment file.

## Security and reliability

| Concern | Measures in the current build |
|---|---|
| Tenant isolation | Every tenant row carries the organisation id, and a request dependency injects the current organisation. API tests check that one organisation cannot read another's data. |
| Untrusted documents | Archive limits on member count, total size, compression ratio and nesting depth, with path traversal blocked. Each file is parsed in a separate process with a memory cap and timeout, introduced after an out-of-memory incident on the first live run. XML is parsed with defusedxml. |
| File access | The bucket is private. Downloads are streamed through the API as attachments with `nosniff`. |
| AI safety | Documents are passed as data, the model has no tools, outputs must match a schema, and refusals and cut-offs are handled as explicit errors. |
| Cost and abuse limits | Per-task and global daily caps, a budget guard, monthly quotas with idempotency keys, and a fair-use limit on re-ratings. |
| External source etiquette | At most 2 portal runs per day, a request budget per run, and resumable partial runs. Manual runs share the same limit and have a cooldown. |
| Data lifecycle | Official notices are never modified. Original files of long-closed tenders are deleted, while extracted text is kept. Lightweight assessments are deleted 60 days after closing unless a user acted on the tender. |
| Accounts | Argon2 password hashing. A password reset invalidates existing sessions. |
| Operability | Health endpoint, every ingest run recorded, AI calls logged, database backups with a tested restore. |

## Screenshots and demonstration

All screens come from the running application (local development stack, captured at 1440 px width). The companies "Gradnje Primer d.o.o. (FIKTIVNO)" and "IT Primer d.o.o. (FIKTIVNO)" and all users are fictional. Tenders, buyers and documents are public procurement notices. The UI is in Slovenian; captions translate the key terms.

### 1. Company profiling

![Company profile with CPV codes, value range, regions and exclusion keywords](assets/03-company-profile.png)

*Company profile ("Podjetje → Profil"). Basic data, contract types, CPV codes chosen with a searchable picker, regions, value range and excluded keywords. The header shows the profile version and who saved it last.*

![Staff and certificates with issuer, expiry date and verification level](assets/04-staff-certifications.png)

*Key staff and their certificates ("Kadri in njihovi certifikati"). Expiry dates feed the eligibility rules: a certificate that expires before the tender deadline blocks a GO. Each fact carries a verification level, here "samoprijava" (self-declared).*

![Organisation members with roles and notification preferences](assets/05-members-notifications.png)

*Members of the organisation ("Člani"), with owner and member roles and per-member email preferences: daily overview and high-relevance alert.*

### 2. Tender discovery and matching

![All open tenders ranked by relevance for the selected company](assets/01-tender-list.png)

*All open tenders ("Vsi odprti razpisi") for the selected company, sorted by relevance. Colour shows the relevance band (green ≥ 70, amber 40–69, red < 40). "ocena" marks a preliminary rule-based score and "AI" an AI-screened one, and the eligibility state is shown next to the score ("preverite" = REVIEW). The page notes that relevance is not eligibility.*

![Opportunity cards with reasons and matched profile items](assets/02-opportunities.png)

*Opportunities ("Priložnosti"): top tenders plus pinned ones, with the reasons behind each score. AI-screened cards list AI reasons. Preliminary cards show the matched service, the CPV relationship and the region.*

### 3. Tender detail and document analysis

![Tender overview with official notice fields and source links](assets/06-tender-overview.png)

*Tender detail. Notice fields marked "uradno" come from the official notice. Links point to the submission system, the portal notice and the original documentation archive.*

![Relevance and AI screening with reasons, unknowns and requirement checks](assets/07-relevance-ai-screening.png)

*Relevance and AI screening ("AI ocena za vaše podjetje"). The screen shows the reasons, the profile items that match, what cannot be judged from the profile ("Ni mogoče presoditi iz profila") and a quick check of key requirements. The screening is labelled as a preliminary review, not an eligibility decision.*

![AI digest of the tender documentation with cited requirements, forms and key dates](assets/09-tender-digest.png)

*Shared AI digest of the documentation ("AI povzetek razpisa"). It lists scope, lots, participation requirements (exclusion, technical, other) with the evidence expected and a document + section reference, required forms with their submission-system section, guarantees, key dates and award criteria. It also flags inconsistencies, with a suggested clarification question. Documents left out of the model input are listed explicitly.*

![Document inventory extracted from the tender archive](assets/10-document-inventory.png)

*Document inventory ("Dokumentacija"). The archive is unpacked into its members, each with its extraction status ("prebrano" = text extracted) and a text view. The completeness badge ("popolna" = complete) is one of the GO preconditions. Admins can upload missing documentation.*

### 4. Decision support

![Detailed eligibility analysis with verdict, per-requirement evidence, risks and dated steps](assets/08-eligibility-analysis.png)

*Detailed analysis ("Podrobna analiza"), run on explicit request. The verdict is REVIEW ("PREVERITE"), and "Zakaj ni GO" explains why it is not GO: one reference is only self-declared, without a supporting document. Each requirement shows its status, source and the profile evidence used, with a provenance label. Below are risks, and submission steps with due dates computed from the tender deadline. The footer shows the model, the timestamp and the monthly quota (1 / 20).*

### 5. Notifications

![Daily overview email listing the best opportunities for a company](assets/13-daily-overview-email.png)

*Daily overview email ("Dnevni pregled") for the fictional IT company, rendered from the development mail catcher. It lists top opportunities with buyer, deadline, relevance and, where assessed, eligibility, and repeats that relevance is not eligibility. Members can switch it off in the company settings.*

### 6. Operations

![Admin view of tender volumes and documentation completeness](assets/11-admin-data-documents.png)

*Admin: tenders in the database, portal ingest status and the remaining daily runs, plus documentation completeness across open tenders.*

![Admin view of AI usage against daily caps and AI cost by company and task](assets/12-admin-ai-usage-costs.png)

*Admin: AI usage against daily caps, digest status of open tenders, the per-company AI switch for the test phase, and AI cost by company, task and day at paid-tier prices.*

## Current development status

| Milestone | Scope | Phase | Status |
|---|---|---|---|
| M0 Foundation | Backend package, schema, auth, tenancy, Docker, CI | Hackathon | Done |
| M1 Ingest | Scheduled ingest, versioning, corrections, tender list and detail, admin tools | Hackathon | Done |
| M2 Documents | Download, safe unzip, extraction, completeness, retention, backups | Hackathon | Done |
| M3 Profiles and matching | Profile editor, embeddings and prefilter, AI digest and screening, pins, opportunities, STALE handling | Post-hackathon | Done |
| M4 Analysis and notifications | On-request eligibility analysis, quotas, cost report and budget guard, Q&A polling, emails | Post-hackathon | Done |
| M5 Hardening | Password reset, budget email, company onboarding, manual ingest button, public test access | Post-hackathon | In progress |

**Current limits:**

- AI runs on the provider's free tier. AI screening is switched on for up to three test companies.
- Background screening is limited to tenders inside the profile's CPV codes, and daily caps apply.
- Scanned PDFs without a text layer are flagged but not OCR'd.
- Restricted documentation and documentation on external platforms needs a manual upload.
- The full backfill of all open tenders was deferred. The ingest window covers recent notices.

## Planned improvements

Work towards a marketable product:

- Claude adapter behind the existing provider interface, and batch processing for digests and screening.
- Separate interactive and bulk job queues.
- Evaluation set (about 20 hand-labelled tenders × 2 profiles) to measure requirement recall and screening precision before choosing production models.
- PostgreSQL row-level security as a second isolation layer, off-site backups with a restore drill, and monitoring.
- OCR, or native PDF input to the model, for scanned documents.
- Admin backfill of all open tenders (budgeted and resumable), custom domain, and English UI. UI strings are already centralised in one message catalogue.

[← Back to portfolio](../../README.md)
