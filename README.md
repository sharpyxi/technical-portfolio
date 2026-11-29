# Anže Osterveršnik Črešnar | Technical Portfolio

**Software Development · AI & Automation · Systems Integration · Business Consulting**

I am a software developer and founder of [ApusCode](https://apuscode.com/). I build:

- web applications;
- AI-powered solutions;
- business process automation;
- system integrations;
- data-driven tools.

My work covers the full development lifecycle, from requirements analysis and software architecture to implementation, testing, cloud deployment and maintenance.

I also have experience in business consulting, business intelligence, product design and project management. This includes preparing national and international R&D project applications.

This combination lets me build software with a good understanding of the business processes, user needs and goals behind each solution.

This portfolio presents selected projects through technical case studies, architecture diagrams, application screenshots and practical examples.

## Selected projects

| Project | Description | Status |
|---|---|---|
| [TenderPilot](projects/tenderpilot/README.md) | AI-powered public procurement intelligence and document analysis | Working prototype, test deployment |
| [Lead Agent](projects/lead-agent/README.md) | AI-assisted lead discovery and business opportunity assessment | V1 deployed |
| [P2 Grant Application Automation](projects/grant-automation/README.md) | AI-assisted grant application preparation and document workflows | In development |
| [Grant Scout](projects/grant-scout/README.md) | Automated grant discovery, monitoring and company matching | In development |
| [Kassa Agent](projects/kassa-agent/README.md) | Automated retail revenue collection, analytics and reporting | Implemented and tested |

### TenderPilot

*AI-powered public procurement intelligence*

Python · FastAPI · Next.js · PostgreSQL · pgvector · Gemini · RAG

<a href="projects/tenderpilot/README.md"><img src="projects/tenderpilot/assets/08-eligibility-analysis.png" alt="TenderPilot detailed eligibility analysis with per-requirement evidence and dated steps" width="720"></a>

TenderPilot is a web application that collects public procurement notices and their documentation, analyses the content and matches opportunities against individual company profiles.

It uses retrieval-augmented generation (RAG), semantic search and structured AI analysis. This helps companies find relevant tenders and understand their requirements without reading every document by hand.

It keeps three questions apart:

- Is the opportunity relevant?
- Is the company eligible?
- Does the company decide to bid?

Detailed assessments refer back to the original tender documentation, so the results are easy to verify.

As team MAVengers, we built the first prototype during a 48-hour AI hackathon in November 2026 and won its public procurement challenge. The project is now being developed towards a market-ready product.

**Status:** working prototype, deployed to a test environment.

[View technical case study →](projects/tenderpilot/README.md)

### Lead Agent

*AI-assisted business development and opportunity discovery*

TypeScript · NestJS · PostgreSQL · Drizzle · Apify · LLM APIs · Google Sheets API

Lead Agent is a modular backend system that discovers potential customers, researches companies and evaluates business opportunities. It works in four steps:

1. It collects information from external data sources.
2. It consolidates company records.
3. It identifies relevant business signals.
4. It assesses potential leads against configurable ideal customer profiles.

The system combines conventional data processing and scoring rules with AI-assisted research and evaluation. Findings are linked to their sources, and spending limits keep the costs of external data services and AI models under control.

Because the architecture is modular, the same system can serve different companies, industries and business development goals without rebuilding the core application. The goal is to cut repetitive research and help businesses focus their sales and marketing on relevant opportunities.

**Status:** V1 implemented and deployed. Additional agents and outreach workflows are planned.

[View technical case study →](projects/lead-agent/README.md) (architecture and data-flow diagrams)

### P2 Grant Application Automation

*AI-assisted document preparation and workflow automation*

n8n · PostgreSQL · Gemini · Google Sheets · Google Docs · Google Drive · Docker

<a href="projects/grant-automation/README.md"><img src="projects/grant-automation/assets/05-action-core-execution.png" alt="n8n execution of the P2 task action core handling a section review request" width="720"></a>

This project automates the preparation of grant applications through structured workflows, document integrations and AI-assisted content generation.

- **Working interface:** a Google Sheets task board.
- **Coordination:** n8n runs document processing, information collection, drafting, reviews and approvals.
- **AI content:** based only on confirmed project information and supporting evidence.
- **Quality checks:** validation rules and approval steps keep the application sections consistent and reduce the risk of unsupported claims.
- **Change tracking:** when the information behind approved content changes, the affected sections are flagged for review again.

The design draws on my experience preparing national and international grant applications. In particular, it reflects how application requirements, evaluation criteria, project documentation and financial planning depend on each other.

**Status:** the core workflows for information collection, drafting, review and approval are implemented and tested against simulated services. Cross-checks between sections, export and the first run against the live services come next.

[View technical case study →](projects/grant-automation/README.md)

### Grant Scout

*Automated funding opportunity discovery and monitoring*

n8n · PostgreSQL · Web scraping · Gemini · JSON Schema · Python

<a href="projects/grant-scout/README.md"><img src="projects/grant-scout/assets/01-first-run-execution.png" alt="n8n execution of the Grant Scout daily scrape reading 45 call pages from four fake funder sites" width="720"></a>

Grant Scout automates the collection and monitoring of funding opportunities published by Slovenian public institutions: SPS, ARIS, SPIRIT and SRRS.

- It collects call information, stores historical versions and tracks changes to published opportunities.
- It monitors whether each source is available, so a temporary website failure never wrongly marks an opportunity as closed.
- AI converts each collected call into one structured format: deadlines, funding amounts, eligible applicants, regions and sectors. The result is checked against a schema before it is stored, so calls from different funders can be compared side by side.

The next step is matching calls against company profiles and sending reviewed e-mail notifications. The goal is to reduce manual monitoring of funding websites and help companies and consultants spot relevant opportunities earlier.

**Status:** collection, version tracking, source monitoring and AI conversion are implemented and tested against simulated funding websites and AI services. Company matching and e-mail notifications are planned.

[View technical case study →](projects/grant-scout/README.md)

### Kassa Agent

*Automated retail revenue monitoring and reporting*

Python · Selenium · Google Sheets API · Telegram Bot API · Claude · GitHub Actions

Kassa Agent automates the daily collection of revenue data from a point-of-sale reporting portal for a small retail chain. Every day it:

- retrieves the revenue for each shop;
- keeps the history in Google Sheets;
- sends the business owner a performance summary on Telegram.

Each shop's revenue is compared with its own history: the same weekday in previous weeks, recent averages and the month to date. Missing records and unusual results are flagged, and running the workflow again never creates duplicate entries.

All financial calculations are done in code. An optional AI commentary helps interpret the results but cannot change the figures. The result replaces repetitive manual reporting with a consistent, easy-to-read overview of business performance.

**Status:** implemented and tested, with automated daily scheduling prepared.

[View technical case study →](projects/kassa-agent/README.md) (architecture and a sample Telegram report)

## Engineering practices

I use AI-assisted development tools, including Claude Code, together with conventional software engineering practices. My development work rests on:

- clear requirements and architectural decisions;
- incremental delivery;
- automated testing;
- code review;
- CI/CD pipelines.

I pay particular attention to maintainability, data quality, security, operational reliability and AI usage costs. In AI-powered applications, I use conventional program logic for predictable calculations and rules. I use language models where interpretation, reasoning or document analysis adds value.

## Core competencies

| Area | Focus |
|---|---|
| Software development | Web applications, backend services, application architecture, testing and deployment |
| Artificial intelligence | LLM integrations, RAG, semantic search, prompt engineering, structured outputs and AI agents |
| Automation | Workflow orchestration, scheduled processes, document automation and reporting |
| Systems integration | REST APIs, webhooks, external services and browser automation |
| Data engineering | Data modelling, relational databases, data extraction, validation and processing |
| Cloud & DevOps | Linux, Docker, cloud infrastructure, Git, automated testing and CI/CD |
| Product design | Requirements analysis, functional specifications, MVP definition, UX and development priorities |
| Project management | Agile and hybrid approaches, milestone planning, risk management and stakeholder coordination |
| Business consulting | Business analysis, strategy, financial planning, business models and grant consulting |
| Business intelligence | KPI design, financial and operational analytics, reporting and decision support |

## Technologies

| Category | Technologies |
|---|---|
| Programming | Python, TypeScript, JavaScript, SQL |
| Backend | FastAPI, NestJS, SQLAlchemy, Drizzle ORM, Pydantic, Zod |
| Frontend | React, Next.js |
| Databases & storage | PostgreSQL, pgvector, S3-compatible object storage |
| AI & LLM | Google Gemini, OpenAI, Anthropic Claude, embeddings, structured outputs |
| Automation | n8n, Apify, Selenium |
| Integrations | REST APIs, Google Workspace APIs, Telegram Bot API, e-mail services |
| Cloud & infrastructure | Linux servers, Docker, Docker Compose, Caddy |
| DevOps & testing | Git, GitHub Actions, CI/CD, pytest, Jest, ESLint |

## About this portfolio

This repository contains technical documentation and selected demonstration materials. The underlying source repositories are private.

- **Screenshots** were captured from running development environments with demonstration or sanitised data. None of them is generated or reconstructed.
- **Architecture diagrams** show the implemented systems. Planned functionality is marked separately.

Live demonstrations, technical walkthroughs and access to selected parts of the implementation can be arranged on request.

## Contact

**Anže Osterveršnik Črešnar**

- LinkedIn: [linkedin.com/in/anzeoc](https://www.linkedin.com/in/anzeoc)
- [ApusCode](https://apuscode.com/): software development and business automation

---

© 2026 Anže Osterveršnik Črešnar. All rights reserved. See [LICENSE](LICENSE).
