# Expense Tracker

Upload receipts, AI extracts the data, expenses land in a structured table — powered by Commander Tables and Waymaker One AI.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Auth | Clerk (via WaymakerOS) |
| Data | Commander Tables (Supabase PostgreSQL) |
| Storage | Supabase Storage (receipts bucket) |
| AI | Waymaker One AI (receipt OCR + extraction) |
| Charts | recharts |
| Hosting | Waymaker Host (EX app) |

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — data model, views, integration map |
| `docs/02-working/prompts/active/` | Build prompts — 4 phases with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Upload & Table | `docs/02-working/prompts/active/phase-1-upload-and-table.md` | todo |
| 2 — AI Extraction | `docs/02-working/prompts/active/phase-2-ai-extraction.md` | todo |
| 3 — Reports & Export | `docs/02-working/prompts/active/phase-3-reports-and-export.md` | todo |
| 4 — Approvals & Polish | `docs/02-working/prompts/active/phase-4-approvals-and-polish.md` | todo |

## Data Model (Quick Reference)

```
expense_categories ──< expenses ──> expense_reports
                         │
                    receipt files
                    (Supabase Storage)
```

- **Category** defines expense types with optional monthly budgets
- **Expense** is the core record — one row per expense, optionally AI-extracted from a receipt
- **Expense Report** groups expenses by date range for submission and approval
- Receipt files stored in Supabase Storage `receipts` bucket, linked via `receipt_url`

## Commander Integration

| Action | Commander Tool | API |
|--------|---------------|-----|
| All expense data | Tables | `commander-table-operations` → CRUD |
| Receipt file storage | Storage | Supabase Storage bucket `receipts` |
| AI receipt extraction | One AI | `one-coordinate` → extract vendor, date, amount, category |
| Expense metrics | Metrics | Dashboard queries (monthly spend, category breakdown) |

## Critical Rules

- All data lives in Commander Tables — the app is the view + logic layer
- Auth via Clerk: `useAuth().getToken()` → Bearer token on all API calls
- API calls POST to `${SUPABASE_URL}/functions/v1/{function-name}` with `{ action, data }` body
- Receipt uploads go to Supabase Storage, URL saved on the expense record
- AI extraction via `one-coordinate` — user always reviews before saving
- Design tokens: Blue `#2563EB` primary, White `#FFFFFF` background, Green `#059669` approved, Red `#DC2626` rejected/over-budget
- Use Geist font family
- All tables scoped by `organization_id` with RLS policies

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/expense-tracker-prd.md`
2. Work through each phase prompt in order
3. Update the YAML `status` field as you go: `todo` → `in-progress` → `review` → `done`
4. Write session briefs in `docs/02-working/sessions/completed/` between sessions

## Quick Reference

| What | How |
|------|-----|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Tables API | `commander-table-operations` → `query`, `insert`, `update`, `delete` |
| Storage API | Supabase Storage → `receipts` bucket |
| AI API | `one-coordinate` → receipt extraction |
