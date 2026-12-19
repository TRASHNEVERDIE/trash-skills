---
name: spreadsheet-formula-error-audit
description: Audit spreadsheet formulas for errors, broken references, and silent wrong answers.
---

# Spreadsheet Formula Error Audit

Loud errors like #REF! are easy; silent errors from wrong ranges cost more. Audit both kinds.

## When to use

- Totals do not match manual checks
- Error values scattered through a sheet
- Inherited spreadsheet nobody fully understands

## Workflow

1. Use error checking to list all error cells and trace their precedents.
2. Search for #REF!, #VALUE!, and #DIV/0! across all sheets.
3. Check sum ranges include newly added rows at the edges.
4. Look for hard-coded numbers inside formulas that should be cell references.
5. Verify lookup formulas handle missing values deliberately.
6. Compare a sample of results against hand calculations.
7. Document key formulas and assumptions on a readme sheet.

## Quality checks

- All error cells resolved or explained.
- Sample totals verified independently.
- Assumptions written down for the next editor.

## Pitfalls

- Fixing the display with error-hiding wrappers instead of the cause.
- Sorting data that formulas reference by position.
- Trusting a sheet because it has no visible errors.

## Worked example

Example: a monthly total missed the last row added below the sum range, understating revenue for three months.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
