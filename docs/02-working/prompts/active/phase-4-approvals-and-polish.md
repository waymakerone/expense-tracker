---
sync:
  type: doc
  layer: Expense Tracker
build:
  status: todo
  phase: 4
  priority: P0
  depends_on: ["phase-3-reports-and-export"]
  started_at: null
  completed_at: null
---

# Phase 4: Approvals & Polish

**Goal:** Full approval workflow (submit → approve/reject), budget alerts, recurring expenses, mobile-responsive layouts, and a dashboard pulling everything together.

**PRD Reference:** `docs/01-planning/product-requirements/expense-tracker-prd.md` — Phase 4

---

## What to Build

### 1. Approval Workflow

Implement the submit → approve/reject lifecycle for individual expenses and expense reports.

**Status transitions:**
```
draft → submitted → approved
                  → rejected → draft (resubmit after correction)
```

**Submitting an expense:**
- "Submit" button on expense detail (available when status = draft)
- Sets status to `submitted`, records `submitted_by` as current user
- Submitted expenses become read-only (no editing until rejected and returned to draft)

**Submitting a report:**
- "Submit Report" button on report detail (available when status = draft)
- All expenses in the report are also set to `submitted`
- Sets report status to `submitted`, records `submitted_by` and `submitted_at`

**Manager approval view:**
- New section in the sidebar: "Approvals" with pending count badge
- Approvals page (`/approvals`):
  - Tab 1: Pending Expenses — list of all submitted expenses
  - Tab 2: Pending Reports — list of all submitted reports
  - Tab 3: History — recently approved/rejected items

**Approving an expense:**
- Click expense in approval queue → see full detail + receipt
- "Approve" button → sets status to `approved`, records `approved_by`
- "Reject" button → opens modal: rejection reason (required text field)
  - Sets status to `rejected`, records `rejected_reason`
  - Rejected expenses return to `draft` so the submitter can correct and resubmit

**Approving a report:**
- Click report in approval queue → see full report with all expenses
- Can approve/reject individual expenses within the report
- "Approve Report" → approves all remaining expenses + the report itself
- "Reject Report" → reject reason required, all expenses reset to draft

**Bulk actions:**
- Checkbox select multiple expenses in the approval queue
- "Approve Selected" and "Reject Selected" (with reason) bulk actions

### 2. Approval Audit Trail

Track all status changes on an expense.

**Status history on expense detail:**
- Timeline showing each status change:
  - "Created as draft by [Name] on [Date]"
  - "Submitted by [Name] on [Date]"
  - "Approved by [Name] on [Date]"
  - or "Rejected by [Name] on [Date] — Reason: [text]"
  - "Resubmitted by [Name] on [Date]" (after rejection correction)

**Implementation:**
- Store in a simple array field on the expense (jsonb) or a separate audit table
- Each entry: `{ status, changed_by, changed_at, reason? }`

### 3. Budget Alerts

Proactive notifications when spending approaches or exceeds category budgets.

**Alert triggers:**
- Category spend reaches 80% of monthly budget → yellow warning
- Category spend reaches 100% of monthly budget → red alert
- Category spend exceeds budget → red alert with overspend amount

**Where alerts appear:**
1. **Dashboard** — Alert banner at top: "2 categories over budget this month"
2. **Add Expense modal** — When selecting a category that's near/over budget, show inline warning: "Travel is at 92% of budget ($4,600 / $5,000)"
3. **Category page** — Budget progress bars with color indicators (already from Phase 3, enhance with alerts)

**Alert logic:**
```typescript
interface BudgetAlert {
  categoryId: string;
  categoryName: string;
  budgetMonthly: number;
  currentSpend: number;
  percentage: number;
  level: 'warning' | 'danger' | 'exceeded';
}

function getBudgetAlerts(categories: ExpenseCategory[], expenses: Expense[]): BudgetAlert[];
```

### 4. Recurring Expenses

Mark an expense as recurring so it auto-creates each month.

**Recurring expense setup:**
- Toggle on expense form: "This is a recurring expense"
- Frequency: monthly (only monthly for now)
- Start date: the expense date
- End date: optional (ongoing if not set)

**Recurring expense processing:**
- On app load or dashboard visit: check for due recurring expenses
- If a recurring expense's next date has passed and no expense exists for that date:
  - Show a "Recurring expenses due" banner
  - "Create [X] recurring expenses" button
  - Creates new expense records as drafts (user can review before submitting)
- Recurring expenses are marked with a repeat icon in the expense list

**Data model addition to expenses table:**
- `is_recurring` (boolean, default false)
- `recurring_frequency` (text: monthly, nullable)
- `recurring_end_date` (date, nullable)
- `recurring_parent_id` (uuid, nullable — links to the original expense)

### 5. Dashboard (/dashboard)

A summary view pulling together all expense data.

**Layout — grid of cards:**

**Row 1: Key Metrics (4 cards)**
- Total Spend This Month (amount + vs last month percentage)
- Pending Approvals (count, link to approvals page)
- Expenses This Month (count)
- Average Expense (amount)

**Row 2: Charts (2 cards, equal width)**
- Monthly Spend Trend (bar chart, last 6 months, stacked by category)
- Category Breakdown (donut chart, current month)

**Row 3: Alerts & Activity (2 cards)**
- Budget Alerts: list of categories near/over budget (from getBudgetAlerts)
- Recent Expenses: last 5 expenses with quick details

**Row 4: Quick Actions**
- "Add Expense" button
- "Create Report" button
- "Upload Receipts" button (batch upload)

### 6. Mobile-Responsive Layouts

Ensure all views work well on mobile devices.

**Expense list:**
- Card view on mobile (instead of table)
- Each card: vendor + amount (prominent), date + category + status (secondary)
- Swipe actions: edit (left), delete (right) — drafts only
- Floating action button: "+" to add expense

**Dashboard:**
- Single column layout
- Charts full-width
- Key metrics: 2x2 grid

**Add expense modal:**
- Full-screen on mobile
- Receipt upload zone: full-width, tap to open camera
- Form fields: single column

**Report detail:**
- Category breakdown chart above expense list
- Expense list as cards (not table)

**Approvals:**
- Card-based queue
- Swipe to approve (right) / reject (left)
- Or tap to open detail

### 7. Mobile Camera Integration

On mobile, the receipt upload should offer the camera option.

**Implementation:**
```html
<input
  type="file"
  accept="image/*,application/pdf"
  capture="environment"
/>
```

- `capture="environment"` opens the rear camera on mobile
- User takes a photo → it becomes the receipt
- On desktop: standard file picker (no camera)

### 8. Final Polish

- [ ] Loading skeletons for all data-fetching views
- [ ] Error boundaries with friendly error messages
- [ ] Toast notifications for all actions (saved, deleted, submitted, approved, etc.)
- [ ] Keyboard shortcuts: Cmd+N (new expense), Cmd+E (export)
- [ ] URL-based filters (expense list filters in query params for shareable links)
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration
- [ ] Verify all CRUD operations work end-to-end
- [ ] Test approval workflow: draft → submit → approve and draft → submit → reject → resubmit

---

## Acceptance Criteria

- [ ] Submit expense changes status to submitted, becomes read-only
- [ ] Submit report submits all expenses within it
- [ ] Approval page shows pending expenses and reports with counts
- [ ] Approve sets status to approved with approver recorded
- [ ] Reject requires reason, sets status to rejected
- [ ] Rejected expense returns to draft for correction
- [ ] Bulk approve/reject works on multiple expenses
- [ ] Status history timeline on expense detail
- [ ] Budget alerts at 80% (warning) and 100% (danger)
- [ ] Alert appears when adding expense to near-budget category
- [ ] Dashboard alerts banner shows categories over budget
- [ ] Recurring expense toggle on expense form
- [ ] Recurring expenses auto-detected and prompted for creation
- [ ] Recurring icon shown in expense list
- [ ] Dashboard loads with all 4 metric cards, 2 charts, alerts, recent expenses
- [ ] Mobile: card view for expense list
- [ ] Mobile: full-screen add expense with camera option
- [ ] Mobile: swipe actions on approvals
- [ ] Mobile camera opens with capture="environment"
- [ ] Loading skeletons on all views
- [ ] Toast notifications on all actions
- [ ] Deploy succeeds to Waymaker Host
