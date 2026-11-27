# Kassa Agent: daily revenue reporting for a small retail chain

> **Status:** Version 2 (November 2026) is implemented and covered by 27 passing unit tests. The daily GitHub Actions schedule is in the repository but has **not run yet**. Version 2 rebuilds an earlier cron-run scraper from 2023.
> **Form:** scheduled command-line agent with no UI. Results arrive as a Telegram message; history is kept in a Google Sheet.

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

Kassa Agent tells the owner of a small retail chain, every morning, how each shop did the day before. On each run it:

- collects yesterday's revenue for every shop from the POS vendor's web reporting portal, using browser automation;
- stores the figures in a Google Sheet, which doubles as the history store. Re-runs never duplicate rows, and days missed by a failed run are filled in;
- compares every shop with its own baseline: the same weekday in previous weeks, the trailing average of open days, month-to-date against the same days of the previous month, and the best day in 90 days;
- sends the figures and highlights to Telegram, optionally with a short analyst note written by Claude;
- alerts the same chat when the run itself fails.

All figures are computed in code. The language model only receives the finished statistics and writes the interpretation, so it cannot change a number.

## Business problem and target users

**Problem.** The POS vendor's reporting portal has the daily figures, but behind a login and one location at a time. A figure alone does not say whether the day was good: Saturdays are busier, some shops close on Sundays, and a shop at the station has a different week from one in the old town. Answering "was yesterday normal?" means comparing against earlier weeks by hand. A slow drift in one shop, or a till that reported nothing, is easy to miss.

**Target users**

- Owners and managers of small multi-location retail businesses who want a short daily summary on their phone instead of a portal login.
- Other chains on the same POS portal: shop names are mapped through configuration, not code.

## Product design and functional scope

The design rests on five principles:

- **Numbers come from code, words from the model.** Every figure, percentage and status in the report is computed deterministically. AI is an optional layer of interpretation on top.
- **Each shop against its own normal.** Comparing with the same weekday handles weekly seasonality. The trailing average ignores closed days so that a closed Sunday does not drag the baseline down.
- **Silence is a signal.** A shop with no row for the day is reported as "no data" and zero revenue as "closed?". Neither is silently dropped.
- **Safe to re-run.** Rows are keyed by day and shop. Today's still-changing figures are never stored. Older days missing from the sheet are filled from the portal's multi-day view.
- **Optional parts stay optional.** Without an AI key the full numeric report is still sent. Dry-run and demo modes need no writes, and demo mode needs no credentials.

## My contribution

**Roles:** owner and reviewer of the rebuild; author of the 2023 predecessor.

**Delivery approach.** AI-augmented engineering: the November 2026 rebuild was carried out by an AI coding agent (Claude Code) under my direction and review.

**Verified from the repository:**

- The 2023 predecessor and the 2026 rebuild are both under my account; the rebuild commit is co-authored by the coding agent.
- Version 2 is about 1,000 lines of Python in 11 modules, plus unit tests and a CI workflow.
- The 27 unit tests pass (run for this portfolio on 27 November 2026).

## Implemented functionality

| Area | Delivered |
|---|---|
| Collection | Logs in to the POS reporting portal, opens the multi-day view and reads the daily revenue table for every location in the portal's location menu. Runs headless Chrome locally or on a remote Selenium Grid. |
| Parsing | European number and date formats. The portal omits the year, so dates are resolved safely across New Year. Raw shop names are mapped to short labels by configuration; unmapped names are kept and logged. |
| Storage | One Google Sheet (`Location`, `Date`, `Revenue`) as report and history. A header is written on first use. Appends are idempotent and fill gaps from missed runs. |
| Analysis | For each shop and for the total: same-weekday baseline (default 6 weeks), trailing open-day average (default 28 days), above / below / normal status at a threshold (default ±15 %), closed and missing detection, best day in 90 days, month-to-date against the previous month, strongest and weakest shop. |
| Reporting | Telegram message with status icons, highlights and the optional analyst note, to one or more chats. |
| Failure alerts | A failed run sends the error type and a short message to the same chat. |
| AI analyst note | Optional Claude commentary on the computed statistics (see [AI implementation](#ai-implementation-and-orchestration)). |
| Run modes | Daily run, a specific date, dry run, store without notifying, demo with synthetic data. |
| Scheduling | GitHub Actions workflow: unit tests, then the daily run; manual trigger with a date and a dry-run switch. Server cron is documented as an alternative. |

## Technology stack

| Layer | Technologies |
|---|---|
| Runtime | Python 3.10+ (CI on 3.12) |
| Browser automation | Selenium 4: local headless Chrome through Selenium Manager, or a remote Selenium Grid / standalone Chrome container |
| History store | Google Sheets API through gspread, service-account authentication with google-auth |
| Notifications | Telegram Bot API (HTML messages) |
| AI | Anthropic Python SDK; Claude Opus 5.5 at low effort by default (configurable) |
| Configuration | Environment variables, optional local env file (python-dotenv), typed immutable settings validated per run mode |
| Time zones | `zoneinfo` with tzdata, so "yesterday" is computed in the business's local time zone |
| Tests | pytest |
| Scheduling | GitHub Actions (cron and manual dispatch); server cron as an alternative |

## High-level architecture

```mermaid
flowchart LR
    sched["Scheduler<br/>GitHub Actions cron<br/>or server cron"] --> cli["Command-line entry<br/>daily, date, dry run, demo<br/>settings validated per mode"]
    cli --> agent["Orchestration<br/>collect, store,<br/>analyse, notify"]
    agent --> scr["Collector<br/>Selenium, headless<br/>Chrome or Grid"]
    scr --> portal["POS reporting portal<br/>(vendor web UI)"]
    agent <--> sheet["History store<br/>Google Sheet"]
    agent --> ins["Analytics<br/>pure functions, no I/O"]
    ins --> fmt["Report rendering<br/>Telegram HTML"]
    ins -.->|"optional:<br/>stats as JSON"| llm["Analyst note<br/>Claude"]
    llm -.-> fmt
    fmt --> tg["Telegram Bot API<br/>one or more chats"]
    agent -->|"on failure"| tg
```

The analytics module has no I/O, so every rule in it is unit-tested with plain data. Integrations sit in their own modules and are imported only by the run that needs them: demo mode loads neither the browser nor the Sheets client.

## Data flows and integrations

```mermaid
sequenceDiagram
    autonumber
    participant S as Scheduler
    participant A as Agent
    participant P as POS portal
    participant G as Google Sheet
    participant C as Claude (optional)
    participant T as Telegram

    S->>A: Daily run (report day = yesterday, local time)
    A->>P: Log in, open the multi-day view
    loop Each location in the portal menu
        A->>P: Select location
        P-->>A: Daily revenue rows
    end
    A->>A: Parse, map shop names, drop today's incomplete figures
    A->>G: Read history
    G-->>A: Existing rows
    A->>G: Append only new (day, shop) rows, including missed days
    A->>A: Baselines, statuses, month to date, highlights
    opt AI key configured
        A->>C: Computed statistics as JSON
        C-->>A: Two to four short bullet points
    end
    A->>T: Report message
    Note over A,T: On failure (except dry runs): alert to the same chat, non-zero exit code
```

How a shop's daily status is decided:

```mermaid
flowchart TD
    row{"Revenue row<br/>for the day?"} -->|"no"| missing["no data (flagged)"]
    row -->|"yes, zero"| closed["closed? (flagged)"]
    row -->|"yes, above zero"| wk{"Same-weekday<br/>comparison available?"}
    wk -->|"yes"| d1["Deviation from<br/>same weekday"]
    wk -->|"no"| tr{"Trailing open-day<br/>average available?"}
    tr -->|"yes"| d2["Deviation from<br/>trailing average"]
    tr -->|"no"| nb["no baseline yet"]
    d1 --> th{"Beyond threshold?<br/>(default 15 %)"}
    d2 --> th
    th -->|"above"| up["above normal"]
    th -->|"below"| down["below normal"]
    th -->|"within"| normal["normal"]
```

| Integration | Purpose | Covered by automated tests |
|---|---|---|
| POS reporting portal (web UI, browser automation) | Daily revenue per location | Parsing of the scraped values; the browser steps are not |
| Google Sheets API (service account) | History and report | Parsing of values read back (date serial numbers, formatted numbers) |
| Telegram Bot API | Daily report and failure alerts | Message rendering and HTML escaping; sending is not |
| Anthropic API | Optional analyst note | Not covered; any failure falls back to the numeric report |

## AI implementation and orchestration

AI is a **narrow, optional step after the analysis**, not an agent that decides anything.

- **One call per run.** The model receives the day's computed statistics as JSON and returns two to four short bullet points.
- **Numbers stay deterministic.** The instructions define every field and allow only numbers that appear in the input. The report's figures are rendered from the analytics, whatever the model replies.
- **Fails back to the numeric report.** API or connection errors, a refusal or an empty reply mean no note; the report still goes out. If the note would push the message past Telegram's 4,096-character limit, the note is dropped and the figures are kept.
- **Model output is untrusted text.** It is HTML-escaped before it goes into the message.
- **Configuration, not code.** Model and effort level are settings. A server-side fallback model handles safety refusals. Without an API key, or with the feature switched off, no call is made.
- **Minimal data.** Only aggregated daily figures per shop label go to the model: no personal data and no credentials.

## Infrastructure and deployment

- **No server required.** A GitHub Actions workflow runs daily at 06:15 UTC (07:15 CET / 08:15 CEST). It has two jobs: the unit tests, then the run, which starts only if the tests pass and has a 15-minute timeout. It uses the runner's own Chrome.
- **Manual trigger** with an optional report date and a dry-run switch.
- **Alternative:** cron on a Linux server, optionally with a standalone Chrome container for Selenium.
- **Configuration:** environment variables only. In CI they come from repository secrets; locally from a git-ignored env file. An example file with placeholders documents every setting.

## Security and reliability

| Concern | Measure |
|---|---|
| Secrets | Read only from environment variables or CI secrets; the local env file is git-ignored. The Telegram bot token and the Google service-account key are excluded from the settings' printed form, so they do not end up in logs. Telegram errors never log the request URL, which contains the bot token. |
| CI injection | Manual-trigger inputs reach the shell through environment variables, not by interpolation into the script. |
| Idempotency | Rows are keyed by day and shop, so re-runs are safe; missed days are filled in on the next run. |
| Data completeness | Today's incomplete figures are never stored. Missing shops and zero-revenue days are reported. Unmapped shop names are logged. |
| Failure visibility | Failures send a Telegram alert, which never masks the original error. Distinct exit codes for success, run failure and configuration errors let a scheduler tell them apart. |
| Configuration errors | Only the sections the chosen mode needs are required. An error names the variable that is missing or malformed. |
| Output safety | Shop names, notes and AI text are HTML-escaped (covered by a test). |
| Safe testing | Dry run (no writes, no messages), store-only mode, and demo mode with synthetic data that sends only with an explicit flag. |
| Quality gate | The scheduled run depends on the unit tests passing. |
| Robust collection | Explicit waits for page elements, and the location menu is re-read after each selection because the portal re-renders the page. |
| Business data | Revenue figures stay in the owner's own sheet and configured chats. Only aggregated figures go to the AI provider, and only when enabled. |

## Screenshots and demonstration

This project has **no graphical user interface**: its output is a Telegram message. Real reports contain the business's revenue and are **not shown here**.

Below is the actual output of the agent's demo mode for 26 November 2026, generated for this portfolio from the built-in synthetic data: four fictional shops, with one planted good day and one planted bad day. Telegram's bold markup has been removed for readability. There is no analyst note because no AI call was made.

```text
📊 Daily revenue · Thursday 26.11.2026

Total: 7.566,24 €
  ▲ +11% vs avg Thursday (6.790,67 €, last 6 wks)
  ▲ +12% vs 28-day avg (6.771,39 €)
Month to date: 172.429,58 €  ▲ +1% vs same days in October

🟢 CITY CENTER: 2.958,76 €  ▲ +47% vs avg Thursday
🔴 OLD TOWN: 545,06 €  ▼ -40% vs avg Thursday
⚪ SHOPPING MALL: 2.817,81 €  ▲ +11% vs avg Thursday
⚪ TRAIN STATION: 1.244,61 €  ▼ -7% vs avg Thursday

💡 Highlights
• CITY CENTER was 47% above a typical Thursday.
• OLD TOWN was 40% below a typical Thursday.
• Strongest: CITY CENTER (▲ +47%), weakest: OLD TOWN (▼ -40%).
```

Run modes (from the repository documentation):

```text
python -m kassa_agent                     daily run: collect, store, analyse, notify
python -m kassa_agent --date 2026-11-20   a specific day, if it is still in the portal's multi-day view
python -m kassa_agent --dry-run           collect and analyse; no sheet writes, no message; prints the report
python -m kassa_agent --no-notify         write to the sheet, skip Telegram
python -m kassa_agent --demo [--send]     synthetic data; --send also posts it to Telegram
```

## Current development status

| Area | Status |
|---|---|
| Collection, storage, analysis, Telegram report, failure alerts, optional AI note, run modes | Implemented (version 2, November 2026) |
| Unit tests: parsing, analytics, report formatting | 27 tests, passing |
| Automated tests for browser collection, Sheets writes and Telegram sending | Not automated |
| Daily schedule (GitHub Actions) | Workflow in the repository; not yet run |
| Version 1 (2023, cron-run scraper) | Replaced by version 2 |

## Planned improvements

No roadmap is recorded in the repository. The next steps follow from the current status:

- **Switch on the daily schedule** with production secrets and check the first reports against the portal's own figures.
- **Automated tests for the integration modules:** the collector against a saved copy of the portal page, and the Sheets and Telegram clients against fakes.

[← Back to portfolio](../../README.md)
