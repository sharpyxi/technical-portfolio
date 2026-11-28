# Grant Scout: Slovenian funding calls matched to companies (n8n)

> **Status:** in progress. Milestone M1, the daily collection of open calls from four Slovenian public funders, is implemented and merged (28 November 2026). It is tested end to end against fake copies of the four sites, built from their public pages, and has **not yet run against the real sites**. Scraping is **off by default** until the owner approves the first run. AI conversion (M2), company matching (M3) and e-mail notices (M4) are **planned**.
> **Platform:** the same self-hosted n8n runtime as the sibling [P2 Grant Application Automation](../grant-automation/README.md) project, with its own database, role, credential and workflows.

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

Grant Scout covers the step before an application: finding out which open calls fit which company. Once a day it reads the open calls of four Slovenian public funders, tracks what is new, changed or closed, and keeps every distinct version of each call page. Later milestones will convert each call into one shared format with AI, match the calls against a list of client companies and send reviewed e-mail notices.

| Layer | State |
|---|---|
| Sources as data, daily scrape, listings and call-page versions, source health | **Implemented, tested against fake sites, off by default** (M1) |
| AI conversion of each call page to one shared call format | **Planned** (M2); the format is already defined as a JSON schema |
| Companies from Google Sheets, rule filter, AI score with reasons | **Planned** (M3) |
| E-mail notices, first to the owner only, then with the owner's daily approval | **Planned** (M4) |

The funders covered by M1:

| Source | Funder | How its list is read |
|---|---|---|
| ARIS | Slovenian Research and Innovation Agency | HTML cards on one page |
| SPIRIT | SPIRIT Slovenia, the public agency for entrepreneurship and internationalisation | the public JSON API that its own site uses |
| SPS | Slovenian Enterprise Fund | WordPress list requests, ten calls per page |
| SRRS | Slovene Regional Development Fund | an HTML table |

## Business problem and target users

**Problem.** Slovenian funding calls are published on separate agency websites, each with its own layout, and change after publication: deadlines move, documents are added, calls close early when funds run out. A consultant who serves several companies checks these sites by hand and matches each call to each client from memory. Calls are missed or noticed late, and a change to a call already being prepared can go unnoticed.

**Target users**

- Grant consultants who follow the calls for a portfolio of client companies.
- Client companies, who will receive a notice only for calls that fit them and only with their consent.

## Product design and functional scope

Owner decisions recorded in the repository (27 November 2026):

- **Sources:** ARIS, SPIRIT, SPS and SRRS daily; more later, each added as a database row.
- **Companies:** maintained in Google Sheets, from a template with fictitious rows.
- **AI:** Google Gemini on its free tier, with a key separate from the P2 project's. Free-tier inputs may be used by the provider, so company descriptions given to it must not be confidential.
- **E-mail:** a transactional e-mail service in two stages. In test mode every notice goes to the owner only. In review mode the owner approves each day's batch. Nothing is sent to companies automatically.

Design principles:

- **Sources are data, not code.** A funder is a row with a base URL and a configuration that says how to read its list and its call pages. No workflow node is specific to a source. A new funder needs new code only if its site works in a way the four existing kinds of list (HTML cards, JSON API, paged list requests, HTML table) do not cover.
- **Never conclude from a bad read.** Only a complete, non-empty list may mark calls as gone. An error page, an empty result (usually a broken selector) or a list cut short by the page limit never closes anything.
- **Keep history, not just the latest state.** Each distinct text of a call page is a version, so a later change to a call is visible and can be acted on.
- **Polite and contained.** One request at a time, with a pause, a generic User-Agent and a small daily volume. One failing site does not stop the others.
- **One format for matching.** Matching will read only the shared call format, never raw pages, so the AI conversion and the matching can be tested and changed separately.
- **People send.** Notices will go out only after the owner's approval, and only to companies that have given consent.

## My contribution

**Roles:** domain expert (Slovenian funding landscape), product owner, architect and reviewer.

**Delivery approach.** AI-augmented engineering: I chose the sources, the data ownership, the AI and e-mail providers and the staged sending rules; an AI coding agent (Claude Code) implemented the milestone on its own branch and pull request, which I reviewed and merged. The project rules forbid any request to a real funder site, real AI call or real e-mail without my explicit approval each time.

**Verified from the repository:**

- The M1 commit and its merged pull request are under my account (28 November 2026); the commit is co-authored by the coding agent.
- CI passed on the pull request: repository validation, and the smoke, SQL and end-to-end tests of both n8n projects.

## Implemented functionality

| Capability | How it works |
|---|---|
| Daily scrape (wf01) | At 06:00 one linear workflow plans the requests in the database, fetches the list pages, finds the call cards with selectors from the source's configuration (or maps the JSON), records the listings, fetches the call pages the database selected, extracts the main text and document links, and records the pages. |
| Listings | Every call seen, keyed by the source's API id or by its URL path, with first and last seen dates and a *gone* flag. |
| When a call page is read | When the listing is new, when its list entry changed (countdown text such as "125 days left" is ignored), when the last read failed, or when the stored copy is older than seven days. At most 60 call pages per run. |
| Page versions | A new version is stored only when the main text changed (SHA-256). Each new version is queued for the AI conversion in M2, and an older unprocessed version is superseded. Document links (mostly PDFs) are stored as absolute links; the documents are not opened. |
| Run control | One active run at a time. A run older than a set limit is failed so the next one can start. |
| Source health | Each source's result per run is OK, EMPTY, TRUNCATED or FAILED. A health view counts failed runs in a row, so a redesigned site shows up as a failing source instead of silently empty data. |
| Kill switch | A database setting, off by default, stops every request. While it is off the scheduled run sends nothing and records nothing. |
| Error handler (wf99) | Logs workflow errors to an operations table and fails the active run. |
| Shared call format | A JSON schema for what M2 will produce for every call: funder, programme, kind of call, instruments (grant, voucher, loan …), deadlines, amounts, co-financing rate, eligible applicant types and sizes, regions, sectors, technology readiness levels, eligible costs, a Slovene summary, documents, and the questions the page left unanswered. |
| Companies template | A Google Sheets layout for the client list, with fictitious rows, generated by a script. Real company data never enters the repository. |

**Tests.** SQL rule tests cover the kill switch, one active run, new, duplicate, changed and gone listings, the fact that FAILED, EMPTY and TRUNCATED lists never close listings, page versions and the M2 queue, refresh by age and stale runs. An end-to-end test runs the real workflow on a local n8n against four fake sites over five simulated days, with 16 checks:

- **Off by default:** no request and no run.
- **First run:** every source and all four kinds of list are read. Each call page is stored as version 1 with its main content, without site navigation, and with absolute document links. Every request goes only to the four fake sites.
- **Unchanged day:** only the lists are read; no call page and no new version.
- **Day with changes:** a call missing from a complete list is marked gone, while countdown text alone changes nothing. A site outage is recorded as FAILED and closes none of its calls. A new call is listed, and its failed call page is recorded rather than stored as text. A re-read page with new text becomes version 2.
- **Next day:** the failed page is read again, and source health shows the failing site's two failed runs in a row.

The fake sites serve copies of the real public list and call pages, saved once on 27 November 2026 and cleaned by a script: no scripts, forms or styles, and contact names, e-mail addresses and phone numbers replaced with fictitious ones.

## Technology stack

| Layer | Technologies |
|---|---|
| Orchestration | n8n 2.49.7 (self-hosted, pinned, shared platform): HTTP Request, HTML extraction, Code and PostgreSQL nodes |
| Data | PostgreSQL 17, a project database with its own role; scrape decisions as SQL functions |
| Schemas | JSON Schema for the shared call format |
| Tooling | Python: workflow generator, fixture sanitiser, companies-template generator |
| Tests | SQL rule tests; end-to-end test against fake funder sites (a small Python server behind four network aliases) |
| CI | GitHub Actions on the shared platform pipeline |
| Planned | Google Gemini (M2–M3), Google Sheets (M3), transactional e-mail (M4) |

## High-level architecture

```mermaid
flowchart LR
    subgraph funders["Public funder sites"]
        aris["ARIS"]
        spirit["SPIRIT<br/>(JSON API)"]
        sps["SPS"]
        srrs["SRRS"]
    end

    subgraph server["Shared n8n runtime"]
        wf01["wf01 daily scrape<br/>06:00"]
        db[("Project database<br/>sources, runs, listings,<br/>page versions, health")]
        wf02["wf02 AI conversion<br/>(planned)"]
        wf03["wf03 matching<br/>(planned)"]
        wf04["wf04 notices<br/>(planned)"]
    end

    funders -- "read-only, one request<br/>at a time, kill switch" --> wf01
    wf01 <--> db
    db -. "queued page versions" .-> wf02
    wf02 -. "call format" .-> gem["Gemini<br/>(planned)"]
    wf02 -.-> db
    sheet["Companies<br/>(Google Sheets, planned)"] -.-> wf03
    db -.-> wf03
    wf03 -.-> wf04
    wf04 -. "owner approves<br/>each day's batch" .-> owner(["Owner"])
    wf04 -. "after approval<br/>and consent" .-> cos(["Client companies"])
```

*Solid lines are implemented (M1); dashed lines are planned.*

The project is independent of P2 on the same runtime. It has its own database and role, which other roles cannot connect to, its own credential, and its own workflow IDs. The two projects share only the platform: the pinned n8n, the tooling, CI and the publication guardrails.

## Data flows and integrations

Implemented daily run (M1):

```mermaid
sequenceDiagram
    autonumber
    participant N as wf01 (n8n)
    participant DB as Project database
    participant F as Funder sites

    N->>DB: Start run (only if enabled and no other run is active)
    DB-->>N: List requests per enabled source
    loop Each list page, one at a time with a pause
        N->>F: Fetch list page or JSON
        F-->>N: Page, or an error
    end
    N->>N: Find cards and read title, link and card text
    N->>DB: Record listings
    DB-->>N: New, changed, failed or old call pages to read (max 60)
    loop Each call page, one at a time with a pause
        N->>F: Fetch call page
        F-->>N: Page, or an error
    end
    N->>N: Extract main text and document links
    N->>DB: Record pages (new version only if the text changed)
    Note over N,DB: Per source: OK, EMPTY, TRUNCATED or FAILED.<br/>Only a complete, non-empty list marks calls as gone.
```

How a source's list result is applied:

```mermaid
flowchart TD
    r["List result for one source"] --> e{"Request failed?"}
    e -- yes --> failed["FAILED: nothing closed,<br/>failed-run count increases"]
    e -- no --> z{"No calls found?"}
    z -- yes --> empty["EMPTY: nothing closed<br/>(likely a broken selector)"]
    z -- no --> t{"Cut short by<br/>the page limit?"}
    t -- yes --> trunc["TRUNCATED: listed calls<br/>recorded, nothing closed"]
    t -- no --> ok["OK: listed calls recorded,<br/>missing calls marked gone"]
```

| Integration | Purpose | Verification |
|---|---|---|
| Funder websites (ARIS, SPIRIT, SPS, SRRS) | Read-only list and call pages; about seven list requests a day plus new or changed call pages; their robots.txt files (checked 27 November 2026) allow these paths | End-to-end test against fake copies; first real run pending the owner's approval |
| PostgreSQL (project database) | Sources, runs, listings, page versions, health, operations log | SQL rule tests and end-to-end test on a real PostgreSQL |
| Google Gemini | Conversion to the call format, match scoring | Planned (M2–M3) |
| Google Sheets | Company list | Planned (M3) |
| Transactional e-mail | Notices to companies and an owner digest including source health | Planned (M4) |

## AI implementation and orchestration

**No AI in M1.** Collection, change detection and source health are deterministic.

**Planned:**

- **M2, conversion.** Each queued page version will be converted once into the shared call format by Gemini, under the free tier's rate limits. Output that fails the schema check is rejected, not stored. Fields the page does not answer are listed as missing instead of being guessed.
- **M3, matching.** Calls will first pass a rule filter (company size, region, applicant type, call status, deadline). Only the remaining pairs get an AI score with written reasons. Only active companies that have given consent are considered.
- **M4, notices.** Exactly one notice per company per call. Nothing is sent without consent, and in review mode nothing is sent without the owner's approval of the day's batch.

Tests will use a fake AI service, as in the P2 project.

## Infrastructure and deployment

- **Placement:** the shared private n8n instance (loopback only, reached through an SSH tunnel), and a separate project database with its own role on the server's PostgreSQL.
- **Workflows as generated code:** the workflow JSON is generated by a Python script in the repository, reviewed as code and imported with the platform's tooling. The workflows' fixed IDs mean that re-importing replaces them in place.
- **First real run:** documented as a manual step for the owner: switch scraping on, run once by hand, then check source health and the stored pages. Status codes and messages from that check are safe to share for review.
- **Rollback:** switch scraping off, unpublish the schedule, fail a stuck run by hand, restore the database dump taken before a migration, or remove the project completely. All steps are documented.

## Security and reliability

| Concern | Measure |
|---|---|
| Effect on third-party sites | Read-only requests, one at a time with a pause, a generic User-Agent without personal contact data, and a small daily volume. robots.txt checked for every path used. Off by default. |
| Wrong conclusions from bad reads | Failed, empty and truncated lists never close calls. Countdown text is ignored when comparing list entries. A call page is re-read only for a reason, and a failed read is retried on the next run. |
| Silent breakage | Per-source status in every run and a count of failed runs in a row. Selector breakage after a site redesign shows as EMPTY or FAILED. |
| Isolation | Own database, role, credential and workflow IDs. Other roles cannot connect to the database. |
| Test safety | Tests use only the fake sites and saved pages. The end-to-end test stops if any source still points at a real site. A new or refreshed saved page needs the owner's approval (it is a request to the real site), goes through the sanitiser and is read by a person before commit. |
| Data protection | M1 stores only public information from public funders. Company data (M3) will stay in a private Google Sheet and never enter the repository. |
| Repository hygiene | The platform's publication validator also scans the saved HTML pages for private terms. |

## Screenshots and demonstration

Captured from the local n8n instance (same pinned version and configuration as the server, throwaway databases) after a run of the end-to-end test. The funder sites were the test's fake sites, serving sanitised copies of public pages. No workflow was run for these screenshots; the execution views show stored results.

![Execution of the first scrape run](assets/01-first-run-execution.png)

*First run (wf01) against the four fake sites: seven list requests, 41 call cards read from the three HTML lists plus four calls from SPIRIT's JSON API, then 45 call pages fetched, extracted and stored as version 1.*

![Recorded listings in a run with a site outage](assets/02-outage-run-listings.png)

*"Day with changes" in the test. SPS returned an error and is FAILED: no listings, and none of its calls closed. ARIS listed one call fewer than before, so that call is marked gone; SPIRIT has one new call. `details` holds the two call pages the database chose to read: the new SPIRIT call and an SRRS call whose list entry changed. Each source's reading configuration travels with the request.*

![Call pages prepared in the outage run](assets/03-failed-call-page.png)

*The same run's call pages: the new SPIRIT call page returned HTTP 503, while the SRRS page was read normally.*

![Recorded pages in the outage run](assets/04-outage-run-pages.png)

*Result: the failed page is recorded as failed, not stored as text, and is read again on the next run. The SRRS page had new text and became version 2.*

## Current development status

| Milestone | Scope | Status |
|---|---|---|
| M1 | Sources, daily scrape, listings and page versions, source health | Done (28 Nov 2026) |
| First real run | Scraping switched on, one manual run, health check | Pending (owner approval) |
| M2 | AI conversion to the shared call format | Planned |
| M3 | Companies from Google Sheets, rule filter, AI match score with reasons | Planned |
| M4 | E-mail notices in test mode, then review mode; owner digest with source health | Planned |

**Known limits of M1:**

- Only the HTML or JSON of a call page is read. PDF attachments are stored as links, not opened.
- Very long call texts are cut at 60,000 characters and marked as truncated. One research call reaches that, mostly with legal bases at the top, which M2 must take into account.
- Selectors break when a site is redesigned. This shows as EMPTY or FAILED in source health; the M4 owner digest will report it.
- SPIRIT's JSON API is undocumented and may change without notice.

## Planned improvements

- First real run on the server after the owner's approval.
- M2–M4 as above.
- More funders, each added as a database row with a sanitised saved page and test expectations.

[← Back to portfolio](../../README.md)
