---
name: ocr-receipt-extraction-workflow
description: Extract structured data from receipts and invoices with OCR, field validation, and human review for low-confidence fields.
---

# Ocr Receipt Extraction Workflow

Extract structured data from receipts and invoices with OCR, field validation, and human review for low-confidence fields.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Expense receipts are typed by hand
- Ocr totals mismatch
- Finance needs auditable extraction

## Workflow
1. **Define target schema.** Vendor, date, total, tax, currency, line items; decide which fields are mandatory.
   - Note the inputs and assumptions used here before moving on.
2. **Preprocess images.** Deskew, crop borders, upscale low resolution; reject unreadable photos early with retake prompt.
   - Save the evidence for this step where a reviewer can find it.
3. **Extract with confidence.** Keep per-field confidence scores from OCR/LLM extraction, not just values.
   - If this step fails, stop and fix it rather than working around it.
4. **Validate arithmetic.** Line items sum to subtotal, tax consistent, total matches; flag mismatches for review.
   - Compare the output against the previous step for unexplained jumps.
5. **Route by confidence.** Auto-accept high-confidence clean receipts; human queue for low confidence or high value.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Match to payments.** Reconcile extracted totals/dates to card or bank transactions; duplicates flagged.
   - Flag anything surprising here instead of smoothing it over.
7. **Measure accuracy.** Sample-audit fields monthly; track error rate by vendor/format to tune rules.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Totals arithmetically validated.
- [ ] Low-confidence fields human-reviewed.
- [ ] Duplicates detected before reimbursement.
- [ ] Field accuracy sampled and reported.

## Pitfalls
- Trusting OCR total without line-item check.
- Accepting blurry images silently.
- No duplicate detection across submissions.
- Storing receipt images without access control.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
