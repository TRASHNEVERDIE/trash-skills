---
name: data-table-ux-design
description: Design data tables for scanning, sorting, filtering, and bulk action across dense operational workflows.
---

# Data Table Ux Design

Design data tables for scanning, sorting, filtering, and bulk action across dense operational workflows.

## When to use

- Users manage records in tables daily
- Tables overflow, truncate badly, or hide actions
- Accessibility of grids and sortable headers

## Workflow

1. **Prioritize columns** — essential columns first, secondary behind column chooser; freeze identifier column on horizontal scroll.
2. **Align by data type** — numbers right-aligned with tabular figures, text left, consistent date/currency formats.
3. **Design sorting and filtering** — clear sort indicators, multi-filter with visible active chips, saved views for repeat work.
4. **Bulk actions safely** — selection counts, indeterminate checkbox state, confirmation for destructive bulk ops with undo.
5. **Handle density and pagination** — comfortable/compact modes, page size choices, and virtual scroll trade-offs stated.
6. **Make it keyboard accessible** — grid pattern with arrow navigation, sortable headers announced, focus visible in cells.
7. **Design empty and loading states** — no-results with filter reset, skeleton rows matching column structure.

## Quality checks

- [ ] Column priority and freezing defined
- [ ] Numeric alignment and formats consistent
- [ ] Active filters visible and removable
- [ ] Bulk destructive actions confirm + undo
- [ ] Keyboard grid navigation works

## Pitfalls

- **Every column shown because someone asked once:**
- **Centered numbers impossible to compare:**
- **Pagination losing filters and selection:**
- **Row actions only on hover:**

## Deliverable

A table pattern spec covering columns, sorting, filtering, bulk actions, and accessibility.


## Notes

- Involve the people who must act on the outcome from the start, not at the readout.
- Separate observation, interpretation, and recommendation in every artifact.
- Adapt depth to risk: high-stakes, irreversible decisions deserve the full method.
