# Nov Taxman – Architecture

## 1. High-Level Overview

Nov Taxman is a **monorepo** with a **TypeScript backend** and a **React TypeScript frontend**, sharing types where it makes sense.

- **Backend**: Node.js + Express (or similar) + TypeScript, with SQLite as the DB.
- **Frontend**: React + TypeScript + Vite + Tailwind CSS (or similar utility CSS).
- **Storage**: SQLite file (e.g. `data/taxman.db`) with migrations.
- **Tests**:
  - Unit & integration tests via Jest/Vitest on backend.
  - Component tests via Jest/RTL on frontend.
  - Optional Playwright end-to-end tests later.

The architecture is deliberately **simple and layered** to keep it easy to maintain.

## 2. Repository Structure

```text
nov-taxman/
  backend/
    src/
      app.ts
      server.ts
      config/
      db/
        migrations/
        seed/
      modules/
        company/
        client/
        invoice/
        expense/
        reporting/
        auth/          # very minimal / local-only if needed
      shared/
        types/
        utils/
    tests/
    package.json
    tsconfig.json

  frontend/
    src/
      main.tsx
      app/
      features/
        company/
        client/
        invoice/
        expense/
        reporting/
      components/
      lib/
      styles/
    tests/
    vite.config.ts
    package.json
    tsconfig.json

  docs/
    vision.md
    architecture.md
    backlog.md
    coding-standards.md
    test-strategy.md
    agent-protocol.md
    runbook.md

  scripts/
    dev.sh
    test.sh
    migrate.sh
    seed.sh

  package.json        # optional root scripts
  README.md
```

## 3. Backend Layering

### 3.1 Modules

Each domain area is a **module**:

- `company`: manage entities (PTY LTD, etc.), tax settings, FY, BAS periods.
- `client`: manage clients, contact details, contract terms.
- `invoice`: manage invoices, lines, tax calculation, status.
- `expense`: manage expenses, categories, GST handling.
- `reporting`: generate BAS summaries, P&L, and simple PAYG estimates.

Each module follows this pattern (internally):

```text
modules/<moduleName>/
  controller.ts  # Express route handlers (HTTP-level)
  service.ts     # Business logic
  repository.ts  # DB access (queries, persistence)
  types.ts       # Domain-specific types
  validators.ts  # Request validation (zod/yup/etc.)
```

### 3.2 API Style

- RESTful JSON API.
- Example endpoints:
  - `GET /api/health`
  - `GET /api/companies`
  - `POST /api/companies`
  - `GET /api/clients`
  - `POST /api/invoices`
  - `POST /api/invoices/:id/mark-paid`
  - `GET /api/reports/bas?companyId=&quarter=`
  - `GET /api/reports/pnl?companyId=&fy=`

### 3.3 Database

- **SQLite** with migrations:
  - Tables:
    - `companies`
    - `clients`
    - `invoices`
    - `invoice_lines`
    - `expenses`
    - `tax_rates` (for GST, etc.)
    - `payments` (optional, for later expansion)
  - Migrations live in `backend/src/db/migrations`.

- Repository layer abstracts raw SQL/ORM (Drizzle/Knex/Prisma – can be swapped later).

## 4. Frontend Architecture

### 4.1 Routing & Layout

- Basic layout:
  - Sidebar: navigation (Dashboard, Invoices, Expenses, Reports, Settings).
  - Main content: pages per feature.

- Routes:
  - `/` – Dashboard (high-level overview)
  - `/companies` – list & edit companies
  - `/clients` – list & edit clients
  - `/invoices` – list, filter, create, edit
  - `/expenses` – list, filter, create
  - `/reports/bas` – simple BAS view
  - `/reports/pnl` – P&L view

### 4.2 Feature Folders

Each feature folder under `frontend/src/features` contains:

- `pages/` – page components
- `components/` – feature-specific UI
- `hooks/` – data fetching hooks
- `types.ts` – feature-specific types

Example:

```text
frontend/src/features/invoice/
  pages/
    InvoiceListPage.tsx
    InvoiceEditPage.tsx
  components/
    InvoiceForm.tsx
    InvoiceStatusBadge.tsx
  hooks/
    useInvoices.ts
    useInvoiceForm.ts
  types.ts
```

### 4.3 Data Access

- Simple fetch layer (e.g. `frontend/src/lib/api.ts`) that talks to the backend.
- Later: can add react-query or similar; MVP can be simple custom hooks.

## 5. Cross-Cutting Concerns

### 5.1 Error Handling

- Backend:
  - Central error middleware that returns structured JSON errors.
  - Validation errors return 400 with field messages.
- Frontend:
  - Notification/toast system for errors/success.
  - Clear error boundaries for pages.

### 5.2 Logging

- Backend logs:
  - Startup logs
  - API endpoint access + errors
- Frontend:
  - Minimal console logs in dev only.

### 5.3 Configuration

- `.env` or config for:
  - DB location
  - Port
  - Logging level
- Defaults are safe for local dev.

## 6. Evolution & Extension

The architecture is intentionally simple but can evolve to:

- Switch SQLite → Postgres by swapping DB config.
- Add simple user auth if required.
- Add bank statement importers and OFX/CSV processing (new module).
- Add richer reporting (forecasting, PSI scenarios).
