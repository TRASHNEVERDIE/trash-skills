---
name: pdf-table-extraction-validation
description: Extract tables from PDFs and validate row counts, totals, and column types before using the data.
---

# Pdf Table Extraction Validation

Extract tables from PDFs and validate row counts, totals, and column types before using the data.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Reports arrive only as pdf
- Copied tables scramble columns
- Extracted numbers feed decisions

## Workflow
1. **Classify the PDF.** Born-digital text, scanned image, or mixed; method differs (parser vs OCR).
   - Note the inputs and assumptions used here before moving on.
2. **Extract with structure.** Use table-aware extraction preserving rows/columns; keep page numbers per row.
   - Save the evidence for this step where a reviewer can find it.
3. **Check header mapping.** Multi-line headers and merged cells resolved manually once, documented.
   - If this step fails, stop and fix it rather than working around it.
4. **Validate totals.** Row sums, column totals, and counts vs printed totals in document.
   - Compare the output against the previous step for unexplained jumps.
5. **Type-check columns.** Dates, amounts, percentages parse cleanly; text in numeric columns flagged.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Spot-check pages.** Compare random extracted rows against PDF visually, including footnotes.
   - Flag anything surprising here instead of smoothing it over.
7. **Keep provenance.** Store source file, page, extraction date, tool settings with dataset.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Printed totals reconcile with extracted.
- [ ] Random rows match PDF visually.
- [ ] Numeric columns type-clean.
- [ ] Provenance recorded per dataset.

## Pitfalls
- Copy-pasting into spreadsheet blindly.
- Ignoring footnotes altering values.
- Merged cells duplicating values silently.
- Scanned PDFs parsed as if text-based.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
