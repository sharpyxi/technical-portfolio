# OpenGrants: digitalising grant acquisition

> **Status:** product concept and engineering plan. **Not a funded or completed product.**
> A 2025 concept phase (positioning, landing page, UI concept mockup) led to a P2 funding application that was submitted but **not approved**. In November 2026 the product was re-planned on patterns proven in TenderPilot. Milestone M0 is proposed and awaiting approval, and no application code has been written yet.
> **This case study demonstrates:** product design, business analysis and business planning.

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

OpenGrants is a SaaS concept for the whole grant acquisition process: finding suitable funding calls, understanding their requirements, checking an organisation's eligibility, and preparing an application with a team. It grew out of grant-consulting experience.

The concept has gone through three stages:

```mermaid
flowchart LR
    A["2025 concept<br/>AI + RAG to draft grant proposals<br/>from project documents"] --> B["Landing page and<br/>editor concept mockup"]
    B --> C["P2 funding application<br/>submitted, not approved"]
    C --> D["2026: TenderPilot built<br/>(procurement, same<br/>discover-match-prepare pattern)"]
    D --> E["OpenGrants v3 plan<br/>Slovenian funders first,<br/>company + project idea matching,<br/>composable application blueprints"]
    D --> F["Separate n8n experiment<br/>for P2 application preparation"]
```

The main lesson between versions: the 2025 concept centred on *generating proposal text*. The 2026 plan treats drafting as one step in a larger workflow. That workflow covers a source-cited call corpus, separate relevance and eligibility, evidence with provenance, task ownership and human review. TenderPilot validated this shape for public procurement.

## Business problem and target users

**Problem hypotheses** (recorded as hypotheses that need customer validation, not as facts):

- Grant calls are fragmented across funders and change over time through amendments and multiple cut-off dates.
- Binding rules are buried in attachments.
- Whether an organisation *and a specific project idea* are eligible is hard to judge.
- Evidence is scattered across team members.
- Writing and checking application content is labour-intensive.

**Target users**

| Segment | Need |
|---|---|
| SMEs applying directly | Find relevant calls, understand requirements, prepare a complete application without missing evidence |
| Grant consultants and agencies | Run many applications for many client companies, with clear boundaries between clients |
| Contributors and reviewers | Supply facts and evidence, review sections, approve |
| Later: NGOs, municipalities, research organisations | Same workflow with different funders and components |

**Positioning.** The differentiator is a source-cited grant corpus, combined with workflow ownership, versioned applicant evidence and configurable application blueprints. The plan deliberately avoids selling a general AI chat window.

## Product design and functional scope

### Core journey (planned)

```mermaid
flowchart LR
    D["Discover<br/>official calls, status,<br/>cut-offs, freshness"] --> M["Match<br/>company + project idea:<br/>relevance, eligibility,<br/>decision kept separate"]
    M --> C["Create application<br/>pin call version, cut-off,<br/>blueprint revision"]
    C --> B["Short brief<br/>2–4 sentences + guided<br/>questions; AI facts stay<br/>candidates until confirmed"]
    B --> P["Prepare<br/>requirement-linked tasks,<br/>owners, evidence slots,<br/>computed due dates"]
    P --> W["Draft and edit<br/>versioned sections; AI drafts<br/>never overwrite human edits"]
    W --> V["Validate<br/>completeness, evidence,<br/>limits; task done ≠<br/>requirement met"]
    V --> E["Export<br/>generic editable package +<br/>checklist; human submits"]
```

### Feature catalogue (excerpt)

| Feature | Scope |
|---|---|
| Slovenian funder adapters with versioned calls (SPIRIT, ARIS, SPS, SRRS) | MVP (start with 1–2) |
| Manual ingest and file upload as fallback | MVP |
| Safe document parsing and one cited digest per call version | MVP |
| Company profile with verification status; project ideas with versions | MVP |
| Relevance, eligibility and user decision as separate states | MVP |
| Versioned application blueprints and component registry | MVP |
| Application workspace with tasks, assignments, evidence slots | MVP |
| Section editor with revisions and AI assistance | MVP |
| Generic editable DOCX export with manifest | MVP |
| Consultant and client data boundaries | MVP |
| Email alerts and deadline notifications | Pilot |
| Budget and financial eligibility engine | Pilot / Later |
| Official form exporters for specific calls | Later |
| EU Funding & Tenders portal and multilingual calls | Later |

**Explicitly out of the MVP:**

- automatic submission;
- official form auto-fill for arbitrary calls;
- fully autonomous agents;
- real-time co-editing;
- post-award reporting;
- billing;
- guaranteed scoring.

### Extensibility through composition

Grant programmes differ widely: one needs a budget table, another staff CVs, a third a declaration. Instead of one application subclass per funder, an application pins an immutable **blueprint revision** made of reusable, typed components. A new call is then usually a data change, not a code or schema change.

```mermaid
classDiagram
    direction LR
    class ApplicationBlueprint
    class BlueprintRevision {
        immutable
        schema_version
        status
    }
    class ComponentDefinition {
        type_key
        order
        required
        condition
        requirement_refs
    }
    class Application {
        call_version
        cutoff
        project_idea_version
    }
    class ApplicationComponent {
        state
        assignee
    }
    class ContentRevision {
        author
        created_at
    }
    ApplicationBlueprint "1" --> "*" BlueprintRevision : publishes
    BlueprintRevision "1" --> "*" ComponentDefinition : orders
    Application "*" --> "1" BlueprintRevision : pins
    Application "1" --> "*" ApplicationComponent : instantiates
    ApplicationComponent "1" --> "*" ContentRevision : versions
```

*Diagram status: proposed domain model (subject to milestone approval).*

Design rules:

- Component types come from a closed registry: narrative section, structured fields, evidence upload, declaration, table, budget summary, review checkpoint.
- Conditions are safe, limited expressions with three-valued logic. An unknown fact triggers a question instead of silently excluding a component.
- Changes to a blueprint or call create new immutable versions. Existing applications stay pinned until the user previews and accepts an upgrade.

## My contribution

**Roles:** product owner, business analyst and product designer of the concept, which was the subject of the P2 funding application.

**Delivery approach.** The 2026 planning package was produced with AI assistance. It works from my owner decisions and from the evidence, measurements and lessons of TenderPilot. AI-generated planning output is treated as a proposal until I approve it.

**Verified from the workspace:**

- The 2025 landing-page repository (static site, contact-form mailer, container deployment) is under my account (45 commits, March–April 2025).
- The 2026 planning package defines:
  - vision, owner decisions and the feature catalogue;
  - roadmap and UX journeys;
  - risks and funding sources;
  - the extensibility model and design patterns;
  - a stack decision record and the M0 plan.
- The decisions log records me as owner.
- The planning package builds on a product-owner brief derived from the TenderPilot repository: its capabilities, measurements and lessons learned.

## Implemented functionality

| Artefact | State |
|---|---|
| 2025 landing page with contact form | Built and containerised (static HTML/CSS, small Node.js mailer, reverse-proxy config, deploy workflow) |
| Editor concept mockup | Design artefact. Not a working application. |
| 2026 planning package (16 documents, about 1,200 lines) | Written |
| Executable contract proposal: blueprint schema, source-adapter interface, fixtures | Written; the plan records 43 of 43 contract checks passing (not re-run for this portfolio) |
| Fictional call fixtures (3 call versions, including an amendment) and blueprint fixtures (3 revisions, 2 different grant shapes) | Written |
| Application code | **Not started** (M0 awaiting approval) |

## Technology stack

**Proposed, not yet approved.** The decision record compares three options:

| Option | Assessment in the decision record |
|---|---|
| **Angular + Django/DRF (Python) + PostgreSQL** | Recommended. Angular suits complex editor state. Django provides ORM, migrations, admin, auth and transactions in one framework, and Python fits the AI work. |
| Angular + FastAPI | First-class Pydantic and OpenAPI, but more separate choices for ORM, migrations, auth and admin. |
| Angular + NestJS | One language and strong DI, but less aligned with the Python preference for AI. |

Other planned choices: a PostgreSQL-backed job queue (no Redis), S3-compatible object storage, an OpenAPI-generated TypeScript client, and i18n from day one (Slovenian first). An orchestration framework such as LangChain or LangGraph will only be added if a concrete workflow needs it.

## High-level architecture

```mermaid
flowchart LR
    subgraph web["Angular web app (planned)"]
        w1["Discovery and search"]
        w2["Company and idea matching"]
        w3["Application workspace<br/>and section editor"]
        w4["Tasks, files, review, export"]
    end

    subgraph be["Backend (planned)"]
        b1["Identity and tenancy<br/>org, client access, roles"]
        b2["Sources<br/>adapters, calls, versions, cut-offs"]
        b3["Documents and analysis<br/>safe parsing, cited digest"]
        b4["Matching<br/>prefilter, AI screening,<br/>eligibility in code"]
        b5["Blueprints and applications<br/>components, revisions, approvals"]
        b6["AI layer<br/>provider interface, quotas,<br/>cost ledger"]
        b7["Jobs, notifications, audit"]
    end

    funders[("Funder websites<br/>SPIRIT, ARIS, SPS, SRRS;<br/>later EU portal")]
    llm[("LLM API")]
    pg[("PostgreSQL")]
    s3[("Object storage")]

    web --> be
    b2 --> funders
    b6 --> llm
    be --> pg
    be --> s3
```

*Diagram status: proposed architecture.*

## Data flows and integrations

**Planned ingestion.**

1. A polite, source-specific adapter reads each funder site.
2. Each publication is stored as an immutable raw record and turned into the call's canonical effective state, with cut-offs and change events.
3. Documents are downloaded and parsed in an isolated process into text with locators.
4. An AI digest is created once per call version and cross-checked in code.
5. The call becomes searchable.

**Planned sources:**

- SPIRIT Slovenija;
- ARIS (research agency);
- Slovenian Enterprise Fund (SPS);
- Slovenian Regional Development Fund (SRRS);
- later the EU Funding & Tenders portal.

Each source requires a documented review of its terms and an owner-approved smoke run before unattended operation. Website existence does not authorise crawling.

## AI implementation and orchestration

Planned, following the TenderPilot patterns:

- A provider-agnostic interface with a fake provider for tests. Gemini comes first, on a project and key separate from TenderPilot.
- Defined AI tasks:
  - grant digest;
  - match screening;
  - eligibility interpretation;
  - brief extraction;
  - task planning;
  - component drafting;
  - component review.
- Structured, schema-validated outputs with source references. Retry once on invalid output, then fail visibly.
- AI-extracted facts remain *candidates* until a person confirms them. Final eligibility status is computed in code from requirement results.
- Shared digests are cached per call version and never contain tenant-private data.
- Quotas per organisation, a cost ledger with reservation and refund, and a daily budget pause.

## Infrastructure and deployment

Planned: the same kind of delivery pipeline as TenderPilot (branch per milestone, CI, container images, SSH deploy), reproduced rather than copied. It runs on a shared server with an isolated database user, bucket and credentials per application, at most 10 database connections and migrations without superuser rights. The plan requires the server to be resized before any deployment and a tested restore of database and object storage before a pilot.

## Security and reliability

The risk register lists 17 risks with likelihood, impact and mitigation. Highlights:

| Risk | Planned mitigation |
|---|---|
| AI invents eligibility criteria or applicant facts | Cited source schema, provenance, validation, human review, "unknown" when unsupported |
| Data leaks between SMEs and consultants | Organisation-scoped queries, jobs and files; explicit client access; permission tests; no public file links |
| Call amendments invalidate prior eligibility or drafts | Version pinning, STALE marking, diff and user-controlled rebase |
| Blueprint model grows into an unbounded plugin language | Whitelisted types and predicates, schema versions, no arbitrary code |
| Generic export mistaken for an official form | Clear labelling, official link, manual submission checklist |
| Scope delays a working end-to-end result | One generic vertical first, two fixtures, specialist components deferred |

Release blockers are defined up front: unauthorised source access, missing tenant-boundary tests, failing blueprint variants, unsafe parsing, AI facts treated as verified, and no restore plan.

## Screenshots and demonstration

There is no running OpenGrants application. The images below are **concept-stage artefacts from 2025**. They are not screenshots of a working product.

![OpenGrants 2025 landing page with product positioning](assets/01-landing-page-2025.png)

*2025 landing page, rendered locally from its source files. Positioning at the time: AI and retrieval-augmented generation to automate grant application preparation for innovative SMEs, targeting programmes such as Horizon Europe, Eureka and SBIR/STTR.*

![Concept mockup of an application editor with section navigation](assets/02-editor-concept-mockup-2025.png)

*UI concept mockup (2025, design artefact, not a functional interface): an application editor with a section outline (executive summary, business case, commercialisation, technical approach, risks, work packages), an AI paragraph action and a project-document panel. The example project is fictional.*

## Current development status

| Phase | Status |
|---|---|
| 2025 concept, landing page, mockup | Completed |
| P2 funding application | Submitted; not approved |
| 2026 product and engineering plan (v3) | Written; owner decisions confirmed |
| M0 foundation and stack decision | Plan proposed; awaiting approval and infrastructure handover |
| M1–M8 | Not started |

## Planned improvements

Roadmap, with each milestone delivered as one reviewed pull request with tests and measurements:

| Milestone | Scope |
|---|---|
| M0 | Foundation: stack decision, fake providers, health, CI, migration strategy |
| M1 | Source framework and first Slovenian funder adapter |
| M2 | Second adapter and document pipeline |
| M3 | Shared cited digest and requirement extraction |
| M4 | Company profiles, project ideas, matching (relevance, eligibility, decision) |
| M5 | Composable blueprints and task workspace |
| M6 | Section editor, AI drafting, validation and generic export: the first full vertical slice |
| M7 | All four Slovenian funders, notifications, pilot hardening |
| M8 | EU portal, multilingual calls, call-specific exporters, driven by pilot demand |

Pilot metrics to validate (hypotheses, not claims):

- time from call selection to a comprehensible checklist;
- information requests per application;
- reviewer edits per page;
- missing-evidence rate;
- cost per digest and per drafted section.

[← Back to portfolio](../../README.md)
