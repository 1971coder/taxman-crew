# Nov Taxman – Vision

## 1. Product One-Liner

Nov Taxman is a small, opinionated accounting and tax helper for a single-employee consulting PTY LTD in Australia, focused on:
- **Raising invoices**
- **Tracking GST-aware expenses**
- **Producing simple BAS, PAYG, and P&L summaries**
…with minimal accounting overhead and maximum clarity.

## 2. Target User

- Primary user: a **single director/employee consultant** operating one or more PTY LTD companies under **Personal Services Income (PSI)** rules.
- Skill level: comfortable with spreadsheets and basic finance, but **not** a trained accountant.
- Environment: runs locally on **Mac Mini and Windows**, with data stored in a local SQLite database (or other local DB), no cloud dependency.

## 3. Core Outcomes

1. **Always-ready quarter-end**  
   At any point in time, the user can see:
   - GST collected + GST paid → BAS summary
   - PAYG withholding estimates
   - Basic profit & loss for the current FY and YTD

2. **Invoicing without friction**
   - Create client records and contracts (day rate / hourly).
   - Generate invoices with correct GST handling.
   - Track invoice status (draft, sent, paid, overdue).
   - Export PDFs and simple reports for the accountant.

3. **Expense tracking that matches reality**
   - Record expenses with:
     - GST vs non-GST
     - Category (e.g. software, travel, training)
     - Company / entity
   - Import from CSV/OFX later (phase 2) but MVP supports manual entry well.

4. **Compliance-friendly summaries**
   - Simple, clearly explained BAS and PAYG summaries that make it easy to:
     - Complete the BAS form
     - Provide data to an external accountant
   - Not a full tax engine — it helps prepare data, not lodge returns.

## 4. Non-Goals (For Now)

- No multi-user or complex authentication system.
- No double-entry general ledger with full chart-of-accounts sophistication.
- No automatic bank feeds or live integrations with ATO or Xero.
- No full PSI rule engine; PSI is reflected in how reports are structured and what views are available, not full legal determination.

## 5. Design Principles

- **Local first, private by default**: data lives locally; no surprise cloud calls.
- **Explainable outputs**: every report shows how numbers are derived.
- **Small, evolvable architecture**: simple modules that can be extended later.
- **MVP slices**: deliver thin vertical slices end-to-end (UI → API → DB → report).

## 6. MVP Definition

The MVP is **“BAS-ready and invoice-capable”**:

- Manage:
  - 1–3 companies
  - Clients and basic contracts
  - Invoices (create/send/mark paid)
  - Expenses (with GST split)
- Produce:
  - BAS summary per quarter (GST collected/paid, net GST)
  - Simple FY P&L report (revenue vs expenses)
- Run:
  - Locally, with basic UI and tests for critical flows.
