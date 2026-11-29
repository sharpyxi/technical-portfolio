# P2 Grant Application Automation (n8n)

> **Status:** in progress. Milestones M0–M4 are implemented and merged (27–28 November 2026): the platform, a Google Sheets task board with an exactly-once dispatcher, brief intake, fact and evidence registers, a daily digest, AI section drafting under spending caps, and section review with approvals bound to the reviewed text. They are tested end to end against fake Google, Telegram and Gemini services and have **not yet run against the real services**. AI is **off by default**; no real AI call has been made, and only training data is used. Cross-document checks and the export package are **planned**.
> **Sibling project:** [Grant Scout](../grant-scout/README.md) runs on the same n8n platform, collects open Slovenian funding calls and converts them into one call format with AI.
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

It runs on a self-hosted n8n runtime that is shared by several independent automation projects. P2 application preparation is the first business project on that platform; [Grant Scout](../grant-scout/README.md) is the second.

| Layer | State |
|---|---|
| Shared n8n platform (runtime, CI, guardrails, tooling) | **Implemented** (M0) |
| Task board and exactly-once dispatcher (Google Sheets, project database) | **Implemented, tested against fakes** (M1) |
| Brief intake, fact and evidence registers, daily digest | **Implemented, tested against fakes** (M2) |
| AI section drafting from confirmed facts, under spending caps | **Implemented, tested against fakes, off by default** (M3) |
| Section review (fixed rules plus AI critique), issues, approvals bound to the reviewed text, stale detection, gates | **Implemented, tested against fakes** (M4) |
| Cross-document checks and export package | **Planned** |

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

Design principles from the specification, now partly implemented:

- **Evidence first.** The system does not invent evidence, financial figures, qualifications, partnerships or market validation. Missing facts become explicit tasks, and drafts mark gaps instead of filling them.
- **Tasks drive automation.** Each task is both a human to-do and a request for a defined automation step. A status change alone never triggers work: an explicit *Action* column states the intent, and the system validates prerequisites and idempotency before acting. *(Implemented, M1.)*
- **People decide facts.** Facts read from the brief are only *candidates* until a person confirms or rejects them. A later contradiction opens a question task instead of overwriting a confirmed value. *(Implemented, M2.)*
- **Humans approve.** AI writes *proposals* into separate documents and never marks anything approved. The highest state automation can set is AI_DRAFTED. An approval is a person's decision, which automation only records once the exact text has been reviewed. *(Implemented, M3–M4.)*
- **Changes invalidate approvals.** A changed text or fact marks the dependent approval STALE. *(Implemented, M4.)* The same for changed requirements and call documents is specified.
- **Numbers come from code.** Budgets and totals are calculated deterministically, never by an LLM.
- **Reusable beyond P2.** Calls are described by a versioned *call blueprint*, so another programme can replace P2 without rebuilding workflow logic. The 28 training tasks are materialised from such a blueprint.

Application lifecycle (from the specification):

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

*Diagram status: specification. The implemented milestones cover the steps up to internal review and the approval of individual sections; final approval, export and the submission states are planned. Any unresolved hard blocker routes to BLOCKED, and changed facts or text mark affected sections STALE (not drawn).*

## My contribution

**Roles:** domain expert (grant consulting), product owner, architect and reviewer.

**Delivery approach.** AI-augmented engineering:

- I set the scope, the process design and the guardrails.
- An AI coding agent (Claude Code) works one milestone per branch and pull request.
- The repository rules forbid the agent to merge, deploy, call paid APIs or activate workflows without my explicit approval.

**Verified from the repository:**

- Every commit is under my account: ten commits and seven merged pull requests on 27–29 November 2026 (P2 M0–M4 and Grant Scout M1–M2). CI passed on the M4 pull request.
- The project manifest names me as owner. The decisions log records my decisions on scope, infrastructure, AI spend limits and manual submission. The project documentation records my later decision to use Google Sheets instead of the originally specified Notion.

**Domain input.** The P2 domain material comes from my own grant-consulting work and earlier P2 applications:

- the interpretation of the scoring rubric;
- the evidence rules for each criterion;
- the section taxonomy and the task blueprint;
- the content of the prompt library.

## Implemented functionality

### Shared n8n platform (M0)

| Component | What it does |
|---|---|
| Pinned runtime | n8n 2.49.7 in Docker Compose, with its own PostgreSQL database and role, a memory limit, a health check and log rotation. |
| Local and CI overlay | The same compose file plus a throwaway PostgreSQL 17, so a workstation and CI run exactly the server configuration. |
| Hardening | Environment access blocked in Code nodes, shell, SSH and file-watch nodes disabled, file access restricted, OAuth callbacks require login, telemetry and template fetching off. |
| Workflow tooling (`n8nctl`) | Import, export, publish and smoke-test workflows through the n8n CLI, without API keys. Creates empty credential placeholders, publishes sub-workflows before their callers and waits until the running instance has applied each publication. |
| Database migrations | Checksummed, forward-only migrations and SQL rule tests per project database. |
| Sanitised export | Exported workflow JSON is normalised and stripped of instance-specific data before it is committed. |
| Publication validator | Repository structure checks, a check of every project manifest against its schema, and a scan of every publishable file against a local denylist of private terms. The validator has its own self-tests. |
| Smoke workflows | Connector-free workflows: a parent calls a child (allowed by a caller allow-list) and a schedule heartbeat. Used in CI and after deploys. |

### P2 project (M1–M4)

The working surface is Google Sheets, chosen over the originally specified Notion. A **control sheet** lists applications. Each application gets its own Drive folder, a **Tasks sheet** (with Facts, Evidence, Issues, Gates and Help tabs) and a **Brief** Google Doc. The canonical state lives in the project's own PostgreSQL database; the sheets are a view that people edit.

| Capability | How it works |
|---|---|
| Application workspace (wf01) | A title typed into the control sheet becomes an application code (`GP2-0001`), a folder, a Tasks sheet with 28 training tasks from the call blueprint, and a brief document linked in its task. Re-running creates nothing new. |
| Task actions (wf03, wf05) | A person picks an *Action* on a task: **CHECK** lists unmet prerequisites, **REQUEST_INFO** adds an information task, **GENERATE** drafts a section once its prerequisites are approved, **REVIEW** checks the latest draft, **EXTRACT** reads the brief. Every two minutes the dispatcher finds rows with an Action, handles each request once, writes the result back and clears the Action. |
| Three separate concerns | *Action* is what a person asks for. *Run state*, *Message* and *Request #* are what automation did, in protected columns. *Status* is the human workflow state. |
| Brief intake (wf02) | EXTRACT reads the brief document by its headings, **without AI**. Each answered part becomes a candidate fact; an empty or "don't know" answer becomes an information task. An unchanged brief is recognised by its hash and changes nothing. |
| Fact register | People confirm or reject facts in the Facts tab, and editing a value creates a new version. If a changed brief contradicts a confirmed fact, a question task opens and the confirmed value stays until a person decides. |
| Evidence register | A row with a link is registered as `EV-0001`, SUBMITTED. Only a named person can set VERIFIED or REJECTED. Automation never opens the files. |
| Daily digest (wf10) | Every morning the control sheet's Digest tab shows, per application, open tasks, facts to confirm, evidence to verify, open issues and gate results. Optionally one Telegram message per day, with codes and counts only. |
| Section drafting (wf06, M3) | GENERATE on one of six drafting tasks writes one application section from **confirmed facts only**, with Gemini or a mock. Each draft goes into a new Google Doc and records the model and prompt version. Spending caps are checked before every call (see [AI implementation](#ai-implementation-and-orchestration)). |
| Section review (wf07, M4) | REVIEW reads the latest draft document as text and runs **fixed rule checks without AI**: fact references that are not (or no longer) confirmed, numbers that no confirmed fact contains, unsupported superlatives, leftover mock text, open questions from drafting and excessive length. When AI is on, a critique against the scoring rubric adds issues with a quote and a suggested fix, under the same caps; the same text and facts reuse the earlier critique. |
| Issues register | One row per finding with severity (BLOCKER, HIGH, MEDIUM, LOW). Repeated reviews do not duplicate findings. A named person sets RESOLVED or WAIVED. An open BLOCKER or HIGH finding sets the task to NEEDS_CHANGES. |
| Approvals bound to the text | Setting a drafting task to APPROVED is a request. Automation records it only if the draft's facts are still current, that exact text was reviewed and nothing blocking is open; otherwise the task's message says why. The approval stores a hash of the text and the fact versions it used. |
| Stale detection | Every poll checks the version of each approved document and re-reads the text only if the version changed. A changed text or fact makes the approval and the task STALE. Moving a task off APPROVED withdraws the approval. |
| Gates | The Gates tab computes G2 (every fact the sections need is confirmed, none awaits a decision, no information task is open) and G3 (every section approved, nothing blocking). G5 fails on any stale approval; otherwise it stays NOT_CHECKED, because the cross-section consistency check is not built yet. Gates that need data the system does not have yet (official call, eligibility review, finance, export) stay NOT_CHECKED, which never counts as a pass. |
| Error handling (wf99) | Every P2 workflow reports failures to an error workflow, which writes a short line to an operations log table and the control sheet's Ops log tab. |
| Setup and rollback | A one-time setup workflow (wf90) creates the root folder and control sheet. A documented kill switch, unpublish commands and a removal procedure cover rollback. |

**Tests.** Four SQL rule-test suites cover dispatch, intake, drafting and review:

- registration, request numbering, replay of unacknowledged requests, readiness, information tasks, stale claims and isolation between applications;
- fact versions and conflicts, the sheet sync and the once-a-day digest;
- drafting only from confirmed facts, the draft cache, cost reservation and settlement, the daily, monthly and per-application caps, and release on failure;
- review findings and their deduplication, issues resolved or waived by name, approvals refused for unreviewed text, open blocking issues or outdated facts, staleness from text and fact changes, withdrawal, the critique cache and the gates.

An end-to-end test runs the real workflows on a local n8n with Google Sheets, Drive, Docs, Telegram and Gemini replaced by a fake service. Across 26 scenarios (45 checks) it edits the sheets, the brief and the drafts as a person would between runs. That includes:

- a failed sheet write that must be repaired on the next poll without running the action twice;
- a call over the daily cap that must not happen;
- a draft citing an unknown fact that must be flagged;
- an approval that must be refused because the draft's facts changed;
- an edit to an approved document that must make the approval stale.

CI runs both suites on every relevant pull request.

## Technology stack

| Layer | Technologies |
|---|---|
| Orchestration | n8n 2.49.7 (self-hosted, pinned) |
| Data | PostgreSQL 17: n8n's internal database and a separate project database with its own role; business rules as SQL functions |
| Working surface | Google Sheets (task board, registers, digest), Google Drive (folders) and Google Docs (brief) through OAuth on the owner's account |
| Notifications | Telegram Bot API (optional daily digest) |
| Containers | Docker Compose with a local and CI overlay |
| Tooling | Python: workflow generator, import/export/publish/smoke CLI, migration runner, sanitiser, publication validator |
| AI | Google Gemini with a JSON response schema for drafts and review critiques (off by default; a mock otherwise) |
| Tests | SQL rule tests; end-to-end test against a fake Google, Telegram and Gemini service |
| CI | GitHub Actions (offline checks; throwaway n8n with smoke, SQL and end-to-end tests; export-equality check) |

## High-level architecture

```mermaid
flowchart LR
    subgraph google["Google Workspace"]
        ctrl["Control sheet<br/>applications, digest, ops log"]
        tasks["Tasks sheet per application<br/>Tasks, Facts, Evidence,<br/>Issues, Gates"]
        brief["Brief and draft<br/>documents per application"]
    end

    subgraph server["Private server"]
        n8n["n8n runtime<br/>bound to 127.0.0.1"]
        appdb[("Project database<br/>canonical state + rules")]
        n8ndb[("n8n database")]
    end

    subgraph ci["CI, no secrets"]
        v["Publication and<br/>structure checks"]
        rt["Throwaway n8n + fakes:<br/>smoke, SQL, end-to-end"]
        e["Committed JSON ==<br/>fresh sanitised export"]
    end

    owner(["Owner"]) -- "SSH tunnel" --> n8n
    people(["Application team"]) --> ctrl
    people --> tasks
    people --> brief
    n8n <--> ctrl
    n8n <--> tasks
    n8n <--> brief
    n8n <--> appdb
    n8n --> n8ndb
    n8n -. "optional digest" .-> tg["Telegram"]
    n8n -. "drafts and critiques,<br/>only when AI is on" .-> gem["Gemini API"]
    repo["Workflow repository"] --> ci
    ci --> review["Owner review<br/>and merge"]
    review -. "owner-approved deploy" .-> n8n
```

Boundaries that keep the platform multi-project:

- **Runtime:** one private n8n instance (scheduler, editor and execution engine) shared by all projects.
- **Project:** each project owns its workflows, prompts, schemas, credentials and database. Projects do not share tables or call each other's workflows without a published, versioned interface.
- **Repository:** holds approved workflow definitions only. Execution history, credentials and applicant files stay outside it.

## Data flows and integrations

Implemented request handling (M1–M4):

```mermaid
sequenceDiagram
    autonumber
    actor P as Team member
    participant S as Tasks sheet
    participant D as wf03 dispatcher
    participant DB as Project database
    participant C as wf05 action core
    participant X as wf02 intake / wf06 draft / wf07 review

    P->>S: Set Action on a task (e.g. EXTRACT, GENERATE, REVIEW)
    loop Every 2 minutes
        D->>S: Read sheet
        D->>DB: Sync statuses, facts, evidence and issues
        D->>DB: Settle approval requests, mark changed approvals STALE, compute gates
        D->>C: Each row with an Action
        C->>DB: Number and claim the request in one transaction
        alt Prerequisites missing
            C-->>D: NEEDS_INFO naming the missing tasks
        else Allowed
            C->>X: Extract facts, write a draft or review it
            X-->>C: Result
            C->>DB: Store result
        end
        D->>S: Run state, message and request number, Action cleared
        D->>DB: Acknowledge
    end
    Note over S,C: Failed sheet write: the request stays open,<br/>and the next poll applies the stored result once

```

Workflow modules and their state:

| Module | Purpose | Trigger | Human gate | State |
|---|---|---|---|---|
| wf00 | Synthetic starter | manual | — | Implemented (synthetic) |
| wf01 | Application workspace | every 2 minutes | — | **Implemented** (M1–M2) |
| wf02 | Brief intake, no AI | sub-workflow | A person confirms or rejects each fact | **Implemented** (M2) |
| wf03 | Task dispatcher, sheet sync, approvals, stale detection and gates | every 2 minutes | A person sets APPROVED; automation only records it | **Implemented** (M1–M4) |
| wf04 | Evidence register | — | Named reviewer verifies evidence | **Implemented inside wf03's sync** (owner decision: no separate workflow) |
| wf05 | Task action core | sub-workflow | — | **Implemented** (M1–M4) |
| wf06 | Draft section | sub-workflow | Reviewer accepts draft | **Implemented** (M3; AI off by default) |
| wf07 | Review section | sub-workflow | A named person resolves or waives each issue | **Implemented** (M4; AI critique off by default) |
| wf08 | Cross-document check | sub-workflow | — | Planned |
| wf09 | Export package | task action | Authorised approver signs off | Planned |
| wf10 | Daily digest | daily | — | **Implemented** (M2; issues and gates M4) |
| wf90 | One-time setup | manual | — | **Implemented** (M1) |
| wf99 | Error handling | error trigger | — | **Implemented** (M1) |

| Integration | Purpose | Verification |
|---|---|---|
| Google Sheets and Drive | Control sheet, task sheets, registers, digest, folders | End-to-end test against a fake service; first run against real Google pending |
| Google Docs | Brief document, drafts, and the document version and text read for reviews and stale checks | Same |
| Telegram Bot API | Optional daily digest | Same |
| Google Gemini API | Section drafts and review critiques (only when AI is switched on) | Same; no real call made yet |
| PostgreSQL (project database) | Canonical state and rules | SQL rule tests and end-to-end test on a real PostgreSQL |

## AI implementation and orchestration

**Implemented (M3–M4):** section drafting and a review critique with Google Gemini, built on the M1–M2 mechanics. AI is **off by default**, and drafts are then mock text through the same path. Tests and CI use a fake Gemini service; no real model call has been made yet. The brief itself is still read by fixed rules, without AI.

- **Confirmed facts only.** A draft request first checks that every fact the section needs is CONFIRMED. If not, it names the missing ones and calls nothing. Unconfirmed, rejected and superseded facts never reach the model.
- **Spending caps before the call.** The worst-case cost is reserved against daily, monthly and per-application caps; over a cap, nothing is called. Afterwards the reservation becomes the actual cost from the reported tokens, and a failed call that billed nothing releases it. The caps are owner decisions: 3 USD a day, 15 USD a month and 30 calls per application.
- **Versioned prompts.** Prompts are versioned files; every draft records the model and a hash of the prompt set.
- **Checked before stored.** The answer must have finished normally and be valid structured output. Fact references the model was not given are removed and flagged.
- **Never overwrite people.** Each draft goes into a new Google Doc with the facts used, open questions, claims to verify, and the model and prompt version. Identical inputs reuse the earlier draft without a second call.
- **Never automatic.** Automation sets AI_DRAFTED at most, and a failed call is not retried until a person asks again.
- **Critique on top of rules, not instead of them.** In a review, fixed rules in code run first and always. The AI critique only adds issues, each with a rubric criterion, a quote from the text and a suggested fix; it runs under the same ledger and caps, and the same text and facts reuse the earlier critique. Neither the rules nor the AI can approve: a person resolves or waives each issue and sets the approval.

**Specified, not implemented:** further bounded operations (eligibility review, cross-document checks, finance narrative, turning reviewer feedback into actions), each with structured outputs, domain controls from the rubric (for example no inflated innovation claims, quantified environmental effects, specific target markets) and human review gates.

The prompt library and node configurations are proprietary and not published in this portfolio.

## Infrastructure and deployment

- **Runtime placement:** one self-hosted n8n instance on a private Linux server. It listens only on the loopback interface and is reached through an SSH tunnel, with no public editor and no generic public webhooks.
- **Databases:** n8n's internal database is a dedicated database and role on the server's PostgreSQL. Each business project that needs durable state gets its own database and limited role (for P2, other roles cannot connect), never tables inside n8n's database.
- **Workflows as generated code:** the P2 workflow JSON is generated by a Python script in the repository, so changes are reviewed as code and the export-equality check proves that what is committed is what runs.
- **Delivery flow:** branch → PR → CI (static checks, then smoke, SQL and end-to-end tests on a throwaway pinned n8n) → owner review → merge → owner-approved deploy → migrate → import → publish → smoke test. Pull-request jobs never deploy, never reach the server and never receive secrets.
- **Versioning:** plain JSON exports are the source of truth. n8n's paid source-control features are not assumed.

## Security and reliability

| Concern | Measure |
|---|---|
| Exactly-once actions | The project database numbers and claims each request in one transaction. A failed sheet write is repaired on the next poll from the stored result, without repeating the action. Rows are rewritten from the database with keys and versions, so repeats never duplicate. |
| No missed requests | The dispatcher looks for any row with an Action, so nothing depends on catching an edit event. Edits to other columns never trigger anything. |
| Rules in one place | Prerequisites, allowed actions, information tasks, stale runs, approvals and gates are SQL functions with their own tests, not logic spread across nodes. |
| Approvals that cannot drift | An approval is bound to a hash of the reviewed text and the fact versions the draft used. Any later change to either makes it STALE, and an unchecked gate never counts as passed. |
| Least privilege | Drive access is limited to files n8n created itself; the only other Google permission is Sheets. The project role can use only its own database. Evidence files are never opened. |
| Kill switch | One project setting stops all side effects; requests wait untouched until it is switched back. |
| Minimal notifications | The Telegram digest carries application codes and counts only: no titles, facts or documents. |
| Repository hygiene | A validator blocks private terms, credentials and instance identifiers in every publishable file. Exports are sanitised, and CI fails if committed JSON differs from a fresh sanitised export. |
| Runtime exposure | Loopback-only port and SSH-tunnel access. Telemetry and template fetching off. |
| Code-node hardening | Environment-variable access blocked (verified, see screenshot). Shell, SSH and file-watch nodes excluded. File access restricted to one directory. |
| Sub-workflow access | Child workflows accept calls only from an explicit allow-list. A call from an unlisted workflow was refused in local testing. |
| Test safety | The end-to-end test refuses to run without the local database container and is never pointed at the server. Only training data is used. |

## Screenshots and demonstration

Captured from the local n8n instance (same pinned version and configuration as the server, throwaway databases) after a run of the end-to-end test. Google Sheets, Drive, Docs and Telegram were replaced by the test's fake service, and all data is fictional training data. No workflow was run for these screenshots; the execution views show stored results. Wide canvases are cropped to the workflow area.

![Workflow list on the local instance](assets/01-workflow-overview.png)

*Workflows on the local instance. Naming follows `[project] wfNN | purpose | vN`. Sub-workflows are published so that only their allow-listed callers can run them. The `[grants-scout]` entries belong to the sibling [Grant Scout](../grant-scout/README.md) project. The `[adhoc]` entries are local security checks from M0 hardening and are not part of the repository.*

![Canvas of the task dispatcher](assets/02-dispatcher-canvas.png)

*Task dispatcher (wf03), every two minutes. Main path: read each application's sheet and sync statuses, facts, evidence and issues into the project database, then compute approval work and gates. Upper branch: write sync changes back to the sheet. Middle branch (M4): for approved sections, check the document version, re-read the text only if it changed, settle approval requests and mark changed approvals STALE. Lower branch: hand each row with an Action to the action core, write the result back to the sheet and acknowledge it in the database.*

![Dispatcher execution in which the sheet write failed](assets/03-dispatcher-failed-write.png)

*A stored run from the end-to-end test in which the fake Google service was told to fail the sheet write (red node). The action itself had already completed and its result was stored, so the request stays unacknowledged. The next poll writes that stored result instead of running the action again.*

![Error handler execution](assets/04-error-handler-execution.png)

*The same failure reached the error workflow (wf99), which records a short description in the operations log table and appends it to the control sheet's Ops log.*

![Action core execution for a review request](assets/05-action-core-execution.png)

*Action core (wf05) handling a REVIEW request: the request is numbered and claimed in the database, the review sub-workflow (wf07) runs, and the result is stored. The extraction and drafting branches were not taken.*

![Stored result of an extraction with a conflicting fact](assets/06-extraction-result.png)

*Result of a brief extraction from an earlier test run (synthetic brief, in Slovenian). Six facts were read and one conflicts with an earlier confirmed value. The conflict is not applied: the Facts row shows the new value as version 2 with the explanation "CONFIRMED replaces it; REJECTED keeps v1", and a new question task `T04-I1` blocks T04 until a person decides.*

![Brief intake execution](assets/07-brief-intake-execution.png)

*Brief intake (wf02): load settings, export the brief document as text, and read the answers by their headings. No AI is involved.*

![Daily digest execution](assets/08-daily-digest-execution.png)

*Daily digest (wf10): build the counts in the database, rewrite the Digest tab (adding it if missing), then send at most one Telegram message per day. A database claim makes a second run on the same day send nothing.*

![Output of the daily digest](assets/09-daily-digest-output.png)

*Digest content for the fictional application `GP2-0001`: open tasks, information requests, facts to confirm, evidence to verify, failed requests, open issues and gate results, plus automation errors. G2 and G3 fail because this test application still has open information tasks and unapproved sections; G5 is NOT_CHECKED because no approval is stale at this point and the cross-section check is not built yet. The Telegram text carries codes and counts only. The "AI spend" amount was computed from token counts returned by the fake AI service in the test; no real AI call was made.*

![Section review execution](assets/12-review-section-execution.png)

*Section review (wf07, M4): load settings, read the latest draft document as text, plan the review in the database, run the fixed rule checks, then (because AI was on in this test) build the critique request, call the fake Gemini service and read its answer. If the document cannot be read or AI is off, the run goes straight to the result.*

![Stored result of a section review](assets/13-review-result.png)

*Result of that review (fictional draft, in Slovenian). The rule check `R-GAP` found an open question left from drafting ("How many customer conversations were held?"); the AI critique, against rubric criterion C03, asked for a comparison with at least three alternatives. Both are MEDIUM, so the task is not blocked. The result carries the hash of the reviewed text, which a later approval must match. The draft text, the critique and the token counts all come from the fake AI service.*

![Successful execution of the parent-calls-child smoke workflow](assets/10-smoke-parent-child-execution.png)

*Platform smoke test (M0): the parent workflow calls an allow-listed child workflow and checks the result. CI runs the same test on every relevant pull request.*

![Code node blocked from reading environment variables](assets/11-env-access-blocked.png)

*Hardening check (M0): a Code node that tries to read environment variables fails with "access to env vars denied".*

## Current development status

| Milestone | Scope | Status |
|---|---|---|
| Baseline | Sanitised repository import with the P2 handover package | Done |
| M0 | Platform foundation, CI, validator, sanitiser, tooling, smoke workflows, hardening | Done (27 Nov 2026) |
| M1 | Google Sheets task board, project database, exactly-once dispatcher, error handler, end-to-end test against fakes | Done (27 Nov 2026) |
| M2 | Brief intake without AI, fact and evidence registers, daily digest | Done (27 Nov 2026) |
| M3 | AI section drafting from confirmed facts, under spending caps (off by default) | Done (27 Nov 2026) |
| M4 | Section review (rules and AI critique), issues, approvals bound to the reviewed text, stale detection, gates | Done (28 Nov 2026) |
| First real run | Workflows against real Google and Telegram, then AI switched on, on the owner's account | Pending (owner) |
| Cross-checks, export | wf08–wf09; the remaining gates | Planned |

**Open decisions:**

- Server resize before activation on the server.
- Licence for the workflow repository.
- Retrieval and mapping of the official form templates. The binary `.doc` and `.xlsx` templates have not been inspected yet, so form auto-fill is explicitly out of scope until then.

## Planned improvements

- First run against the real services on the owner's account, then the first real drafts and reviews under the spending caps.
- Cross-document checks of budget, timeline and character limits (wf08), with deterministic checks in code.
- The remaining gates (official call, eligibility review, finance data, export), which are NOT_CHECKED today.
- Export package with a manual-submission checklist (wf09).
- Reuse of the call-blueprint abstraction for other funding programmes.

[← Back to portfolio](../../README.md)
