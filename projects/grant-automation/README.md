# P2 Grant Application Automation (n8n)

> **Status:** in progress. Milestone M0 (platform foundation and repository guardrails) is implemented. The P2 business workflows are **specified but not implemented**; one synthetic starter workflow runs on the platform.
> **Domain:** AI-assisted preparation of applications to the Slovenian Enterprise Fund's P2 start-up incentive (the 2026 call is used as a closed, historical reference).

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

This project turns grant-consulting practice into an orchestrated, task-driven workflow. It starts from a short project brief and confirmed facts. From there it generates information and evidence requests, drafts application sections in editable documents, reviews them against the official scoring rubric and prepares a package that a human checks and submits. The system never submits an application itself.

It runs on a self-hosted n8n runtime that is shared by several independent automation projects. P2 application preparation is the first business project on that platform.

| Layer | State |
|---|---|
| Shared n8n platform (runtime, CI, guardrails, tooling) | **Implemented** (M0) |
| P2 requirements package (process, controls, rubric, data model, prompt library, build specs) | **Specified** |
| P2 synthetic starter workflow (no external connectors) | **Implemented, synthetic** |
| P2 integrated workflows (task control, Google Docs/Drive, PostgreSQL, AI calls) | **Planned** (M1–M3) |

## Business problem and target users

**Problem.** Grant applications such as P2 combine hard eligibility conditions, a weighted scoring rubric (seven criteria, 100 points, at least 60 needed to be considered) and several separate outputs: an online form, a narrative project presentation and a financial annex. The work is spread across founders, finance and technical contributors. The usual failure modes:

- missing or unverifiable evidence;
- narrative claims that are not backed by facts ("global market", unquantified environmental impact);
- inconsistencies between the narrative, the budget and the timeline;
- last-minute rework.

General-purpose AI chat does not help with these. It invents plausible facts and has no notion of approvals, dependencies or evidence.

**Target users**

- Grant consultants and application leads coordinating one or more applications.
- Founders and applicant teams who must confirm facts and supply evidence.
- Reviewers who check sections against the rubric before release.

## Product design and functional scope

Design principles from the specification:

- **Evidence first.** The system does not invent evidence, financial figures, qualifications, partnerships or market validation. Missing facts become explicit requests to a named person, and drafts mark gaps instead of filling them.
- **Tasks drive automation.** Each task is both a human to-do and a request for a defined automation step. A status change alone never triggers work: an explicit action field states the intent, and the system validates dependencies and idempotency before acting.
- **Humans approve.** AI writes *proposals* into separate documents and never marks anything approved. Approval records the reviewer, the time and a revision hash.
- **Changes invalidate approvals.** A changed fact, requirement or call document marks the dependent drafts and reviews as STALE.
- **Numbers come from code.** Budgets and totals are calculated deterministically, never by an LLM.
- **Reusable beyond P2.** Calls are described by a versioned *call blueprint*, so another programme can replace P2 without rebuilding workflow logic.

Planned application lifecycle (from the specification):

```mermaid
stateDiagram-v2
    direction TB
    [*] --> NEW
    NEW --> CALL_CONFIGURED
    CALL_CONFIGURED --> ELIGIBILITY_REVIEW
    ELIGIBILITY_REVIEW --> BRIEF_PENDING
    BRIEF_PENDING --> BRIEF_RECEIVED
    BRIEF_RECEIVED --> REQUIREMENTS_MAPPED
    REQUIREMENTS_MAPPED --> INFORMATION_GATHERING
    INFORMATION_GATHERING --> DRAFTING
    DRAFTING --> INTERNAL_REVIEW
    INTERNAL_REVIEW --> REWORK
    REWORK --> INTERNAL_REVIEW
    INTERNAL_REVIEW --> FINAL_APPROVAL
    FINAL_APPROVAL --> EXPORT_READY
    EXPORT_READY --> MANUAL_SUBMISSION_PENDING
    MANUAL_SUBMISSION_PENDING --> SUBMITTED
    MANUAL_SUBMISSION_PENDING --> NOT_SUBMITTED
    note right of MANUAL_SUBMISSION_PENDING
        Submission is always manual.
        No transition from DRAFTING
        directly to SUBMITTED.
    end note
```

*Diagram status: planned (specification). Any unresolved hard blocker routes to BLOCKED, and changed facts or call documents mark affected sections STALE (not drawn).*

## My contribution

**Roles:** domain expert (grant consulting), product owner, architect and reviewer.

**Delivery approach.** AI-augmented engineering:

- I set the scope, the process design and the guardrails.
- An AI coding agent (Claude Code) works one milestone per branch and pull request.
- The repository rules forbid the agent to merge, deploy, call paid APIs or activate workflows without my explicit approval.

**Verified from the repository:**

- Every commit in the n8n repository is under my account (2 commits on 27 November 2026: a sanitised baseline import and milestone M0).
- The project manifest names me as owner. The decisions log records my decisions on scope, collaboration tools, infrastructure, AI spend limits and manual submission.

**Domain input.** The P2 domain material comes from my own grant-consulting work and earlier P2 applications:

- the interpretation of the scoring rubric;
- the evidence rules for each criterion;
- the section taxonomy;
- the content of the prompt library.

## Implemented functionality

### Shared n8n platform (M0)

| Component | What it does |
|---|---|
| Pinned runtime | n8n 2.49.7 in Docker Compose, with its own PostgreSQL database and role, a memory limit, a health check and log rotation. |
| Local and CI overlay | The same compose file plus a throwaway PostgreSQL 17, so a workstation and CI run exactly the server configuration. |
| Hardening | Environment access blocked in Code nodes, shell, SSH and file-watch nodes disabled, file access restricted, OAuth callbacks require login, telemetry and template fetching off. |
| Workflow tooling (`n8nctl`) | Import, export, publish and smoke-test workflows through the n8n CLI. No API keys are needed. |
| Sanitised export | Exported workflow JSON is normalised and stripped of instance-specific data before it is committed. |
| Publication validator | Repository structure checks, a check of every project manifest against its schema, and a scan of every publishable file against a local denylist of private terms. The validator has its own self-tests. |
| Smoke workflows | Connector-free workflows: a parent calls a child (allowed by a caller allow-list) and a schedule heartbeat. Used in CI and after deploys. |
| Project template | Standard layout for the next automation project: manifest, README, agent brief and workflows folder. |

### P2 project

| Artefact | State |
|---|---|
| `wf00` synthetic starter | Implemented. It creates a fictional training application and seven fictional preparation tasks. No credentials, no external calls. Imported and run in CI on the pinned n8n version. |
| Business process and task model | Specified: 17 process steps, a task status vocabulary, event types and a dependency graph. |
| Control matrix, rubric, section blueprint | Specified as machine-readable templates (CSV / JSON). |
| Application state model | Specified as an initial SQL schema for a project-owned database. |
| Prompt library | 17 versioned Slovenian prompt templates (a base prompt plus 16 operations). Not published here. |
| Workflow modules `wf01`–`wf10`, `wf99` | Planned, with node-level build specifications. |

## Technology stack

| Layer | Technologies |
|---|---|
| Orchestration | n8n 2.49.7 (self-hosted, pinned) |
| Runtime data | PostgreSQL 17 (n8n's internal database; a separate project database is planned for application state) |
| Containers | Docker Compose with a local and CI overlay |
| Tooling | Python scripts for import/export/publish/smoke, sanitisation and publication validation |
| CI | GitHub Actions (offline checks, throwaway n8n import and run, export-equality check) |
| Planned integrations | Task control surface (Notion or Google Sheets, decision pending), Google Docs, Google Drive, LLM API |

## High-level architecture

```mermaid
flowchart LR
    subgraph repo["Workflow repository"]
        direction TB
        projects["projects/<br/>grants-p2, _template<br/>(isolated per project)"]
        infra["infrastructure/n8n<br/>pinned runtime + smoke workflows"]
        scripts["scripts/<br/>validator, sanitiser, n8nctl"]
    end

    subgraph ci["CI (no secrets, no server access)"]
        v["Publication and<br/>structure checks"]
        s["Throwaway n8n:<br/>import + run smoke"]
        e["Committed JSON ==<br/>fresh sanitised export"]
    end

    subgraph server["Private server"]
        n8n["n8n runtime<br/>bound to 127.0.0.1"]
        pg[("PostgreSQL<br/>n8n database + role")]
    end

    owner(["Owner"]) -- "SSH tunnel" --> n8n
    repo --> ci
    ci --> review["Owner review<br/>and merge"]
    review -. "owner-approved deploy<br/>(planned automation)" .-> n8n
    n8n --> pg
```

Boundaries that keep the platform multi-project:

- **Runtime:** one private n8n instance (scheduler, editor and execution engine) shared by all projects.
- **Project:** each project owns its workflows, prompts, schemas, credentials and database. Projects do not share tables or call each other's workflows without a published, versioned interface.
- **Repository:** holds approved workflow definitions only. Execution history, credentials and applicant files stay outside it.

## Data flows and integrations

Planned task-driven dispatch, the core of the P2 design:

```mermaid
sequenceDiagram
    autonumber
    actor Lead as Application lead
    participant Tasks as Task control surface
    participant N as n8n dispatcher
    participant DB as Project database
    participant AI as LLM API
    participant Docs as Google Docs
    actor Rev as Reviewer

    Lead->>Tasks: Set action (e.g. GENERATE_SECTION), status READY_FOR_AI
    Tasks-->>N: Change trigger or scheduled poll
    N->>DB: Validate dependencies, check idempotency key, claim task
    alt Required facts missing
        N->>DB: Record missing items
        N->>Tasks: Status NEEDS_INFO + child tasks for owners
    else Facts confirmed
        N->>AI: Section prompt with approved facts + rubric criteria
        AI-->>N: Structured draft
        N->>Docs: Write proposal to a new document or revision
        N->>Tasks: Status AI_DRAFTED (never APPROVED)
    end
    Rev->>Tasks: Review, edit, approve
    Tasks-->>N: Approval event
    N->>DB: Snapshot approved revision and facts used
```

*Diagram status: planned (specification). Not implemented.*

Planned workflow modules and their current state:

| Module | Purpose | Trigger | Human gate | State |
|---|---|---|---|---|
| wf00 | Synthetic starter | manual | — | **Implemented (synthetic)** |
| wf01 | Open application workspace | poll | Owner confirms workspace | Planned |
| wf02 | Intake: brief → candidate facts | task action | Applicant confirms facts | Planned |
| wf03 | Task dispatch | poll | — | Planned |
| wf04 | Evidence register | schedule | Reviewer verifies evidence | Planned |
| wf05 | Task action router | sub-workflow | — | Planned |
| wf06 | Draft section | sub-workflow | Reviewer accepts draft | Planned |
| wf07 | Review section | sub-workflow | Reviewer approves revision | Planned |
| wf08 | Cross-document check | sub-workflow | — | Planned |
| wf09 | Approval and export | task action | Authorised approver signs off | Planned |
| wf10 | Daily coordination | schedule | — | Planned |
| wf99 | Error handling | error trigger | — | Planned |

## AI implementation and orchestration

**Implemented:** none. No model calls are made in the current build, by design: paid AI calls need the owner's approval.

**Specified approach:**

- **Bounded operations.** Each AI call belongs to one workflow operation: brief extraction, requirements extraction, eligibility review, gap analysis, task planning, section drafting, market validation, innovation and sustainability, section review, cross-check, final release, business model canvas, work plan and KPIs, finance narrative, risk and team, and turning reviewer feedback into actions.
- **Grounded inputs.** Prompts receive only *approved* facts, the relevant rubric criteria and cited call instructions. Unknowns become questions, never assumptions.
- **Structured outputs** in JSON, labelled *suggested* or *confirmed*, with source references.
- **Domain controls in the prompts:** for example, no inflated innovation claims, which the rubric caps for simple portals and consulting services; quantified environmental effects instead of generic claims; specific target markets instead of "global".
- **Human review gates** after every drafting and review step. Deterministic checks (dates, totals, character limits) run in code.

The prompt library and node configurations are proprietary and not published in this portfolio.

## Infrastructure and deployment

- **Runtime placement:** one self-hosted n8n instance on a private Linux server. It listens only on the loopback interface and is reached through an SSH tunnel, with no public editor and no generic public webhooks.
- **Databases:** n8n's internal database is a dedicated database and role on the server's PostgreSQL. Each business project that needs durable state gets its own database and limited role, never tables inside n8n's database.
- **Delivery flow:** branch → PR → CI (static checks, then import and run on a throwaway pinned n8n) → owner review → merge → owner-approved deploy → import → publish → smoke test. Pull-request jobs never deploy, never reach the server and never receive secrets. Deploy automation from `main` through a protected environment is planned once the server is resized.
- **Versioning:** plain JSON exports are the source of truth. n8n's paid source-control features are not assumed.

## Security and reliability

| Concern | Measure |
|---|---|
| Repository hygiene | A validator blocks private terms, credentials and instance identifiers in every publishable file. Exports are sanitised and CI fails if committed JSON differs from a fresh sanitised export. |
| Runtime exposure | Loopback-only port and SSH-tunnel access. Telemetry and template fetching off. |
| Code-node hardening | Environment-variable access blocked (verified, see screenshot). Shell, SSH and file-watch nodes excluded. File access restricted to one directory. |
| Sub-workflow access | Child workflows accept calls only from an explicit allow-list. A call from an unlisted workflow was refused in local testing. |
| Execution data | Pruning after 7 days. Successful executions will stop being saved before any real applicant data is processed. |
| Idempotency (planned) | Idempotency key per task, revision and action; transaction-backed claims; events persisted before side effects. |
| Human control (planned) | No automatic approval or submission. Approvals record identity, time and revision hash. |

## Screenshots and demonstration

Captured from the local n8n instance (same pinned version and configuration as the server, throwaway database). All workflows and data are synthetic. No workflow was run for these screenshots; the execution views show stored results of earlier runs.

![Workflow overview with smoke, P2 starter and local security-check workflows](assets/01-workflow-overview.png)

*Workflow overview on the local instance. Naming follows `[project] wfNN | purpose | vN`. The two `[adhoc]` entries are local security checks used during M0 hardening and are not part of the repository.*

![Canvas of the P2 synthetic starter workflow](assets/02-p2-starter-canvas.png)

*P2 starter workflow (`wf00`): a manual trigger, then a synthetic project, then synthetic preparation tasks. It has no credentials and no external connectors.*

![Successful execution of the P2 starter workflow](assets/03-p2-starter-execution.png)

*Stored execution of `wf00`: every node succeeded and one item passed between steps.*

![Output of the starter workflow: seven synthetic preparation tasks](assets/04-p2-starter-output.png)

*Output of the last node: seven fictional preparation tasks (confirm call version, complete project brief, confirm facts, prepare market research, prepare innovation section, review financing, confirm draft), all in status TODO and marked as training data.*

![Successful execution of the parent-calls-child smoke workflow](assets/05-smoke-parent-child-execution.png)

*Platform smoke test: the parent workflow calls an allow-listed child workflow and checks the result. CI runs the same test on every pull request.*

![Code node blocked from reading environment variables](assets/06-env-access-blocked.png)

*Hardening check: a Code node that tries to read environment variables fails with "access to env vars denied".*

## Current development status

| Milestone | Scope | Status |
|---|---|---|
| Baseline | Sanitised repository import with the P2 handover package | Done |
| M0 | Platform foundation, CI, validator, sanitiser, tooling, smoke workflows, hardening | Done (27 Nov 2026) |
| M1 | Task control surface, project database, task event contract, idempotent dispatch with synthetic end-to-end test | Planned |
| M2 | Google Docs drafting surface and Drive evidence storage | Planned |
| M3 | Bounded AI operations with budgets and human gates | Planned |

**Open decisions:**

- Task control surface: Notion as specified, or a Google Sheets alternative.
- Server resize before activation.
- Licence for the workflow repository.
- Retrieval and mapping of the official form templates. The binary `.doc` and `.xlsx` templates have not been inspected yet, so form auto-fill is explicitly out of scope until then.

## Planned improvements

- M1: task event contract, `request_revision` semantics, idempotency and state transitions, proven with a synthetic end-to-end dispatch test.
- M2: one Google Doc per section, so AI proposals never overwrite human edits, plus restricted evidence storage with checksums.
- M3: bounded AI operations with structured outputs, quotas and reviewer gates. Deterministic cross-checks of budget, timeline and character limits.
- Daily coordination digest and error workflow with sanitised error records.
- Reuse of the call-blueprint abstraction for other funding programmes.

[← Back to portfolio](../../README.md)
