# Nov Taxman – Backlog

> Convention:  
> - `[M1]` – Milestone 1: Project skeleton & core domain  
> - `[M2]` – Milestone 2: Company & client management  
> - `[M3]` – Milestone 3: Invoicing  
> - `[M4]` – Milestone 4: Expenses & GST  
> - `[M5]` – Milestone 5: BAS & P&L reporting  
> - `[M6]` – Milestone 6: PAYG / Super (Phase 2)  

> Status: use `[ ]` for open, `[x]` for done.

---

## Milestone 1 – Project Skeleton & Core Domain

1. `[M1][ ]` Create monorepo structure with `backend/`, `frontend/`, `docs/`, `scripts/`.
2. `[M1][ ]` Initialize backend Node/TypeScript project with Express, ts-node, basic scripts (`dev`, `build`, `test`).
3. `[M1][ ]` Configure backend linting & formatting (ESLint + Prettier) and TypeScript strict mode.
4. `[M1][ ]` Implement backend healthcheck endpoint `GET /api/health`.
5. `[M1][ ]` Set up SQLite DB connection and migration tooling.
6. `[M1][ ]` Define initial DB schema for `companies`, `clients`, `invoices`, `invoice_lines`, `expenses`, `tax_rates`.
7. `[M1][ ]` Implement basic repository layer helpers (DB abstraction utils).
8. `[M1][ ]` Seed DB with a sample company, one client, and a couple of tax rates (10% GST, 0%).
9. `[M1][ ]` Initialize frontend React + TypeScript + Vite project with Tailwind CSS.
10. `[M1][ ]` Configure frontend linting, formatting, and basic test runner.

---

## Milestone 2 – Company & Client Management

11. `[M2][ ]` Backend: Implement CRUD APIs for `companies` (list, get, create, update, soft-delete).
12. `[M2][ ]` Backend: Implement CRUD APIs for `clients`, associated with a company.
13. `[M2][ ]` Backend: Add validation for `companies` and `clients` (name, ABN/ACN optional, etc.).
14. `[M2][ ]` Frontend: Implement `/companies` page (list, create, edit).
15. `[M2][ ]` Frontend: Implement `/clients` page (list, create, edit) with company selection.
16. `[M2][ ]` Add simple "active company" selector in the UI and keep it in app state.

---

## Milestone 3 – Invoicing

17. `[M3][ ]` Backend: Define invoice domain types (invoice, invoice line, tax calculation helpers).
18. `[M3][ ]` Backend: Implement CRUD APIs for `invoices` (draft, sent, paid, cancelled).
19. `[M3][ ]` Backend: Implement invoice line handling and GST calculation per line.
20. `[M3][ ]` Backend: Implement endpoint to mark invoice as sent and as paid (with payment date).
21. `[M3][ ]` Frontend: Implement `/invoices` list page with filters (status, client, date range).
22. `[M3][ ]` Frontend: Implement invoice create/edit form with GST calculation preview.
23. `[M3][ ]` Frontend: Add invoice detail view with status timeline and totals.
24. `[M3][ ]` Implement simple “Export invoice as PDF” backend endpoint and frontend button (even if PDF is very simple at first).
25. `[M3][ ]` Add invoice number generation scheme (e.g. `YYYY-XXX` per company).

---

## Milestone 4 – Expenses & GST

26. `[M4][ ]` Backend: Implement CRUD APIs for `expenses` (date, description, amount, GST, category, company).
27. `[M4][ ]` Backend: Implement GST split logic for expenses (total vs GST vs net).
28. `[M4][ ]` Frontend: Implement `/expenses` page (list, filter, create, edit).
29. `[M4][ ]` Frontend: Support tagging expenses with categories (software, travel, etc.) and simple category management.
30. `[M4][ ]` Add basic CSV export for expenses for a selected period and company.
31. `[M4][ ]` Add ability to attach a simple note to each expense (e.g. who/what/why).

---

## Milestone 5 – BAS & P&L Reporting

32. `[M5][ ]` Backend: Implement BAS calculation service (GST collected, GST paid, net GST) for a quarter and company.
33. `[M5][ ]` Backend: Implement P&L calculation service for a financial year and company.
34. `[M5][ ]` Backend: Expose `GET /api/reports/bas` and `GET /api/reports/pnl` endpoints.
35. `[M5][ ]` Frontend: Implement `/reports/bas` page with:
    - selector for company and BAS period
    - clear breakdown (GST on sales, GST on purchases, net amount to pay/refund).
36. `[M5][ ]` Frontend: Implement `/reports/pnl` page with:
    - selector for company and financial year
    - revenue vs expenses by category
    - simple net profit figure.
37. `[M5][ ]` Implement export/download of BAS summary and P&L as PDF/CSV.
38. `[M5][ ]` Add a simple dashboard (`/`) summarising:
    - current FY revenue & expenses
    - outstanding invoices
    - upcoming BAS due dates.

---

## Milestone 6 – PAYG & Super (Phase 2)

39. `[M6][ ]` Backend: Design simple PAYG estimation logic based on configurable percentage or table.
40. `[M6][ ]` Backend: Extend reporting module to include PAYG summary for the year and per quarter (estimate only).
41. `[M6][ ]` Frontend: Add PAYG section to `/reports` with clear disclaimer that this is an estimate, not advice.
42. `[M6][ ]` Backend: Add fields for super contributions and track them as expenses with special category.
43. `[M6][ ]` Frontend: Report super contributions for the year (to help the user cross-check payments).

---

## Technical & Quality Tickets (Cross-Cutting)

44. `[M*][ ]` Set up backend unit tests for repositories and services (invoice & expense).
45. `[M*][ ]` Set up frontend unit tests for critical forms (invoice, expense).
46. `[M*][ ]` Set up minimal end-to-end test (happy-path: create invoice, mark paid, see in P&L).
47. `[M*][ ]` Implement centralised error handling on backend (error middleware).
48. `[M*][ ]` Implement simple toast/notification system on frontend.
49. `[M*][ ]` Add sample data generator script (seed a realistic dataset for demo/testing).
50. `[M*][ ]` Update `README.md` with setup instructions and usage examples.

> The PM / Orchestrator Agent should pick from these tickets in roughly this order:  
> - Complete all `[M1]`, then `[M2]`, `[M3]`, `[M4]`, `[M5]`  
> - Sprinkle `[M*]` technical tickets in as needed.
