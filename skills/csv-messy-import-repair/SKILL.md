---
name: csv-messy-import-repair
description: Repair messy CSV imports by fixing delimiters, encodings, quoted fields, and inconsistent types before analysis.
---

# Csv Messy Import Repair

Repair messy CSV imports by fixing delimiters, encodings, quoted fields, and inconsistent types before analysis.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A supplier export fails to open cleanly
- Columns shift or dates parse as text
- You need a repeatable import recipe

## Workflow
1. **Inventory the file.** Record row count, source, and checksum to compare repairs against the original.
   - Note the inputs and assumptions used here before moving on.
2. **Detect encoding and delimiter.** Inspect raw lines; test comma, semicolon, tab, pipe; watch for UTF-8 BOM or Windows-1252 characters.
   - Save the evidence for this step where a reviewer can find it.
3. **Fix quoting.** Use a real CSV parser, never split on commas, so quoted addresses do not create phantom rows.
   - If this step fails, stop and fix it rather than working around it.
4. **Normalize headers.** Trim, lower-case, underscore punctuation, resolve duplicate or blank headers explicitly.
   - Compare the output against the previous step for unexplained jumps.
5. **Coerce types per column.** Parse dates in one format, strip currency symbols, keep IDs and phones as text for leading zeros.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Quarantine bad rows.** Write failures to a rejects file with reasons instead of silently dropping them.
   - Flag anything surprising here instead of smoothing it over.
7. **Validate and document.** Reconcile counts and totals to source; save parser settings as a reusable script.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Parsed rows plus rejects equal original rows.
- [ ] No column holds fragments of neighbouring fields.
- [ ] Dates, amounts, IDs spot-check against raw file.
- [ ] Re-running on a fresh export yields the same schema.

## Pitfalls
- Letting a spreadsheet mangle IDs and dates first.
- Assuming UTF-8 and producing mojibake.
- Deleting bad rows without a rejects log.
- Mixing decimal commas and thousand commas.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
