---
sync:
  type: doc
  layer: Expense Tracker
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Upload & Table

**Goal:** App scaffold with auth, data schema, manual expense CRUD, receipt file upload to Supabase Storage, and a searchable expense list. Categories seeded and manageable.

**PRD Reference:** `docs/01-planning/product-requirements/expense-tracker-prd.md` — Phase 1

---

## What to Build

### 1. Project Setup

Create a React + Vite + TypeScript + Tailwind app.

**Files:**
- `src/main.tsx` — Clerk provider wrapper
- `src/App.tsx` — Router with routes: `/`, `/expenses/:id`, `/categories`, `/reports`, `/dashboard`
- `src/lib/api.ts` — Authenticated fetch helper for Commander Tables
- `src/lib/storage.ts` — Supabase Storage helper for receipt uploads
- `src/lib/types.ts` — TypeScript interfaces for Expense, ExpenseCategory, ExpenseReport
- `src/index.css` — Tailwind base + design tokens

**Auth pattern:**
```typescript
import { useAuth } from '@clerk/clerk-react'

const { getToken } = useAuth()
const token = await getToken()

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'expenses', filters: {} } }),
})
```

### 2. Database Schema

Create these tables in Commander Tables. Use the API or run migrations directly.

**expense_categories** — Seed with defaults:

| name | icon | colour | budget_monthly |
|------|------|--------|---------------|
| Travel | plane | #3B82F6 | null |
| Meals & Dining | utensils | #F59E0B | null |
| Office Supplies | paperclip | #6B7280 | null |
| Software & Subscriptions | monitor | #8B5CF6 | null |
| Transport | car | #06B6D4 | null |
| Accommodation | building | #EC4899 | null |
| Entertainment | music | #EF4444 | null |
| Professional Development | graduation-cap | #10B981 | null |
| Other | circle | #9CA3AF | null |

**expenses** — See PRD for full schema. Key fields: date, vendor, amount, currency, category_id, payment_method, receipt_url, receipt_type, status, submitted_by.

**expense_reports** — See PRD. Created in Phase 1 but populated in Phase 3.

### 3. API Layer

Create a service module for each entity:

```
src/services/
├── expenses.ts      — list, get, create, update, delete
├── categories.ts    — list, get, create, update, toggleActive
├── reports.ts       — list, get, create, update, delete
└── storage.ts       — uploadReceipt, getReceiptUrl, deleteReceipt
```

All table operations go through `commander-table-operations` edge function with the appropriate table name and action.

Receipt uploads use Supabase Storage directly:
```typescript
// Upload receipt to storage
const filePath = `${organizationId}/${expenseId}/${file.name}`
const { data, error } = await supabase.storage
  .from('receipts')
  .upload(filePath, file, { upsert: true })

// Get public URL
const { data: { publicUrl } } = supabase.storage
  .from('receipts')
  .getPublicUrl(filePath)
```

### 4. Expense List (/)

The home page. A table of all expenses with summary stats and quick actions.

**Summary bar at top:**
- Total this month (amount)
- Pending approval (count)
- Top category this month (name + amount)

**Table columns:**
- Date (sortable)
- Vendor (searchable)
- Description
- Category (colored badge matching category colour)
- Amount (formatted currency, right-aligned)
- Payment method (icon)
- Receipt (icon: camera for image, file for PDF, dash for none)
- Status (badge: draft=grey, submitted=blue, approved=green, rejected=red)

**Filters:**
- Date range picker (this month, last month, custom range)
- Category dropdown (multi-select)
- Status dropdown (multi-select)
- Payment method dropdown
- Search by vendor or description

**Actions:**
- "Add Expense" button → opens add expense modal
- Click row → navigate to expense detail
- Bulk select → bulk delete (drafts only)

**Empty state:** "No expenses yet. Add your first expense to get started." with Add Expense button.

### 5. Add Expense (Modal)

A modal form for manually entering an expense.

**Fields:**
- Date (date picker, defaults to today)
- Vendor (text input, required)
- Description (text input)
- Amount (number input, required, 2 decimal places)
- Currency (dropdown, defaults to organization currency or USD)
- Category (dropdown from expense_categories where is_active = true)
- Payment method (radio: Card, Cash, Bank Transfer, Other)
- Tax amount (number input, optional, 2 decimal places)
- Project tag (text input, optional)
- Notes (textarea, optional)
- Receipt upload (drag-and-drop zone: accepts image/*, application/pdf)

**On submit:**
1. If receipt file provided: upload to Supabase Storage first, get URL
2. Create expense record in Commander Tables with receipt_url
3. Status defaults to `draft`
4. Close modal, refresh expense list

**Receipt upload zone:**
- Drag-and-drop area with "Drop receipt here or click to upload" text
- Accept: image/jpeg, image/png, image/heic, application/pdf
- Max file size: 10MB
- Show thumbnail preview after upload
- "Remove" button to clear the upload

### 6. Expense Detail (/expenses/:id)

Full view of a single expense.

**Layout:**
- Left column (60%): expense fields (editable if status is draft)
- Right column (40%): receipt preview

**Receipt preview:**
- If image: display inline with zoom on click
- If PDF: embedded PDF viewer or download link
- If none: "No receipt attached" with upload button

**Actions:**
- Edit (if draft) → inline edit fields
- Delete (if draft) → confirm dialog
- Back to list

**Status bar:**
- Visual indicator: draft → submitted → approved/rejected
- Current status highlighted

### 7. Category Management (/categories)

List of all expense categories with management actions.

**Table/grid view:**
- Category name with icon and colour dot
- Monthly budget (if set, otherwise "No budget")
- Current month spend (calculated from expenses)
- Active/inactive toggle

**Actions:**
- "Add Category" → modal: name, icon (picker), colour (picker), monthly budget (optional)
- Edit category → same modal in edit mode
- Toggle active/inactive (inactive categories hidden from expense form dropdown)

**Budget display:**
- If budget set: progress bar showing spend vs budget
- Green if under 80%, yellow if 80-100%, red if over 100%
- Amount text: "$X / $Y" format

### 8. Design Tokens

Use a clean, functional design:
- Font: `Geist` (load from Google Fonts)
- Primary: `#2563EB` (blue) — primary buttons, links, active states
- Background: `#FFFFFF` (white) — page background
- Surface: `#F9FAFB` (off-white) — card backgrounds, table rows
- Text: `#111827` (near-black)
- Text Muted: `#6B7280` (grey)
- Green: `#059669` — approved status, under-budget indicators
- Red: `#DC2626` — rejected status, over-budget alerts
- Yellow: `#D97706` — warning states, pending/submitted
- Border: `#E5E7EB`
- Cards: white, `border-radius: 12px`, subtle shadow
- Spacing: 8px base grid

---

## Acceptance Criteria

- [ ] App loads with Clerk auth (sign-in required)
- [ ] Expense list shows all expenses with correct columns
- [ ] Search by vendor/description works
- [ ] Filters work: date range, category, status, payment method
- [ ] Add expense modal creates an expense with all fields
- [ ] Receipt upload works (image and PDF) with preview
- [ ] Receipt stored in Supabase Storage, URL saved on expense
- [ ] Expense detail page shows all fields + receipt preview
- [ ] Edit expense works (draft status only)
- [ ] Delete expense works (draft status only) with confirmation
- [ ] Category list shows all categories with spend/budget
- [ ] Add/edit category works with icon and colour pickers
- [ ] Toggle category active/inactive works
- [ ] Default categories seeded on first load
- [ ] Summary stats show at top of expense list
- [ ] Empty states for all views
- [ ] Responsive: table scrolls horizontally on mobile
