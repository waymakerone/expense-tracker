---
sync:
  type: doc
  layer: Expense Tracker
build:
  status: todo
  phase: 2
  priority: P0
  depends_on: ["phase-1-upload-and-table"]
  started_at: null
  completed_at: null
---

# Phase 2: AI Extraction

**Goal:** Upload a receipt photo or PDF, One AI extracts vendor, date, amount, and suggests a category. User reviews extracted data with confidence indicators, edits if needed, and confirms to create the expense. Batch upload support.

**PRD Reference:** `docs/01-planning/product-requirements/expense-tracker-prd.md` — Phase 2

---

## What to Build

### 1. One AI Integration

Create an AI service that sends a receipt image or PDF to One AI for extraction.

**File:** `src/services/ai.ts`

```typescript
interface AIExtractionResult {
  vendor: string | null;
  date: string | null;          // ISO date string
  amount: number | null;
  currency: string | null;
  tax_amount: number | null;
  description: string | null;
  category_suggestion: string | null;  // Matched to expense_categories.name
  confidence: {
    vendor: number;    // 0-100
    date: number;
    amount: number;
    currency: number;
    tax_amount: number;
    category: number;
  };
  raw_text: string;  // Full OCR text for debugging
}
```

**API call to One AI:**
```typescript
const res = await fetch(`${SUPABASE_URL}/functions/v1/one-coordinate`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({
    action: 'extract_receipt',
    data: {
      receipt_url: receiptStorageUrl,  // Or base64 encoded image
      categories: existingCategories,   // Pass org categories for matching
    },
  }),
})
```

**Prompt for One AI:**
Send the receipt image with a structured extraction prompt:
- Extract: vendor/merchant name, date of transaction, total amount, currency, tax/GST amount
- Match vendor to one of the provided categories
- Return confidence scores (0-100) for each field
- Return the raw OCR text

### 2. Receipt-First Flow

Add a second mode to the "Add Expense" action: upload receipt first, then let AI fill the fields.

**Updated Add Expense modal — two tabs:**

**Tab 1: Manual Entry** (existing from Phase 1)
- All fields as built in Phase 1

**Tab 2: Upload Receipt**
- Large drag-and-drop zone: "Drop your receipt here"
- Accept: image/jpeg, image/png, image/heic, application/pdf
- On file drop:
  1. Upload to Supabase Storage immediately
  2. Show upload progress bar
  3. Show receipt thumbnail/preview
  4. "Extract with AI" button appears
  5. On click: send to One AI, show loading spinner "Extracting..."
  6. On success: transition to AI Review modal

### 3. AI Review Modal

After AI extracts data from a receipt, show the results for user review.

**Layout:**
- Left side (50%): Receipt preview (zoomable image or PDF viewer)
- Right side (50%): Extracted fields form

**Each extracted field shows:**
- Field label (e.g., "Vendor")
- Extracted value in an editable input
- Confidence indicator:
  - High (80-100): green dot + "High confidence"
  - Medium (50-79): yellow dot + "Review suggested"
  - Low (0-49): red dot + "Please verify"
- If confidence < 50: field is highlighted with a yellow border

**Fields in the review form:**
- Vendor (text input, pre-filled)
- Date (date picker, pre-filled)
- Amount (number input, pre-filled)
- Currency (dropdown, pre-filled)
- Tax amount (number input, pre-filled if detected)
- Category (dropdown, pre-selected based on AI suggestion)
- Description (text input, pre-filled if detected)
- Payment method (radio, user must select — AI doesn't extract this)
- Project tag (text input, optional)
- Notes (textarea, optional)

**Actions:**
- "Confirm & Save" — Creates expense with `ai_extracted: true`, `ai_confidence: average confidence score`
- "Edit & Save" — Same as confirm but marks that user edited AI results
- "Discard" — Cancel the extraction, return to upload screen
- "Try Again" — Re-run AI extraction (if results are poor)

### 4. Auto-Suggest Category

When AI extracts a vendor name, match it against existing categories using simple rules:

**Matching logic (in priority order):**
1. One AI returns a category suggestion → use it if it matches an active category name
2. Vendor keyword matching: maintain a simple map in the service layer:
   - "uber", "lyft", "taxi", "bolt" → Transport
   - "hotel", "airbnb", "booking.com" → Accommodation
   - "restaurant", "cafe", "mcdonald" → Meals & Dining
   - "airline", "qantas", "flight" → Travel
   - "amazon", "officeworks" → Office Supplies
   - "slack", "github", "adobe", "figma" → Software & Subscriptions
3. Fallback: "Other" category

The user can always change the category in the review modal.

### 5. Batch Upload

Support uploading multiple receipts at once.

**Batch upload flow:**
1. User drops multiple files (or selects multiple via file picker)
2. Show a queue: list of files with status (uploading, extracting, ready, error)
3. Upload all files to Storage in parallel
4. Run AI extraction on each sequentially (to avoid rate limits)
5. When all complete, show a review list: one row per receipt with extracted summary
6. User clicks each to review/edit in the AI Review modal
7. "Confirm All" button to save all reviewed expenses at once

**Queue display:**
- File name + thumbnail
- Status: uploading → extracting → ready for review → saved
- Progress indicator for each
- "Remove" button to skip a file
- Error state with "Retry" button

### 6. Enhanced Receipt Preview

Upgrade the receipt preview for both the detail page and review modal.

**Image receipts:**
- Zoomable viewer (click to zoom, pinch on mobile)
- Rotate button (some receipts are photographed sideways)
- Full-screen toggle

**PDF receipts:**
- Embedded PDF viewer (use `<iframe>` or a lightweight PDF library)
- Page navigation if multi-page
- Download button

### 7. Duplicate Detection

Before saving an AI-extracted expense, check for potential duplicates.

**Duplicate criteria:**
- Same vendor name (fuzzy match) AND same amount AND same date (within 1 day)
- If duplicate found: show warning banner in the review modal
- "This looks similar to an expense from [date] — [vendor] $[amount]"
- Link to the existing expense
- User can still save (it might be a legitimate separate expense)

---

## Acceptance Criteria

- [ ] Receipt upload triggers AI extraction via One AI
- [ ] AI Review modal shows extracted fields with confidence indicators
- [ ] High/medium/low confidence displayed correctly with color coding
- [ ] User can edit any extracted field before saving
- [ ] Confirmed expense created with ai_extracted=true and ai_confidence score
- [ ] Auto-suggest category works based on vendor name
- [ ] Category suggestion matches against organization's active categories
- [ ] Batch upload queues multiple receipts
- [ ] Batch extraction processes receipts and shows review list
- [ ] "Confirm All" saves all reviewed expenses
- [ ] Image receipts: zoom, rotate, full-screen
- [ ] PDF receipts: embedded viewer with download
- [ ] Duplicate detection warns when similar expense exists
- [ ] "Try Again" re-runs extraction on the same receipt
- [ ] Graceful fallback if One AI is unavailable (manual entry still works)
- [ ] Loading states: uploading, extracting, saving
