---
name: excel-pivot-table-audit
description: Audit Excel pivot tables for stale caches, wrong aggregations, hidden filters, and totals that do not reconcile.
---

# Excel Pivot Table Audit

Audit Excel pivot tables for stale caches, wrong aggregations, hidden filters, and totals that do not reconcile.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A pivot total disagrees with source data
- You inherit a workbook with unknown pivots
- Figures go to management

## Workflow
1. **Map every pivot.** List source range or table, cache, location, last refresh, including hidden sheets.
   - Note the inputs and assumptions used here before moving on.
2. **Check source range.** Confirm it covers all rows; prefer a structured Table so new rows are included.
   - Save the evidence for this step where a reviewer can find it.
3. **Inspect field settings.** Verify sum, count, or average per value field; count must not count blanks unexpectedly.
   - If this step fails, stop and fix it rather than working around it.
4. **Hunt hidden filters.** Check report filters, slicers, timelines, and manually hidden items.
   - Compare the output against the previous step for unexplained jumps.
5. **Reconcile totals.** Compare grand totals to direct SUM or COUNTIFS on source; explain every difference.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Test calculated fields.** Recalculate one by hand; they operate on sums, not row-level values.
   - Flag anything surprising here instead of smoothing it over.
7. **Refresh and document.** Refresh all, note refresh date, record who updates source and how often.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Grand totals match independent source calculations.
- [ ] No active filter is unlabelled.
- [ ] New source rows appear after refresh.
- [ ] Aggregations match their labels.

## Pitfalls
- Trusting a cache never refreshed after edits.
- Fixed range missing rows added below it.
- Averaging averages across unequal groups.
- Copying pivot values elsewhere so they go stale.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
