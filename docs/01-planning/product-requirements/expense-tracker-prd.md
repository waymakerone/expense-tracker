# Expense Tracker — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03
**Last Updated:** 2026-03-03

## Problem Statement

Every organisation needs expense tracking. The workflow is universal: someone spends money on behalf of the business, keeps a receipt, and that expense needs to be categorised, recorded, and eventually approved by finance. Yet most SMBs are stuck between two bad options: pay $5-10/user/month for Expensify, Dext, or Zoho Expense and fight with rigid category structures and export formats that don't match their accounting system — or use a shared spreadsheet and lose receipts.

The core workflow is simple: upload a receipt (or manually enter an expense), categorise it, attach it to a report, and submit for approval. AI has made the first step dramatically easier — a photo of a receipt can be parsed into vendor, date, amount, and likely category in seconds. But the data still needs to live somewhere structured, connected to the rest of the business.

This blueprint builds an expense tracker as a WaymakerOS app. Expenses live in Commander Tables (the same database that holds tasks, contacts, and deals). Receipts are stored in Supabase Storage. AI extraction runs through One AI. The app is the view and logic layer — Commander is the data layer. The result is an expense tracker that's part of the operating system, not a standalone tool with its own silo.

## Goals

1. **One place for all expenses** — Every expense recorded in a searchable, filterable table with category, date, amount, and receipt
2. **Receipt upload with AI extraction** — Upload a photo or PDF, AI extracts vendor, date, amount, and suggests a category
3. **Category management with budgets** — Define expense categories with optional monthly budget limits
4. **Expense reports** — Group expenses by date range into reports for finance review
5. **Approval workflow** — Submit → manager approves/rejects, with audit trail

## Non-Goals

- This is NOT a full accounting system — no general ledger, journal entries, or chart of accounts
- This is NOT a payment processing tool — no credit card integration or automatic transaction import
- This is NOT a travel booking platform — no itinerary management or travel policy enforcement
- This is NOT an invoicing tool — expenses are costs incurred, not revenue billed

## Data Model

### Core Objects

**Expense** — A single expense incurred by a team member.
- Core fields: date, vendor, description, amount, currency, category
- Tax: tax_amount for GST/VAT tracking
- Payment: payment_method (card, cash, bank transfer, other)
- Receipt: receipt_url (Supabase Storage), receipt_type (image, pdf, none)
- AI: ai_extracted (boolean), ai_confidence (0-100 numeric)
- Status: draft → submitted → approved | rejected
- Ownership: submitted_by, approved_by, rejected_reason
- Grouping: expense_report_id (nullable — not all expenses are in a report)
- Metadata: project_tag, notes

**Expense Category** — A way to classify expenses. Seeded with defaults, user-editable.
- Fields: name, icon, colour, budget_monthly (nullable), is_active
- Seeds: Travel, Meals & Dining, Office Supplies, Software & Subscriptions, Transport, Accommodation, Entertainment, Professional Development, Other

**Expense Report** — A collection of expenses grouped for submission and approval.
- Fields: title, date_from, date_to, total_amount, expense_count, status
- Status: draft → submitted → approved | rejected
- Ownership: submitted_by, submitted_at, approved_by, approved_at, rejected_reason, notes

### Tables Schema (Commander Tables)

```
expenses
├── id (uuid, PK)
├── organization_id (text, FK → Clerk org)
├── date (date, required)
├── vendor (text, required)
├── description (text)
├── amount (numeric, required)
├── currency (text, default 'USD')
├── category_id (uuid, FK → expense_categories)
├── tax_amount (numeric, default 0)
├── payment_method (text: card, cash, bank, other)
├── receipt_url (text, nullable — Supabase Storage URL)
├── receipt_type (text: image, pdf, none)
├── ai_extracted (boolean, default false)
├── ai_confidence (numeric, nullable — 0 to 100)
├── status (text: draft, submitted, approved, rejected)
├── submitted_by (text, Clerk user ID)
├── approved_by (text, nullable, Clerk user ID)
├── rejected_reason (text, nullable)
├── expense_report_id (uuid, nullable, FK → expense_reports)
├── project_tag (text, nullable)
├── notes (text, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)

expense_categories
├── id (uuid, PK)
├── organization_id (text)
├── name (text, required)
├── icon (text, nullable)
├── colour (text, nullable — hex code)
├── budget_monthly (numeric, nullable)
├── is_active (boolean, default true)
├── created_at (timestamptz)
└── updated_at (timestamptz)

expense_reports
├── id (uuid, PK)
├── organization_id (text)
├── title (text, required)
├── date_from (date, required)
├── date_to (date, required)
├── total_amount (numeric, default 0)
├── expense_count (integer, default 0)
├── status (text: draft, submitted, approved, rejected)
├── submitted_by (text, Clerk user ID)
├── submitted_at (timestamptz, nullable)
├── approved_by (text, nullable, Clerk user ID)
├── approved_at (timestamptz, nullable)
├── rejected_reason (text, nullable)
├── notes (text, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)
```

### Default Category Seeds

| Name | Icon | Colour |
|------|------|--------|
| Travel | plane | #3B82F6 |
| Meals & Dining | utensils | #F59E0B |
| Office Supplies | paperclip | #6B7280 |
| Software & Subscriptions | monitor | #8B5CF6 |
| Transport | car | #06B6D4 |
| Accommodation | building | #EC4899 |
| Entertainment | music | #EF4444 |
| Professional Development | graduation-cap | #10B981 |
| Other | circle | #9CA3AF |

### Commander Integration Map

| Action | Commander Tool | How |
|--------|---------------|-----|
| All expense data | Tables | `commander-table-operations` → CRUD on expenses, expense_categories, expense_reports |
| Receipt storage | Storage | Upload to Supabase Storage `receipts` bucket, store URL on expense record |
| AI receipt extraction | One AI | `one-coordinate` → send receipt image/PDF, extract vendor, date, amount, category |
| Expense metrics | Metrics | Dashboard queries: monthly spend, category breakdown, budget utilisation |

## Proposed Solution

### Overview

An internal (EX) app deployed to Waymaker Host that provides complete expense management: expense list, receipt upload, AI extraction, category management, expense reports, and approval workflow. All data lives in Commander Tables. Receipts in Supabase Storage. AI via One AI.

The app is the view layer and the expense logic. Commander is the data layer and the storage layer.

### Key Views

1. **Expense List** (`/`) — Home page. Table of all expenses, filterable by date range, category, status, person. Quick-add button. Summary stats at top (total this month, pending approval count, top category).

2. **Add Expense** (modal) — Two modes: (a) Manual entry — date, vendor, amount, category, payment method, notes, receipt upload. (b) Receipt-first — upload receipt, AI fills the fields, user reviews and confirms.

3. **AI Review** (modal) — After AI extraction, show extracted fields with confidence indicators. User confirms, edits, or rejects each field. On confirm, expense is created.

4. **Expense Detail** (`/expenses/:id`) — Full expense view with receipt preview (image or PDF), all fields, edit capability, status history, approval trail.

5. **Reports** (`/reports`) — List of expense reports. Create new report from date range. Report detail shows grouped expenses, totals by category, and a summary. Export to CSV or generate PDF.

6. **Categories** (`/categories`) — Manage categories: add, edit, deactivate. Each category shows monthly budget (if set) and current month spend. Budget vs actual bar chart.

7. **Dashboard** (`/dashboard`) — Monthly spend trend, category breakdown (pie/donut), pending approvals count, budget alerts (categories over 80% or 100%), recent expenses.

### User Flow

1. Team member opens Expense Tracker from Host
2. Clicks "Add Expense" → uploads a receipt photo
3. AI extracts: vendor "Uber", date "2026-03-01", amount "$34.50", category suggestion "Transport"
4. User reviews, confirms category, adds project tag "Client: Acme"
5. Expense saved as draft with receipt attached
6. At end of month, creates an Expense Report for March 2026
7. Adds relevant expenses to the report
8. Submits report for approval
9. Manager sees pending report, reviews expenses + receipts, approves
10. Finance exports approved report as CSV for accounting system

## Scope

### Phase 1 (MVP) — Upload & Table

- [ ] App scaffold: React + Vite + Tailwind + Clerk auth
- [ ] Tables schema: expenses, expense_categories, expense_reports
- [ ] API layer: CRUD operations for all tables via authenticated edge function
- [ ] Seed default expense categories
- [ ] Expense list with search, filter by date/category/status
- [ ] Add expense form: manual entry with all fields
- [ ] Receipt upload to Supabase Storage
- [ ] Expense detail page with receipt preview
- [ ] Category management page (list, add, edit, deactivate)

### Phase 2 — AI Extraction

- [ ] Receipt upload → send to One AI for extraction
- [ ] AI review modal: show extracted fields with confidence scores
- [ ] User confirms/edits extracted data
- [ ] Auto-suggest category based on vendor name
- [ ] Batch upload: multiple receipts at once
- [ ] Receipt preview: image viewer for photos, PDF viewer for documents
- [ ] Duplicate detection: warn if similar expense exists (same vendor + amount + date)

### Phase 3 — Reports & Export

- [ ] Expense report CRUD: create, edit, delete
- [ ] Add expenses to a report (date range picker or manual selection)
- [ ] Report detail: grouped by category, subtotals, grand total
- [ ] Category breakdown chart (pie/donut) per report
- [ ] Monthly summary view: spend by category over time (bar chart)
- [ ] CSV export: all expenses or report-specific
- [ ] PDF report generation: formatted report with receipt thumbnails
- [ ] Budget vs actual: category budget utilisation bars

### Phase 4 — Approvals & Polish

- [ ] Submit expense or report for approval (status → submitted)
- [ ] Manager approval view: pending items, bulk approve/reject
- [ ] Reject with reason (reason saved, notification to submitter)
- [ ] Approval audit trail on expense detail page
- [ ] Budget alerts: warning when category spend exceeds 80%, alert at 100%
- [ ] Recurring expenses: mark an expense as recurring (monthly), auto-create
- [ ] Dashboard: monthly spend trend, category breakdown, pending count, budget alerts
- [ ] Mobile-responsive layouts
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration

### Out of Scope

- Credit card or bank feed integration (automatic transaction import)
- Multi-currency conversion (user enters the local amount)
- Travel booking or itinerary management
- Mileage tracking or GPS-based expense logging
- Integration with external accounting systems (Xero, QuickBooks) — CSV export covers this
- Receipt email forwarding (receipts@...)

## Success Criteria

| Metric | Target |
|--------|--------|
| Expense entry (manual) | < 30 seconds to add an expense with receipt |
| AI extraction | Vendor, date, and amount extracted with > 90% accuracy |
| Report generation | < 60 seconds to create a report from a date range |
| Category lookup | All expenses visible with category filter in < 2 seconds |
| Build time (with AI) | < 4 hours for all 4 phases |

## Dependencies

- WaymakerOS organization with Commander access
- Commander Tables for data storage
- Supabase Storage for receipt files
- (Optional) One AI for receipt extraction
- (Optional) Commander Metrics for dashboard queries

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| AI extraction accuracy | Medium | Medium | User always reviews before saving; manual entry fallback |
| Large receipt files | Low | Low | Compress on upload; Storage handles large files natively |
| One AI not available | Medium | Low | Phase 2 feature — Phase 1 works with manual entry only |
| Complex approval chains | Low | Medium | Single-level approval in scope; multi-level is out of scope |

## Open Questions

- [x] Internal (EX) or external (CX)? **EX — team members only**
- [x] Multi-currency support? **Out of scope — user enters local amount**
- [x] Bank feed integration? **Out of scope — manual entry + receipt upload**
- [ ] Receipt email forwarding? **Out of scope — future platform feature**
