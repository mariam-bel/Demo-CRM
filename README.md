# CRM Core

> [Versión en español](README.es.md)

A white-label CRM for B2B companies whose sales reps sell in the field. It covers the whole cycle from
lead to invoice: customers, visit planning with daily routes on a map, quotes, orders and invoices
imported from the company's ERP, annual budget and sales tracking per rep, travel expenses, the team's
time tracking, and internal messaging in real time.

It started as a bespoke CRM for a laboratory equipment distributor, and was later turned into a
generic product. Branding, the ERP integration and the product classification rules are configuration,
and the interface runs in Spanish and English.

![A tour of the demo](screenshots/demo-tour.gif)

## Live demo

**<https://crm-core-demo-latest.onrender.com>**

| Sign in as | Email | Password |
|---|---|---|
| Administrator: the whole company, approvals, targets | `admin@demo.example.com` | `Demo-Pass-2026!` |
| Sales rep: Ana Martín, her customers and today's route | `comercial1@demo.example.com` | `Demo-Pass-2026!` |

- **The first load can take a minute or two.** The demo runs on a free server that sleeps when
  nobody is using it.
- The company and all its data are fictitious: feel free to create, edit and delete. The data resets
  every 6 hours.
- Accounts are shared and protected: their password, email and status cannot be changed, and emails
  are not actually sent.
- The language switch is in the header.

## Screenshots

| | |
|---|---|
| ![Day route](screenshots/day-route.png) **Day route.** A rep's visits on a map, with the suggested order and nearby customers. | ![Customers](screenshots/customers.png) **Customers.** Directory with tiers by revenue, divisions, contacts and Excel import/export. |
| ![Annual budget](screenshots/annual-budget.png) **Annual budget.** Units and average price per brand, split by sector. | ![Sales tracking](screenshots/sales-tracking.png) **Sales tracking.** Actual against target, per rep and month. |
| ![Expenses](screenshots/expenses.png) **Sales expenses.** Mileage, tolls and meals linked to visits, with approval. | ![Dark mode](screenshots/analytics-dark.png) **Dark mode.** Follows the system setting, or can be chosen per user. |

## Features

- **Sales:** leads with an approval step before they become customers, customer directory with
  contacts and departments, quotes and offer requests (a rep asks, an admin prices it), orders, proformas
  and invoices with PDF and email, credit notes.
- **Field work:** visit calendar, bulk visit planning by region, daily route on a map with suggested
  order, visit reports in PDF and Excel, travel expenses with receipts and approval.
- **Targets:** annual budget per brand and sector, monthly sales tracking per rep, quote tracking,
  analytics by rep, customer and period.
- **Catalog:** products with prices from several suppliers, stock, datasheets and documents,
  suppliers and distributor network.
- **Team:** time tracking (clock in/out and breaks), absences with approval, roles and per-user
  permissions.
- **Communication:** internal chat and alerts over WebSockets, notification preferences, help center
  with a user manual and support tickets, and an email service with templates, API keys and quotas.
- **Everywhere:** global search (Ctrl+K), Excel import with a duplicate-safe preview, dark mode,
  Spanish and English.

## How it is built

```mermaid
flowchart LR
    SPA["Angular SPA"] -->|"REST + JWT"| API["Django + DRF<br/>(Daphne, ASGI)"]
    SPA <-->|WebSockets| API
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis)]
    Worker["Celery worker + beat"] --> Redis
    Worker --> DB
    ERP["ERP Excel exports"] -.->|"import with preview"| API
```

| Layer | Technology |
|---|---|
| Frontend | Angular 22 (standalone components, signals), TypeScript, FullCalendar, Leaflet, Vitest |
| Backend | Python 3.13, Django 6, Django REST Framework, Simple JWT, Channels and Daphne, Unfold admin |
| Jobs | Celery (worker and beat), Redis as broker, cache and channel layer |
| Documents | WeasyPrint (PDF), openpyxl (Excel) |
| Data | PostgreSQL in production, SQLite for development and the demo |
| Delivery | Docker Compose with nginx in front, GitHub Actions |
| Quality | About 400 backend tests and 220 frontend unit tests; lint and frontend tests run in CI before every deploy |

Some decisions worth pointing out:

- **Multi-company by design.** Every record belongs to a company and every query is scoped to it.
  Within a company, reps only see the customers in their regions.
- **White-label.** Name, logos and support email come from settings. The SPA loads them from the API
  at startup, so one build serves any brand. The admin, emails and PDFs use the same settings.
- **The ERP is an adapter.** Orders, invoices and master data are imported from the ERP's Excel
  exports. The parts that differ between ERPs (column names, codes) live in an adapter class, selected
  by configuration.
- **Classification rules are presets.** Each product gets a concept and each customer a sector from
  a rule preset. Another business only needs its own preset.
- **Translation without a library.** The frontend uses the Spanish text as the key, plus a dictionary
  per language, a `| t` pipe and a `t()` function. A script lists the texts not yet translated. The
  backend uses Django's gettext and answers in the language of the request.
- **A demo that costs nothing.** The public demo is a single container (nginx, Daphne and SQLite, with
  no Redis or workers) on a free instance. It starts in about 40 seconds on a tenth of a CPU, reloads
  sample data with dates relative to today, and protects the shared accounts.

## Source code

The source code is private. If you are evaluating my work and would like to see it, get in touch and I
will give you access.

© All rights reserved.
