---
name: data-cleaning-audit
description: Audit a messy dataset before analysis, documenting every fix so results stay reproducible.
---

# Data Cleaning Audit

Audit a messy dataset before analysis, documenting every fix so results stay reproducible.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- A CSV or export arrives with duplicates, blanks, or odd codes
- Numbers in two reports disagree and nobody knows why
- You must hand data to someone else with confidence

## Workflow

1. Freeze the raw file read-only; work only on a copy with a dated name
2. Profile each column: type, missing share, unique count, min/max, top values
3. Check duplicates on the true key, not on whole rows alone
4. Standardise dates, units, casing, and category spellings with a mapping table
5. Flag impossible values (negative ages, future orders) instead of silently deleting
6. Log every change: rule, rows affected, reason, and who approved it
7. Re-run totals before/after and explain any movement in plain language

## Quality checks

- [ ] Row count reconciles from raw to clean with reasons for each drop
- [ ] No silent coercion: text-turned-numbers are listed
- [ ] A second person can replay the cleaning from the log
- [ ] Missingness is reported per column, not hidden

## Pitfalls

- Deleting outliers because they look inconvenient
- Cleaning the only copy of the raw data
- Merging categories that mean different things locally
- Treating blank, zero, and 'unknown' as identical

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.
