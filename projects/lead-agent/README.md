# Lead Agent: opportunity discovery for business development and marketing

> **Status:** V1 (opportunity discovery) is complete across work packages WP0–WP12 and deployed. It has been validated on synthetic sources and with small real provider runs. Outreach and other marketing agents are **planned**, not implemented.
> **Form:** API-first backend service with no graphical UI. Results reach the operator through a spreadsheet export.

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

Lead Agent is a modular platform for business development and marketing work. It is company-agnostic: one installation serves several businesses, each with its own ideal customer profile (ICP). The first capability, **Opportunity Discovery**, does five things:

- finds organisations, people, job ads and hiring signals through external data providers;
- resolves them into canonical, deduplicated entities with full provenance;
- assesses each organisation against a business's ICP, keeping evidence for every decision;
- applies cost budgets and stop conditions to every paid call;
- exports qualified leads to a spreadsheet for the sales team.

Further agents (for example outreach preparation) are designed to reuse the collected intelligence through a stable read model rather than through the discovery code.

## Business problem and target users

**Problem.** Small B2B teams spend a lot of manual effort on lead research: searching directories and LinkedIn, copying data into spreadsheets, re-checking companies they have already rejected, and paying again for data they already bought. Generic lead tools sell bulk lists. They ignore buying signals such as hiring and do not remember earlier decisions ("not interested", "do not contact").

**Target users**

- Owners and business developers in small B2B companies and agencies.
- Operators who run discovery for several businesses, for example a consultancy serving clients in different markets.

## Product design and functional scope

The design rests on five principles, taken from the architecture decision records:

- **Platform data, not workflow data.** Collected facts about organisations, contacts and jobs are shared canonical intelligence. Business-specific judgements live in a separate, isolated layer.
- **Two discovery strategies.**
  - *ICP company search* finds companies that match a profile.
  - *Job-signal discovery* finds companies through hiring activity that indicates a need.
- **Decisions are remembered.** Dispositions such as SUITABLE, NOT_SUITABLE, NOT_INTERESTED and DO_NOT_CONTACT persist across runs. They are skipped before any money is spent. An automated assessment never overrules a person's decision.
- **Spend is controlled before it happens.** Monthly budgets per provider, per-run budgets and result caps are checked before each paid call. A run can also stop once it reaches its target number of qualified leads.
- **AI is optional and narrow.** It never decides permissions, deduplication, exclusions or limits.

## My contribution

**Roles:** product owner, operator, architect and reviewer.

**Delivery approach.** AI-augmented engineering:

- I provided a handoff specification with sequential work packages (WP0–WP12), each ending in a fixed report.
- An AI coding agent (Claude Code) implemented them.
- I reviewed and merged each package, decided the open design questions recorded in the ADRs, and ran the real-provider verifications.

**Verified from the repository:**

- Every commit is under my account: 107 commits between 8 October and 18 November 2026.
- The decision records attribute product and operating decisions to the operator, which is me. Examples: in-app scheduling instead of external cron, budget levels, the choice of AI providers, and a free-tier default.
- Real-provider verification runs (data provider smoke tests and the spreadsheet export) were carried out and recorded with costs.

## Implemented functionality

| Work package | Delivered |
|---|---|
| WP0 | Repository, CI/CD, container image, health endpoint, deployment |
| WP1 | Core domain and database: businesses, versioned ICP configurations, discovery runs |
| WP2 | Entity resolution (MATCH / POSSIBLE_MATCH / NO_MATCH), dispositions with audit trail, data freshness rules |
| WP3 | Source framework: capability interfaces, provider registry, synthetic providers for tests |
| WP4 | ICP company-discovery workflow |
| WP5 | Real company-search adapter (data provider via Apify) |
| WP6 | Company enrichment, contacts and people search, with freshness reuse |
| WP7 | Job ads, hiring signals and job-led discovery |
| WP8 | Immutable final assessments with evidence references |
| WP9 | Budgets, run limits and stop reasons (target reached, budget exhausted, search limit) |
| WP10 | Spreadsheet export of leads per business (Google Sheets via service account) |
| WP11 | Selective AI with switchable providers (Gemini, OpenAI, Anthropic) |
| WP12 | V1 validation: two-business acceptance story, extension tests, architecture guards |

Validation evidence in the repository:

- An end-to-end acceptance story runs through the HTTP API with two very different fictional businesses: a DACH manufacturing-automation integrator and an Adriatic hospitality marketing agency. It covers company and job discovery, cross-source entity resolution, reuse across businesses, isolation, dispositions, freshness, cost limits, provider failures and export.
- All 20 production *definition of done* criteria are recorded as met, each with the test or run that proves it.
- 38 test files with about 250 test cases (unit, integration against PostgreSQL, end-to-end over HTTP).

## Technology stack

| Layer | Technologies |
|---|---|
| Runtime | Node.js 24 LTS, TypeScript 6.0 |
| Framework | NestJS 12 (modular monolith) |
| Database | PostgreSQL 17, Drizzle ORM, committed SQL migrations |
| Validation and config | Zod (environment schema validated at startup, request and AI-output validation) |
| Logging | pino with request IDs and redaction |
| Tests | Jest (unit, integration, end-to-end) |
| Data providers | Apify actors for LinkedIn company search, company details, people search and job search |
| AI | Gemini, OpenAI or Anthropic models through a single gateway (configurable per ICP) |
| Reporting | Google Sheets API (service account) |
| Delivery | Docker (multi-stage, non-root), Docker Compose, GitHub Actions CI/CD, container registry, SSH deploy |

## High-level architecture

```mermaid
flowchart TD
    config["Business configuration<br/>versioned ICP, budgets, run limits"] --> wf["Discovery workflow<br/>ICP_COMPANY_SEARCH or JOB_SIGNAL"]
    wf --> src["Source layer<br/>capability interfaces + provider registry"]
    src --> adapters["Provider adapters<br/>data provider, synthetic, future sources"]
    adapters --> norm["Normalisation"]
    norm --> res["Entity resolution"]

    subgraph shared["Canonical intelligence (shared)"]
        orgs["Organisations, contacts, jobs, signals,<br/>observations with provenance, raw source records"]
    end

    subgraph private["Business-private layer (isolated per business)"]
        bo["Business-organisation links,<br/>dispositions, assessments + evidence"]
    end

    res --> orgs
    orgs --> bo
    bo --> sheets["Spreadsheet export<br/>(reporting)"]
    bo --> ctx["Opportunity context read model<br/>for future workflows"]
    ctx -.-> future["Future agents<br/>e.g. outreach preparation (planned)"]
```

Architecture rules are enforced in code. An architecture test fails the build on any of the following:

- source-specific tables;
- business-specific evaluations on shared tables;
- domain code importing concrete providers;
- the future-workflow read model depending on discovery code;
- infrastructure the design excludes, such as message brokers, workflow engines, vector databases or Kubernetes.

## Data flows and integrations

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant API as Discovery API
    participant Run as Run executor
    participant Src as Source gateway
    participant P as Data provider
    participant DB as PostgreSQL
    participant AI as AI gateway
    participant GS as Spreadsheet

    Op->>API: Start run (strategy, business)
    API-->>Op: 202 Accepted
    Run->>Src: Search candidates (budget checked first)
    Src->>P: Paid search, capped by remaining budget
    P-->>Src: Raw results
    Src->>DB: Raw records + normalised observations
    Run->>DB: Resolve entities, apply dispositions and freshness
    Note over Run,DB: Protected and recently rejected companies are skipped before spending
    Run->>Src: Enrich eligible companies, search people in target roles
    Run->>Run: Hard filters + ICP scoring with evidence
    opt AI enabled for this ICP
        Run->>AI: Narrow semantic check, budget and call cap checked
        AI-->>Run: Validated structured answer
    end
    Run->>DB: Immutable final assessment + evidence
    Op->>API: Export
    API->>GS: Leads in per-business tabs (no people from DO_NOT_CONTACT companies)
```

| Integration | Purpose | Verification |
|---|---|---|
| Apify actors (LinkedIn company search, details, people, jobs) | Candidate companies, profiles, contacts in target roles, job ads | Small real smoke runs, about USD 0.075 in total |
| Google Sheets API | Operator report per business | Real export of a synthetic business verified |
| LLM providers | Narrow semantic tasks | In production use on the server; covered in CI by tests against fake provider APIs |

## AI implementation and orchestration

AI is deliberately a **bounded assistant inside a deterministic pipeline**, not an autonomous agent.

- **One gateway.** Every model call goes through a single AI service. It checks the budget, makes the call, retries on rate limits, validates the output against a strict schema and records usage. The AI tasks are:
  - classifying recent job ads against the ICP's buying signals;
  - interpreting a company description against the ICP;
  - writing a short sales brief from the assessment's own facts.
- **Selective use.** AI is off unless a business's ICP enables it. It runs only in the final assessment and only for companies that passed the hard filters, when the rule-based matcher is uncertain or AI could change the outcome band.
- **Asymmetric authority.** The model can only *raise* a keyword-fit or job-signal score. When that changes the outcome, the company goes to a person for review (UNREVIEWED) instead of being qualified automatically.
- **Provider choice is configuration.** Gemini, OpenAI or Anthropic can be set globally or per ICP. Per-model prices feed the usage ledger, and a free-tier mode paces requests and pauses AI for the rest of a run after persistent rate limits.
- **Failure isolation.** AI problems are recorded as warnings. A run whose only problems come from AI still completes.

## Infrastructure and deployment

- **Packaging:** a multi-stage Docker image with production dependencies only, a non-root user and a built-in health check.
- **CI:** lint, typecheck, unit, integration and end-to-end tests (against PostgreSQL), a build and a production image build check on every push.
- **CD:** on `main`, the image is built and pushed to a container registry, then deployed over SSH. Migrations run before the new version starts, and the deploy fails if the health check does not pass.
- **Hosting:** a shared Linux server. The application listens only on localhost behind the server's reverse proxy. Since November 2026 it uses the server's shared PostgreSQL instead of a bundled database.
- **Configuration:** validated at startup. Invalid configuration stops the process and names the variable, never its value.

## Security and reliability

| Concern | Measure |
|---|---|
| Business isolation | Every business-owned row carries the business id. Composite foreign keys tie assessments to the same business's ICP version and run. Isolation is covered by tests, and one business cannot read another's organisations (404). |
| Auditability | Assessments and evidence are immutable: a database trigger rejects updates and deletes, and re-evaluation inserts new rows. Disposition changes keep an audit trail with the actor. |
| Provenance | Every external fact keeps its source, source record and observation and retrieval times. Provider-specific payloads never leave their adapter. |
| Cost control | Spend is checked before each paid call: monthly per-provider budgets, per-run budgets, caps per run, and a provider-side charge ceiling per actor run. |
| Duplicate and race safety | Unique indexes and race tests. A provider returning duplicate results still yields one organisation each. |
| Failure handling | A failing provider leaves the run COMPLETED_WITH_ERRORS while the other providers are still used. A bad candidate fails only its own run item. |
| Personal data | Contacts are limited to public professional fields: no email, phone or private details. People of DO_NOT_CONTACT organisations are excluded from exports. Logs use redaction. |
| Test data safety | Synthetic providers are refused in production, and tests never use real credentials. |

## Screenshots and demonstration

This project has **no graphical user interface**: it is operated through an HTTP API and reports to a spreadsheet. The real spreadsheet output contains company and contact data collected from external sources, so it is **not reproduced here**.

Example of the discovery API surface (from the repository documentation):

```text
POST /businesses/:id/discovery-runs                 { "strategy": "ICP_COMPANY_SEARCH" | "JOB_SIGNAL" } -> 202
GET  /businesses/:id/discovery-runs/:runId          status, counters, usage and error summary
GET  /businesses/:id/discovery-runs/:runId/items    one item per candidate: outcome, scores, evidence
GET  /businesses/:id/organisations/:orgId/context   read model for future workflows
POST /businesses/:id/exports/sheets                 export to the business's spreadsheet
GET  /usage/budgets                                 spend against monthly budgets
```

## Current development status

| Area | Status |
|---|---|
| Opportunity Discovery V1 (WP0–WP12) | Complete; deployed; validated on synthetic sources; real data-provider and spreadsheet runs verified |
| AI assistance | Implemented and in production use; tested in CI against fake provider APIs |
| Shared database migration | Complete (November 2026) |
| WP13 Search continuation (fetch *new* companies on repeated searches instead of re-paying for known ones) | Proposed; needs requirement grooming |
| Recurring scheduled runs | Designed (in-app scheduler decision record); runs are started through the API today |
| Outreach and other marketing agents | Planned |

## Planned improvements

- **WP13 search continuation:** paging through provider results so repeated runs find new companies instead of paying again for known ones.
- **In-app scheduler:** per-business cron schedules stored as data, with overlap protection.
- **Outreach preparation agent:** built on the opportunity context read model and respecting the `contactable` flag. Before any outreach, contact-level opt-out, a retention purge and a documented lawful basis are required.
- Additional data sources. A test already shows that a new provider plugs in without schema or workflow changes.

[← Back to portfolio](../../README.md)
