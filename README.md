# Dragos Ilie

## Senior Engineer | AI focused

12+ years of commercial experience building travel, commerce and content applications. I take frontend projects from initial architecture and reusable components through API integration, release and ongoing support. I also build across the stack: Market Atlas brings together my work on application architecture, serverless APIs, PostgreSQL, data integrations and deployment.

Based in Romania. Open to remote permanent and contract roles with EU and US teams.

I use Claude and GPT daily for implementation and code investigation, supported by code review, focused regression tests and browser checks.

## Featured project: Market Atlas

**[market-atlas.net](https://market-atlas.net/)** — independently designed and developed stock and cryptocurrency analytics application, under active development.

I own the product decisions, frontend, backend services, database design, external integrations and deployment.

- **Application and visualisation:** React, Next.js App Router and TypeScript, with D3 heatmaps, searchable watchlists, benchmarks, earnings calendars and candlestick charts using TradingView Lightweight Charts.
- **Accounts and data integrity:** Netlify Identity, authenticated serverless APIs and Neon PostgreSQL. User-scoped watchlists and preferences sync across devices, with SQL migrations and optimistic concurrency checks to reject conflicting updates.
- **Data pipelines:** market-data providers, SEC filings and news feeds, with request batching, pacing, caching and explicit timestamps, missing-data states and coverage information.
- **Background processing:** scheduled research scanners and signed workers, with database claims to prevent duplicate execution and market-session-aware scheduling.
- **Calculation logic:** separate modules for trend, volatility and historical scenario replay, with deterministic regression cases for costs, price gaps, missing data and signal-time inputs.
- **Quality and accessibility:** unit tests and Playwright browser coverage for account synchronisation, charts, mobile layouts and access controls; axe-core checks, keyboard-operable heatmaps, dialog focus management and an accessible chart-data alternative.

## Selected commercial work

Delivered with employer and client teams. My responsibilities are described below; most commercial source code is in private repositories.

| Project | My work |
| --- | --- |
| [Travel Department](https://www.traveldepartment.ie/) · [Outbounder](https://www.outbounder.ie/) · [Belfast Telegraph Travel](https://bt.traveldepartment.co.uk/) | Built the original React/Next.js frontend, then developed shared TypeScript components and brand themes across six applications. Extended holiday search, booking state and customer interfaces with backend teams. |
| [Matheson](https://www.matheson.com/) | Built the Next.js App Router frontend from initial setup, with headless WordPress, GraphQL, Algolia and reusable editorial templates. Resolved interaction issues across touch, keyboard and mouse input. |
| [Munster Bovine](https://www.munsterbovine.ie/) | Created the initial frontend prototype and template foundation; later improved the React catalogue with API-driven search, filters, pagination and remembered preferences. |
| [Merrion Gold](https://www.merriongold.ie/) | Built the Next.js storefront frontend and commerce interfaces with backend developers. Added a Recharts pricing dashboard with configurable views, refresh controls and export. |
| [Fine Software](https://www.finesoftware.eu/) | Built Vue.js/Laravel Blade purchasing, account and licensing interfaces. Worked on administration, invoices, transactional emails and a Next.js redesign, and contributed to the Laravel 10 to 12 upgrade. |
| [UCD](https://www.ucd.ie/) · [UCC](https://www.ucc.ie/) · University of Galway | Built styleguide foundations, reusable components and Terminalfour templates, including Open Day modules and student-story layouts. |
| Marine Institute | Developed WordPress/ACF components and editor controls, preserving existing content and addressing keyboard, focus and contrast findings. |

## Technical toolkit

- **Application:** React, Next.js, TypeScript, JavaScript, Vue.js, HTML, CSS/Sass, Tailwind.
- **Backend and data:** Node.js, Netlify Functions, PostgreSQL/Neon, SQL migrations, REST, GraphQL, PHP/Laravel.
- **Platforms and delivery:** WordPress/ACF, Terminalfour, Algolia, Netlify, AWS Amplify, Git.
- **Verification:** unit testing, Playwright, axe-core, responsive and cross-browser checks.

## Case studies and code

- [Travel Department / Outbounder](case-studies/travel-department.md) — shared UI, branding and mobile viewport debugging.
- [Munster Bovine](case-studies/munster-bovine.md) — API-driven catalogue search and profile-selection interfaces.
- **Fieldwork:** [Live demo](https://trotibal-fieldwork.netlify.app) · [Source](https://github.com/trotibal/short-demo). A React and TypeScript catalogue with fictional data, reusable components, SCSS and tests for filtering, sorting, pagination and keyboard interaction.
