# Nov Taxman – Test Strategy

## 1. Goals

- Ensure **money-related calculations** (GST, BAS, P&L) are correct and stable.
- Catch regressions in **core flows**: invoicing, expenses, reporting.
- Keep the test suite:
  - **Fast enough** to run frequently during development.
  - **Simple enough** to maintain as the system grows.

---

## 2. Test Pyramid

1. **Unit Tests** (foundation)
   - Focus on pure functions and services:
     - Tax calculations
     - BAS and P&L aggregations
     - Invoice status transitions
   - Fast and run on every commit.

2. **Integration Tests**
   - Backend API tests hitting real routes with an in-memory or temporary SQLite DB.
   - Ensure that controllers, services, and repositories work together.

3. **End-to-End (E2E) Tests**
   - Thin layer: a small number of “happy path” flows, e.g.:
     - Create company → client → invoice → mark paid → see in P&L.
     - Add expenses → see GST numbers in BAS summary.

---

## 3. Scope by Feature

### 3.1 Company & Clients

- **Unit**:
  - Validation of company and client fields.
- **Integration**:
  - CRUD endpoints create/read/update/delete correctly.
  - Cannot delete a company with dependent data (if enforced).

### 3.2 Invoices

- **Unit**:
  - Invoice total calculation (with GST).
  - Line item totals and rounding.
  - Status transitions (`draft → sent → paid`).
- **Integration**:
  - Creating an invoice results in correct DB records.
  - Marking as paid sets payment date and paid flag.
- **E2E**:
  - From UI: create an invoice, mark it as paid, and see it in lists/reports.

### 3.3 Expenses

- **Unit**:
  - GST split logic (total, GST portion, net).
- **Integration**:
  - CRUD endpoints store and retrieve accurate amounts and GST.
- **E2E**:
  - Add expenses via UI, see them appear in reporting.

### 3.4 Reporting (BAS, P&L)

- **Unit**:
  - BAS calculation from sets of invoices and expenses.
  - P&L aggregation by category and period.
- **Integration**:
  - `/api/reports/bas` and `/api/reports/pnl` endpoints produce correct JSON for known seed data.
- **E2E**:
  - For a known sample dataset, the dashboard and report pages display the numbers expected.

---

## 4. Tools & Setup

- **Backend**:
  - Test runner: Jest or Vitest.
  - DB: temporary SQLite DB (e.g. in memory or temp file), with migrations applied before tests.
- **Frontend**:
  - Component tests: React Testing Library + Jest/Vitest.
  - E2E: Playwright (optional initial milestone, can come after MVP).

---

## 5. Test Data

- Create a **test seed** dataset with:
  - 1–2 companies.
  - 2–3 clients.
  - 5–10 invoices (mix of paid/unpaid).
  - 10–20 expenses (various categories, GST/non-GST).
  - Known expected BAS and P&L outputs.

Use this dataset consistently across integration and e2e tests.

---

## 6. When Is a Ticket “Done”?

A ticket that touches core flows is only “Done” when:

1. Relevant unit tests are added/updated.
2. If it touches endpoints, integration tests exist for the new behaviour.
3. All tests pass (`backend` + `frontend` + any e2e targeted).
4. The change is documented_where needed (e.g. README, docs, or comments).

---

## 7. AI / Agent Responsibilities

- **Engineer Agent**:
  - Must propose tests to add for each ticket.
  - Should write unit tests for any new business logic.
- **Tester Agent**:
  - Designs test cases (Given/When/Then).
  - Expands test coverage for important flows.
- **Orchestrator/PM**:
  - Ensures test-related tickets are scheduled and not skipped.
