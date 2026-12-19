---
name: data-table-visual-design
description: Design data tables that stay readable: alignment, grouping, zebra rows, and number formatting.
---

# Data Table Visual Design

Design data tables that stay readable: alignment, grouping, zebra rows, and number formatting.

## When to use
- A report, app, or catalog table is hard to scan.
- Numbers need comparison across rows and columns.
- Tables must work in print and on small screens.

## Inputs to gather first
- Data with units and precision rules.
- Audience and the comparisons they make.
- Print width or screen breakpoints.

## Workflow
1. Align numbers by decimal and keep units in headers.
2. Group rows with spacing or rules, not heavy boxes everywhere.
3. Use zebra striping only when rows are long or dense.
4. Highlight the key column or row sparingly.
5. Plan how the table breaks across pages or scrolls.
6. Check totals and rounding against source data.

## Quality checks
- [ ] Numbers compare cleanly down each column.
- [ ] Headers repeat when the table breaks pages.
- [ ] Highlighted cells mean one clear thing.
- [ ] Small-screen version keeps row identity visible.

## Pitfalls
- Centered numbers that cannot be compared.
- Gridlines around every cell creating noise.
- Truncated labels with no explanation.

## Deliverable
Table style spec, print proof, and responsive behavior notes.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.
