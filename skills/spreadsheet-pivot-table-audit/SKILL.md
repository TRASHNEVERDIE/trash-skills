---
name: spreadsheet-pivot-table-audit
description: Audit pivot tables for stale caches, wrong aggregations and hidden filters before trusting totals.
---

# Spreadsheet Pivot Table Audit

Pivots lie politely when source data grows beyond the range or filters hide rows. Audit before presenting numbers.

## When to use

- Totals disagree with raw data
- New rows do not appear in the pivot
- Averages look suspiciously round
- Someone else built the workbook

## Workflow

1. **Find the source range.**
   Confirm the pivot source covers all current rows, ideally a structured table.
2. **Refresh and compare.**
   Refresh, then reconcile grand total against a direct sum of source.
3. **Check aggregation type.**
   Verify sum versus count versus average per field; count sneaks in with text.
4. **Expose hidden filters.**
   Clear report filters and check for manually hidden items in each field.
5. **Inspect calculated fields.**
   Read formulas for divide-by-zero guards and wrong field references.
6. **Check date grouping.**
   Confirm months/years group as intended and no stray dates form extra groups.
7. **Trace one number.**
   Filter source data manually to reproduce one pivot cell exactly.
8. **Document the audit.**
   Note source range, refresh date and checks beside the pivot.

## Quality checks

- [ ] Grand total reconciles with source data
- [ ] Aggregation types match the questions asked
- [ ] No hidden filters or items remain unnoted
- [ ] One cell independently reproduced by hand

## Pitfalls

- Presenting unrefreshed pivots as current
- Trusting count where sum was intended
- Source range missing the newest rows
- Hidden items silently excluding a category
