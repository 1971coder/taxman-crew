# Nov Taxman – Coding Standards

## 1. Languages & Frameworks

- **Backend**: Node.js, TypeScript, Express (or similar lightweight HTTP framework).
- **Frontend**: React, TypeScript, Vite, Tailwind CSS (or similar).
- **Database**: SQLite (with migration tooling).

All new code is written in **TypeScript** with `strict` mode enabled.

---

## 2. General Principles

1. **Small, focused modules**  
   Each file should have a clear purpose and single responsibility.

2. **Explicit over clever**  
   Prefer straightforward code over magical abstractions.

3. **Type safety first**  
   Use TypeScript types and interfaces aggressively for domain models and API contracts.

4. **Tests for core flows**  
   Critical paths (invoicing, expenses, reports) must have tests.

5. **Keep deps lean**  
   Avoid adding new dependencies unless clearly justified.

---

## 3. Backend Standards

### 3.1 Structure

- Domain modules live under `backend/src/modules/<moduleName>`.
- Each domain module SHOULD follow:

```text
modules/<moduleName>/
  controller.ts
  service.ts
  repository.ts
  types.ts
  validators.ts
```

- Use:
  - `controller.ts` → HTTP / Express handlers only.
  - `service.ts` → business rules and orchestration.
  - `repository.ts` → DB queries only.

### 3.2 Error Handling

- Never throw raw errors directly from controllers.
- Use a small error helper (e.g. `createHttpError`) and a global error middleware.
- All error responses should be JSON with:
  - `message`
  - optional `details` (e.g. validation errors).

### 3.3 Logging

- Use a simple logger (console or minimal library).
- Log:
  - Server start/stop.
  - DB connection.
  - Errors with stack traces.
- Do **not** log sensitive personal data.

### 3.4 Naming

- Files: `kebab-case.ts` (`invoice-controller.ts`), or as per module pattern.
- Classes/types: `PascalCase` (`Invoice`, `InvoiceService`).
- Variables/functions: `camelCase`.

---

## 4. Frontend Standards

### 4.1 Structure

- Feature-based structure under `frontend/src/features`.
- Each feature may contain `pages`, `components`, `hooks`, and `types`.

### 4.2 Components

- Prefer function components with hooks.
- Keep presentational components “dumb”; put logic in hooks or container components.
- Handle loading/error states explicitly and visibly.

### 4.3 Styling

- Tailwind utility classes in JSX where simple.
- Extract repeated component styles into small reusable components when they appear ≥3 times.

---

## 5. Testing Standards

- **Backend**:
  - Use Jest or Vitest.
  - Unit tests for services and core business logic.
  - Integration tests for key endpoints (invoicing, BAS, P&L).

- **Frontend**:
  - React Testing Library for components and forms.
  - At least one e2e test path using Playwright (later milestone).

Aim for:
- Tests on all core money-related calculations (GST, totals, BAS figures).
- Tests for at least one happy path per major feature (invoice, expense, reports).

---

## 6. Git & Commit Standards

- One ticket → one branch → one PR (where possible).
- Branch naming: `feature/<short-description>` or `fix/<short-description>`.
- Commit messages: Conventional style preferred, e.g.:
  - `feat(invoice): add invoice PDF export`
  - `fix(expense): correct GST rounding logic`
  - `test(reporting): add BAS integration tests`

---

## 7. AI / Agent Usage

- Agents must:
  - Follow these coding standards.
  - Keep changes local to the ticket.
  - Avoid editing unrelated modules.
- All AI-generated code must still:
  - Type-check.
  - Pass existing tests.
  - Be reviewed by the human owner before merge.
