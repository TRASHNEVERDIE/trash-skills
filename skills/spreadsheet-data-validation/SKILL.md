---
name: spreadsheet-data-validation
description: Build spreadsheets that resist bad input and explain themselves.
---

# Spreadsheet Data Validation

Build spreadsheets that resist bad input and explain themselves.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Shared sheets fill with inconsistent entries
- Formulas break when rows are inserted
- Nobody knows which cells are safe to edit

## Workflow

1. Separate input, calculation, and output areas with colour conventions
2. Add dropdowns and validation rules for categories and dates
3. Protect formula cells; leave inputs unlocked
4. Use structured tables and named ranges over fragile cell references
5. Add checks: totals cross-foot, counts reconcile, flags for blanks
6. Write a README tab: purpose, owner, update steps
7. Keep a dated backup before structural changes

## Quality checks

- [ ] Invalid entries are blocked or flagged
- [ ] Formulas survive sorting and new rows
- [ ] A new user can update it from the README
- [ ] Check cells show pass/fail at a glance

## Pitfalls

- Colour as the only documentation
- Hard-coded numbers buried inside formulas
- Merging cells in data ranges
- One giant sheet doing five jobs

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.
