---
sync:
  type: doc
  layer: Expense Tracker
build:
  status: todo
  phase: 3
  priority: P0
  depends_on: ["phase-2-ai-extraction"]
  started_at: null
  completed_at: null
---

# Phase 3: Reports & Export

**Goal:** Create expense reports from date ranges, see category breakdowns with charts, monthly summaries, budget vs actual tracking, CSV export, and PDF report generation.

**PRD Reference:** `docs/01-planning/product-requirements/expense-tracker-prd.md` — Phase 3

---

## What to Build

### 1. Expense Report CRUD

Full management of expense reports — group expenses into reports for submission.

**Report List** (`/reports`):
- Table view: title, date range, expense count, total amount, status (badge), submitted by, created date
- "New Report" button → create report modal
- Click row → report detail page
- Filter by status (draft, submitted, approved, rejected)
- Sort by date (newest first)

**Create Report Modal:**
- Title (text input, required — default: "Expenses [Month Year]")
- Date range (from/to date pickers)
- Notes (textarea, optional)
- On create: query all expenses in the date range that aren't already in a report, show count + total
- Option: auto-add all matching expenses, or select manually

**Report Detail** (`/reports/:id`):
- Header: title, date range, status badge, total amount, expense count
- Expense table: same columns as the main expense list, but scoped to this report
- "Add Expenses" button → modal showing unattached expenses in the date range
- "Remove" button on each expense (removes from report, doesn't delete the expense)
- Category breakdown section (see below)
- Actions: Edit (if draft), Delete (if draft), Submit for Approval (→ Phase 4)

### 2. Category Breakdown

Visual breakdown of expenses by category within a report or for a time period.

**Pie/Donut Chart:**
- Each slice = one category, coloured by category colour
- Labels: category name + percentage
- Center text (donut): total amount
- Click a slice to filter the table below to that category
- Use `recharts` PieChart component

**Category Summary Table (below chart):**
- Category name (with colour dot)
- Expense count
- Total amount
- Percentage of total
- Sorted by amount descending

### 3. Monthly Summary View

A month-over-month view of spending patterns.

**Monthly Summary** (accessible from `/reports` or `/dashboard`):
- Bar chart: monthly total spend for the last 12 months
- Stacked by category (each bar segment = a category, coloured)
- X-axis: month labels (Jan, Feb, Mar...)
- Y-axis: dollar amount
- Hover: show breakdown per category

**Monthly Detail:**
- Click a month bar → shows that month's expenses grouped by category
- Category accordion: expand to see individual expenses

### 4. Budget vs Actual

Show how actual spending compares to category budgets.

**Budget Overview** (on `/categories` page and `/dashboard`):
- For each category with a `budget_monthly` set:
  - Category name + icon
  - Progress bar: actual spend / budget
  - Text: "$X of $Y" and "X% used"
  - Color: green (< 80%), yellow (80-100%), red (> 100%)
- Summary: total budgeted vs total actual across all categories

**Budget Trend (optional):**
- Line chart: budget vs actual per category over the last 6 months
- Helps identify categories that consistently overspend

### 5. CSV Export

Export expenses or reports as CSV files.

**Export options:**
- "Export All Expenses" — all expenses matching current filters
- "Export Report" — expenses within a specific report
- "Export Monthly Summary" — aggregated monthly data

**CSV format for expenses:**
```
Date,Vendor,Description,Category,Amount,Currency,Tax,Payment Method,Status,Project Tag,Notes,Receipt
2026-03-01,Uber,Airport to hotel,Transport,34.50,USD,0,Card,Approved,Client: Acme,,https://storage-url
```

**Implementation:**
- Generate CSV in the browser (no server-side needed)
- Use `Blob` + `URL.createObjectURL` + `<a download>`
- Show a toast: "Exported X expenses to CSV"

### 6. PDF Report Generation

Generate a formatted PDF report from an expense report.

**PDF contents:**
- Report header: organization name, report title, date range, submitted by, status
- Summary: total amount, expense count, top category
- Category breakdown table: category, count, total
- Expense list table: date, vendor, category, amount, receipt (yes/no)
- Receipt thumbnails: small preview images of attached receipts (optional — can be expensive for large reports)

**Implementation options (in order of preference):**
1. Browser-side: use a library like `jsPDF` + `jspdf-autotable` for table rendering
2. Print-to-PDF: style a report page with `@media print` CSS and use `window.print()`
3. Server-side: send to an edge function that generates PDF (heavier, but better for large reports)

**PDF actions:**
- "Download PDF" button on report detail page
- "Preview PDF" opens in a new tab

### 7. Report Calculations

Build a calculations utility for report aggregations.

**File:** `src/lib/calculations.ts`

```typescript
interface ReportSummary {
  totalAmount: number;
  totalTax: number;
  expenseCount: number;
  categoryBreakdown: {
    categoryId: string;
    categoryName: string;
    categoryColour: string;
    count: number;
    total: number;
    percentage: number;
  }[];
  paymentMethodBreakdown: {
    method: string;
    count: number;
    total: number;
  }[];
  dailySpend: {
    date: string;
    total: number;
  }[];
}

function calculateReportSummary(expenses: Expense[], categories: ExpenseCategory[]): ReportSummary;
function calculateBudgetUtilisation(categories: ExpenseCategory[], expenses: Expense[]): BudgetStatus[];
function calculateMonthlyTotals(expenses: Expense[], months: number): MonthlyTotal[];
```

---

## Acceptance Criteria

- [ ] Report list shows all expense reports with status badges
- [ ] Create report from date range, auto-count matching expenses
- [ ] Report detail shows grouped expenses with category breakdown
- [ ] Add/remove expenses from a report
- [ ] Pie/donut chart shows category breakdown with correct colours
- [ ] Click chart slice filters the expense table
- [ ] Monthly bar chart shows spend over last 12 months stacked by category
- [ ] Budget vs actual progress bars on categories page
- [ ] Green/yellow/red indicators at 80% and 100% thresholds
- [ ] CSV export works for all expenses, filtered expenses, and report-specific
- [ ] CSV format is correct and opens in Excel/Google Sheets
- [ ] PDF report generates with header, summary, and expense table
- [ ] PDF includes category breakdown
- [ ] Download and preview PDF buttons work
- [ ] Report calculations are accurate (totals, percentages, counts)
- [ ] Empty states for reports list and new report with no matching expenses
