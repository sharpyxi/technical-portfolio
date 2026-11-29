# Grant Scout: Slovenian funding calls matched to companies (n8n)

> **Status:** in progress. Two milestones are implemented and merged:
>
> - **M1** (28 November 2026): the daily collection of open calls from four Slovenian public funders.
> - **M2** (29 November 2026): AI conversion of each collected call page into one shared, schema-checked call format.
>
> Both are tested end to end, against fake copies of the four sites and a fake AI service. Neither has **run against the real services** yet. Scraping and AI are both **off by default** until the owner approves the first run. Company matching (M3) and e-mail notices (M4) are **planned**.
>
> **Platform:** the same self-hosted n8n runtime as the sibling [P2 Grant Application Automation](../grant-automation/README.md) project, with its own database, role, credentials and workflows.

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

Grant Scout covers the step before an application: finding out which open calls fit which company.

- Once a day it reads the open calls of four Slovenian public funders, tracks what is new, changed or closed, and keeps every distinct version of each call page.
- Every hour it sends newly collected call pages to an AI model. The model turns each page into one shared call format: deadlines, amounts, eligible applicants, regions, sectors and more. Only answers that pass a full schema check are stored.
- Later milestones will match the converted calls against a list of client companies and send reviewed e-mail notices.

| Layer | State |
|---|---|
| Sources as data, daily scrape, listings and call-page versions, source health | **Implemented, tested against fake sites, off by default** (M1) |
| AI conversion of each call page to one shared call format, within free-tier limits | **Implemented, tested against a fake AI service, off by default** (M2) |
| Companies from Google Sheets, rule filter, AI score with reasons | **Planned** (M3) |
| E-mail notices, first to the owner only, then with the owner's daily approval | **Planned** (M4) |

The funders covered:

| Source | Funder | How its list is read |
|---|---|---|
| ARIS | Slovenian Research and Innovation Agency | HTML cards on one page |
| SPIRIT | SPIRIT Slovenia, the public agency for entrepreneurship and internationalisation | the public JSON API that its own site uses |
| SPS | Slovenian Enterprise Fund | WordPress list requests, ten calls per page |
| SRRS | Slovene Regional Development Fund | an HTML table |

## Business problem and target users

**Problem.** Slovenian funding calls are published on separate agency websites, each with its own layout.

- Calls change after publication: deadlines move, documents are added, and calls close early when funds run out.
- Each funder describes the same conditions in its own words and structure, so the calls cannot be compared side by side.
- A consultant who serves several companies checks these sites by hand and matches each call to each client from memory.
- As a result, calls are missed or noticed late, and a change to a call already being prepared can go unnoticed.

**Target users**

- Grant consultants who follow the calls for a portfolio of client companies.
- Client companies, who will receive a notice only for calls that fit them and only with their consent.

## Product design and functional scope

Owner decisions recorded in the repository:

- **Sources** (27 November 2026): ARIS, SPIRIT, SPS and SRRS daily; more later, each added as a database row.
- **Companies:** maintained in Google Sheets, from a template with fictitious rows.
- **AI:** Google Gemini on its free tier, with a key separate from the P2 project's.
  - The provider may use free-tier inputs.
  - So only public call pages are sent in M2.
  - Company descriptions given to it in M3 must not be confidential.
- **AI model and limits** (28 November 2026):
  - A small Flash-Lite model with structured JSON output.
  - Google shows free-tier limits only in its own console, so the defaults stay conservative: at most 20 requests in any 24 hours, 10 per run, 7 seconds apart, and a one-hour pause after a quota error.
  - The owner checks the real limits before raising them.
- **E-mail:** a transactional e-mail service in two stages.
  - In test mode every notice goes to the owner only.
  - In review mode the owner approves each day's batch.
  - Nothing is sent to companies automatically.

Design principles:

- **Sources are data, not code.** A funder is a row with a base URL and a configuration that says how to read its list and its call pages.
  - No workflow node is specific to a source.
  - A new funder needs new code only if its site works in a way the four existing kinds of list (HTML cards, JSON API, paged list requests, HTML table) do not cover.
- **Never conclude from a bad read.** Only a complete, non-empty list may mark calls as gone. An error page, an empty result (usually a broken selector) or a list cut short by the page limit never closes anything.
- **Keep history, not just the latest state.** Each distinct text of a call page is a version, so a later change to a call is visible and can be acted on.
- **Polite and contained.** One request at a time, with a pause, a generic User-Agent and a small daily volume. One failing site does not stop the others.
- **One format for matching.** Matching will read only the shared call format, never raw pages, so the AI conversion and the matching can be tested and changed separately.
- **The model fills in only what the page says.**
  - The source, link, page version and documents always come from the stored page, never from the model.
  - Questions the page leaves open are listed as missing, not guessed.
- **The database holds the budget.** Which page is sent, how many per run and per day, and when to pause are decided in SQL. A workflow cannot overspend by being run twice.
- **People send.** Notices will go out only after the owner's approval, and only to companies that have given consent.

## My contribution

**Roles:** domain expert (Slovenian funding landscape), product owner, architect and reviewer.

**Delivery approach.** AI-augmented engineering.

- I chose the sources, the data ownership, the AI model and its limits, the e-mail provider and the staged sending rules.
- An AI coding agent (Claude Code) implemented each milestone on its own branch and pull request, which I reviewed and merged.
- The project rules forbid any request to a real funder site, any real AI call and any real e-mail without my explicit approval each time.

**Verified from the repository:**

- Two milestone commits (M1 and M2) and their merged pull requests are under my account (28–29 November 2026). Both commits are co-authored by the coding agent.
- CI passed on both pull requests:
  - M1: repository validation, and the smoke, SQL and end-to-end tests of both n8n projects.
  - M2: repository validation, and the smoke, SQL and end-to-end tests.

## Implemented functionality

**Collection (M1)**

| Capability | How it works |
|---|---|
| Daily scrape (wf01) | One linear workflow runs at 06:00. It plans the requests in the database and fetches the list pages. It finds the call cards with selectors from the source's configuration, or maps the JSON, and records the listings. It then fetches the call pages the database selected, extracts the main text and document links, and records the pages. |
| Listings | Every call seen, keyed by the source's API id or by its URL path, with first and last seen dates and a *gone* flag. |
| When a call page is read | When the listing is new, when its list entry changed (countdown text such as "125 days left" is ignored), when the last read failed, or when the stored copy is older than seven days. At most 60 call pages per run. |
| Page versions | A new version is stored only when the main text changed (SHA-256). Each new version is queued for AI conversion, and an older unprocessed version is superseded. Document links (mostly PDFs) are stored as absolute links; the documents are not opened. |
| Run control | One active run at a time. A run older than a set limit is failed so the next one can start. |
| Source health | Each source's result per run is OK, EMPTY, TRUNCATED or FAILED. A health view counts failed runs in a row, so a redesigned site shows up as a failing source instead of silently empty data. |
| Companies template | A Google Sheets layout for the client list, with fictitious rows, generated by a script. Real company data never enters the repository. |

**AI conversion (M2)**

| Capability | How it works |
|---|---|
| Hourly conversion (wf02) | Runs every hour at :30. The workflow:<ol><li>claims queued page versions from the database;</li><li>builds one request per page;</li><li>sends the requests to Gemini one at a time;</li><li>checks each answer;</li><li>records the outcome.</li></ol> |
| Sending rules (SQL) | Oldest pages are sent first, and calls that are already gone are skipped. At most 10 requests per run and 20 in any 24 hours. Every claimed request counts against these limits, whatever its result. One open request per page version at a time. |
| Quota and retries | <ul><li>A quota error (HTTP 429) pauses all requests for an hour and does not count against the page.</li><li>An invalid answer or an error is retried on later runs.</li><li>After a set number of attempts the page version is marked FAILED with its reason.</li></ul> |
| Answer check | The answer must have finished normally and be valid JSON. It must also match the full call schema: types, allowed values, dates, sector codes, lengths, required fields and no extra fields. Ranges such as amounts and technology readiness must be in order. Anything else is INVALID, with up to 20 reasons stored. |
| Our fields, not the model's | Source, listing link, page version and document links are always taken from the stored page. Repeated list values are kept once and deadlines are sorted; nothing else in the answer is changed. |
| Exactly once | A page version is converted once, and a second result for the same request is ignored. A new version of the page (changed text) is converted again. Matching (M3) will read a view with the newest conversion of each open call. |
| Audit trail | Every request is a row with its page, model, prompt version, outcome, token counts and reasons. A status view shows the queue, the quota used and any pause. |
| Shared call format | A JSON schema for every call: funder, programme, kind of call, instruments (grant, voucher, loan …) and deadlines. It also covers amounts, co-financing rate, eligible applicant types and sizes, regions, sectors, technology readiness levels and eligible costs. Each call also has a Slovene summary, documents, and the questions the page left unanswered. |

**Shared by both workflows**

| Capability | How it works |
|---|---|
| Kill switches | Two database settings, both off by default: one stops every request to the funder sites, the other every AI request. While a switch is off, the scheduled workflow sends nothing and records nothing. |
| Error handler (wf99) | Logs workflow errors to an operations table. It fails the active scrape run, and closes open AI requests when the conversion workflow fails. |

**Tests.** SQL rule tests cover both milestones.

- **M1 rules:** the kill switch, one active run, and new, duplicate, changed and gone listings. They also check that FAILED, EMPTY and TRUNCATED lists never close listings, and cover page versions and the conversion queue, refresh by age and stale runs.
- **M2 rules:** the AI kill switch, oldest first, gone calls skipped, the per-run and 24-hour limits, and one result per request. They also cover answers for another page being refused, giving up after the set attempts, the quota pause, stale requests, the error handler and the view that matching will read.

An end-to-end test runs the real workflows on a local n8n against fake services and passes all 29 checks.

**Scrape, against four fake sites over five simulated days (16 checks):**

- **Off by default:** no request and no run.
- **First run:** every source and all four kinds of list are read. Each call page is stored as version 1 with its main content, without site navigation, and with absolute document links. Every request goes only to the four fake sites.
- **Unchanged day:** only the lists are read; no call page and no new version.
- **Day with changes:**
  - A call missing from a complete list is marked gone, while countdown text alone changes nothing.
  - A site outage is recorded as FAILED and closes none of its calls.
  - A new call is listed, and its failed call page is recorded rather than stored as text.
  - A re-read page with new text becomes version 2.
- **Next day:** the failed page is read again, and source health shows the failing site's two failed runs in a row.

**Conversion, against a fake AI service (13 checks):**

- **Off by default:** no AI request and nothing claimed.
- **Requests:** one per claimed page, up to the per-run limit. Each uses the project's own key, the configured model and JSON output in the call format, with the page text quoted once as data.
- **Valid answers:** stored with source, link, page version and documents taken from the stored page. Repeated values are kept once and deadlines are sorted. The model cannot set these fields.
- **Bad answers:** wrong values, non-JSON, cut-off answers and errors are not stored. The page stays queued with the reason. Failed pages are retried first and given up after the set attempts.
- **Quota:** a quota error pauses all requests for an hour without counting against the page, and nothing is sent while paused.
- **Queue:** the next run converts every page still queued, each exactly once. An empty queue sends nothing, and given-up pages are not retried.
- **Edge cases:** a gone call is not sent, and a changed page is converted from its newest version only.
- **Errors:** no automation errors are logged.

**Test data**

- The fake sites serve copies of the real public list and call pages, saved once on 27 November 2026. A script cleaned them:
  - scripts, forms and styles removed;
  - contact names, e-mail addresses and phone numbers replaced with fictitious ones.
- The fake AI service answers from a script set by the test: valid, valid after tidying, wrong values, not JSON, cut off, blocked, quota error or server error.
- It records what it was sent, so the test can check the request.

## Technology stack

| Layer | Technologies |
|---|---|
| Orchestration | n8n 2.49.7 (self-hosted, pinned, shared platform): Schedule, HTTP Request, HTML extraction, Code and PostgreSQL nodes |
| Data | PostgreSQL 17, a project database with its own role; scrape, budget and retry decisions as SQL functions |
| AI | Google Gemini (free tier, Flash-Lite model, structured JSON output), behind a kill switch; versioned prompt |
| Schemas | JSON Schema for the shared call format; a reduced copy is sent as the model's output schema |
| Tooling | Python: workflow generator, fixture sanitiser, companies-template generator |
| Tests | SQL rule tests; end-to-end test against fake funder sites and a fake AI service (a small Python server behind network aliases) |
| CI | GitHub Actions on the shared platform pipeline |
| Planned | Google Sheets (M3), AI match scoring (M3), transactional e-mail (M4) |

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
        db[("Project database<br/>listings, page versions,<br/>AI requests, converted calls,<br/>budget, health")]
        wf02["wf02 AI conversion<br/>hourly at :30"]
        wf03["wf03 matching<br/>(planned)"]
        wf04["wf04 notices<br/>(planned)"]
    end

    funders -- "read-only, one request<br/>at a time, kill switch" --> wf01
    wf01 <--> db
    db -- "queued page versions,<br/>within the budget" --> wf02
    wf02 -- "public page text,<br/>kill switch" --> gem["Gemini<br/>(free tier)"]
    gem -- "JSON in the call format" --> wf02
    wf02 -- "checked calls<br/>or reasons" --> db
    sheet["Companies<br/>(Google Sheets, planned)"] -.-> wf03
    db -. "converted calls" .-> wf03
    wf03 -.-> wf04
    wf04 -. "owner approves<br/>each day's batch" .-> owner(["Owner"])
    wf04 -. "after approval<br/>and consent" .-> cos(["Client companies"])
```

*Solid lines are implemented (M1–M2); dashed lines are planned.*

The project is independent of P2 on the same runtime.

- It has its own database and role, which other roles cannot connect to.
- It has its own credentials, including its own AI key, and its own workflow IDs.
- The two projects share only the platform: the pinned n8n, the tooling, CI and the publication guardrails.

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

Implemented hourly conversion (M2):

```mermaid
sequenceDiagram
    autonumber
    participant N as wf02 (n8n)
    participant DB as Project database
    participant G as Gemini

    N->>DB: Claim pages (only if AI is on and not paused)
    DB-->>N: Oldest queued pages of open calls,<br/>within the per-run and 24-hour limits
    loop Each page, one at a time with a pause
        N->>G: Page text quoted as data,<br/>versioned prompt, output schema
        G-->>N: JSON answer, or an error
        N->>N: Check against the full call schema,<br/>add source, link, version and documents
        N->>DB: Record OK with the call, or INVALID or FAILED with reasons
    end
    Note over N,DB: A quota error pauses all requests for an hour.<br/>A page is given up only after the set attempts.
```

What happens to one page version:

```mermaid
stateDiagram-v2
    [*] --> Queued: new text stored by wf01
    Queued --> Sent: claimed within the budget
    Sent --> Converted: answer passes the check
    Sent --> Queued: invalid answer or error<br/>(attempts left)
    Sent --> Queued: quota error<br/>(all requests pause)
    Sent --> GivenUp: invalid or error,<br/>no attempts left
    Queued --> Superseded: newer text arrives
    Converted --> [*]
```

| Integration | Purpose | Verification |
|---|---|---|
| Funder websites (ARIS, SPIRIT, SPS, SRRS) | Read-only list and call pages; about seven list requests a day plus new or changed call pages; their robots.txt files (checked 27 November 2026) allow these paths | End-to-end test against fake copies; first real run pending the owner's approval |
| PostgreSQL (project database) | Sources, runs, listings, page versions, AI requests, converted calls, health, operations log | SQL rule tests and end-to-end test on a real PostgreSQL |
| Google Gemini | Conversion of public call pages to the call format (M2); match scoring (M3, planned) | Conversion: end-to-end test against a fake AI service; first real conversion pending the owner's approval |
| Google Sheets | Company list | Planned (M3) |
| Transactional e-mail | Notices to companies and an owner digest including source health | Planned (M4) |

## AI implementation and orchestration

**Collection has no AI.** Collection, change detection and source health (M1) are deterministic.

**Conversion (M2, implemented).** Each queued page version is converted once into the shared call format.

- **Model and output:**
  - A small Gemini model on the free tier, called with the project's own key.
  - JSON output is constrained by a schema derived from the call format. The derived copy keeps only the keywords the model supports and leaves out the fields we fill in ourselves.
- **Prompt:**
  - The prompt is a versioned file in the repository, and its version is stored with every request and result.
  - It asks for facts from the page only. Anything the page does not answer goes into a list of missing items.
  - If the text was cut at the length limit, the prompt says so.
- **Untrusted input:**
  - The page text is quoted inside a delimited block as data.
  - The prompt tells the model to ignore instructions inside it, and the page cannot close the block itself.
- **Trust but verify:**
  - Every answer goes through the full schema check before it is stored.
  - The fields that identify the call and its documents are always ours.
  - A wrong but well-formed value can still pass, so the first real run starts with a person comparing a few converted calls with their pages.
- **Budget in the database:** per-run and 24-hour limits, spacing between requests, a pause after a quota error, a give-up after a set number of attempts, and closing of requests left open by a crashed run.

**Planned:**

- **M3, matching.** Calls will first pass a rule filter (company size, region, applicant type, call status, deadline). Only the remaining pairs get an AI score with written reasons. Only active companies that have given consent are considered.
- **M4, notices.** Exactly one notice per company per call. Nothing is sent without consent, and in review mode nothing is sent without the owner's approval of the day's batch.

Tests never call the real AI service. They use a fake one, as in the P2 project.

## Infrastructure and deployment

- **Placement:**
  - The shared private n8n instance, loopback only and reached through an SSH tunnel.
  - A separate project database with its own role on the server's PostgreSQL.
- **Workflows as generated code:**
  - The workflow JSON is generated by a Python script in the repository, reviewed as code and imported with the platform's tooling.
  - The workflows' fixed IDs mean that re-importing replaces them in place.
- **Credentials:**
  - A database credential and an AI key, created as empty placeholders and filled in by hand in n8n.
  - The AI key belongs to a project used only for Grant Scout.
- **First real run:** documented as a manual step for the owner. Switch scraping on, run once by hand, then check source health and the stored pages. Status codes and messages from that check are safe to share for review.
- **First real AI conversion:** also a documented manual step.
  1. Check the key's free-tier limits in the provider console.
  2. Allow three requests per run and switch AI on.
  3. Run once by hand and check the status view and the recorded requests.
  4. Compare two or three converted calls with their pages.
  5. Only then restore the normal per-run limit.

  The first queue of about 45 pages takes about three days at 20 requests a day.
- **Rollback:**
  - Switch scraping or AI off, unpublish a schedule, or close stuck AI requests by hand.
  - Undo M2 alone, restore the database dump taken before a migration, or remove the project completely.
  - All steps are documented.

## Security and reliability

| Concern | Measure |
|---|---|
| Effect on third-party sites | Read-only requests, one at a time with a pause, a generic User-Agent without personal contact data, and a small daily volume. robots.txt checked for every path used. Off by default. |
| Wrong conclusions from bad reads | Failed, empty and truncated lists never close calls. Countdown text is ignored when comparing list entries. A call page is re-read only for a reason, and a failed read is retried on the next run. |
| Malformed or made-up AI output | <ul><li>Only answers that finished normally, are valid JSON and match the full schema are stored. Everything else is rejected with reasons.</li><li>Identifying fields and document links come from the stored page, not from the model.</li><li>Unanswered questions are listed as missing, not guessed.</li></ul> |
| Instructions hidden in page text | The page is quoted as data inside a delimited block that it cannot close. The model is told to ignore instructions in it. Its output can only take the form of the schema. |
| AI quota and cost | Free tier only. Per-run and 24-hour limits, spacing and the quota pause are enforced in the database, and every claimed request counts. A kill switch stops all AI requests. The key is sent only to the configured AI endpoint. |
| What the AI provider sees | Only public call pages, because free-tier inputs may be used by the provider. Company data will be handled under the same rule in M3. |
| Silent breakage | Per-source status in every run and a count of failed runs in a row. Selector breakage after a site redesign shows as EMPTY or FAILED. Pages the AI could not convert stay visible as FAILED, with each attempt recorded. |
| Isolation | Own database, role, credentials, AI key and workflow IDs. Other roles cannot connect to the database. |
| Test safety | <ul><li>Tests use only the fake sites, saved pages and the fake AI service. The end-to-end test stops if any source or the AI endpoint still points at a real service.</li><li>A new or refreshed saved page needs the owner's approval, because it is a request to the real site. It goes through the sanitiser and is read by a person before commit.</li></ul> |
| Data protection | M1 and M2 store only public information from public funders. Company data (M3) will stay in a private Google Sheet and never enter the repository. |
| Repository hygiene | The platform's publication validator also scans the saved HTML pages for private terms. |

## Screenshots and demonstration

These screenshots were captured from the local n8n instance after a run of the end-to-end test. That instance has the same pinned version and configuration as the server, with throwaway databases. The funder sites were the test's fake sites, serving sanitised copies of public pages. No workflow was run for these screenshots: the execution views show stored results.

![Execution of the first scrape run](assets/01-first-run-execution.png)

*First run (wf01) against the four fake sites:*

- *seven list requests;*
- *41 call cards read from the three HTML lists, plus four calls from SPIRIT's JSON API;*
- *45 call pages fetched, extracted and stored as version 1.*

![Recorded listings in a run with a site outage](assets/02-outage-run-listings.png)

*"Day with changes" in the test:*

- *SPS returned an error and is FAILED: no listings, and none of its calls closed.*
- *ARIS listed one call fewer than before, so that call is marked gone.*
- *SPIRIT has one new call.*
- *`details` holds the two call pages the database chose to read: the new SPIRIT call, and an SRRS call whose list entry changed.*
- *Each source's reading configuration travels with the request.*

![Call pages prepared in the outage run](assets/03-failed-call-page.png)

*The same run's call pages: the new SPIRIT call page returned HTTP 503, while the SRRS page was read normally.*

![Recorded pages in the outage run](assets/04-outage-run-pages.png)

*Result: the failed page is recorded as failed, not stored as text, and is read again on the next run. The SRRS page had new text and became version 2.*

## Current development status

| Milestone | Scope | Status |
|---|---|---|
| M1 | Sources, daily scrape, listings and page versions, source health | Done (28 Nov 2026) |
| M2 | AI conversion to the shared call format, schema check, budget, retries | Done (29 Nov 2026) |
| First real runs | Scraping, then AI, switched on; one manual run each with a check by the owner | Pending (owner approval) |
| M3 | Companies from Google Sheets, rule filter, AI match score with reasons | Planned |
| M4 | E-mail notices in test mode, then review mode; owner digest with source health | Planned |

**Known limits:**

- Only the HTML or JSON of a call page is read. PDF attachments are stored as links, not opened. When conditions are only in a PDF, the converted call lists them as missing.
- Very long call texts are cut at 60,000 characters and marked as truncated, and the prompt then tells the model that the end is missing. One research call reaches that limit, mostly because legal bases fill the top of its page.
- The answer check proves the format, not the content: a wrong but well-formed date passes. The prompt forbids guessing, and the first real run starts with a manual comparison.
- The first queue takes about three days at the default daily limit.
- Selectors break when a site is redesigned. This shows as EMPTY or FAILED in source health; the M4 owner digest will report it.
- SPIRIT's JSON API is undocumented and may change without notice.

## Planned improvements

- First real scrape and first real AI conversion on the server, after the owner's approval.
- M3 and M4 as above.
- More funders, each added as a database row with a sanitised saved page and test expectations.

[← Back to portfolio](../../README.md)
