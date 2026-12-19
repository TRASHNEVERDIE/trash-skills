---
name: funnel-conversion-analysis
description: Find where people drop out of a multi-step process and size each leak.
---

# Funnel Conversion Analysis

Find where people drop out of a multi-step process and size each leak.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Signups, checkout, or applications stall somewhere unknown
- A redesign needs a before/after step comparison
- Teams argue about which step to fix first

## Workflow

1. Define ordered steps with one clear event and timestamp each
2. Use a fixed observation window so late converters are handled fairly
3. Count unique people per step, not raw events
4. Report step conversion and end-to-end conversion separately
5. Segment by device, source, and new vs returning before concluding
6. Inspect drop-off samples qualitatively: errors, slow pages, confusing copy
7. Rank fixes by users recovered if the step matched its best segment

## Quality checks

- [ ] Steps cannot be skipped in counting logic, or skips are explicit
- [ ] Bots and internal test accounts are excluded and noted
- [ ] Window and timezone are stated
- [ ] Step counts decrease monotonically or anomalies are explained

## Pitfalls

- Mixing event counts with people counts
- Blaming copy when tracking broke
- Optimising a tiny step while a huge leak sits upstream
- Changing step definitions mid-comparison

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.
