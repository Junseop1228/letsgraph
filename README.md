# letsGraph

A job-prep web app that starts from the role you want: it reads companies' public financial filings (DART), connects them to roles and live job postings, and helps you map your own experience onto them.

**2nd place (Silver), 2026 SeoulTech ITM IT Service Idea Contest** · Team of 2 · **Role: Lead (business model, core logic, UI/UX)**

[**Live demo →**](https://letsgraph-theta.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-App%20Router-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3FCF8E?logo=supabase&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-LLM-8E75B2?logo=googlegemini&logoColor=white)

## At a glance

| | |
|---|---|
| Timeline | Development started Nov 2, submitted Nov 18, final round with live demo Nov 23, 2026 |
| Result | 2nd place (Silver) after passing the document screening |
| Spec | Software requirements spec v1.0 — 25 functional and 25 non-functional requirements, 15 UML diagrams |
| Iterations | Prototype v0 → v1.3 |
| Status | Deployed on Vercel (Seoul region); collecting real users |

## Key decisions

- **Start from the role, not the industry.** The first prototype centered on an industry map. Team review showed that applicants think in roles first, so the core feature was replaced with a role-based prompt kit.
- **One success metric.** Success is defined as a north-star metric: the share of weekly users who complete the core action.
- **LLM parsing for messy inputs.** Both DART filings and user portfolios are parsed by an LLM into a common structure, so companies, roles and personal experience can be linked.
- **Commercial-use check on every data source.** The contest judged the business model, so every external API and dataset was chosen by its commercial-use terms.

## Architecture

```mermaid
flowchart LR
    U[User] --> W[Next.js app<br/>App Router]
    W --> DB[(Supabase<br/>Postgres + Auth)]
    W --> LLM[Gemini<br/>parsing & prompt kit]
    P[DART filings<br/>job postings] --> PIPE[Data pipeline] --> DB
    W --> PAY[Toss Payments<br/>test mode]
```

Feature specs live in [`specs/`](specs/) (account, billing, company, connection, data pipeline, explore, measurement, portfolio, posting, prompt kit, safety). Design tokens are defined in [`design/DESIGN.md`](design/DESIGN.md).

## My role

- Led the project and owned the business model, core logic, and UI/UX improvements.
- Wrote the requirements spec and drove the prototype iterations from v0 to v1.3.
- Presented the final round with a live demo.

## Run locally

```bash
npm install
npm run dev        # opens with demo data when no keys are set
npm run check      # lint → unit tests → build → types → browser tests
```

To run against real data, copy `.env.example` to `.env.local` and fill in the keys. Full setup, deployment and design-token instructions (Korean): [`docs/README.ko.md`](docs/README.ko.md).

## Tech stack

Next.js (App Router) · TypeScript · Supabase (Postgres, Auth) · shadcn/ui · Tailwind CSS v4 · Gemini via AI SDK · Toss Payments (test) · PostHog · Vitest · Playwright with accessibility checks · GitHub Actions CI · Vercel
