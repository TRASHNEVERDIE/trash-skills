---
name: anomaly-detection-operations
description: Spot unusual operational signals while keeping alert fatigue under control.
---

# Anomaly Detection for Operations

Spot unusual operational signals while keeping alert fatigue under control.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Daily metrics spike or dip and someone must judge if it matters
- Manual checking of dashboards eats the morning
- Alerts fire so often the team ignores them

## Workflow

1. Pick signals tied to action: failed payments, error rate, stock-outs
2. Baseline by hour-of-week to respect daily and weekly rhythms
3. Use robust statistics (median, MAD) so past incidents do not poison limits
4. Tier alerts: page now, review today, log only
5. Attach context to each alert: expected range, recent change, likely owners
6. Track precision: what share of alerts led to action, reviewed monthly
7. Retune thresholds after genuine process changes, with a changelog

## Quality checks

- [ ] Every alert names an owner and a first check
- [ ] False-positive rate is measured, not guessed
- [ ] Known events (launches, holidays) can be annotated
- [ ] Detection delay is tested with injected examples

## Pitfalls

- Alerting on raw counts during growth
- One global threshold for unlike segments
- Tuning on the incident you are trying to catch
- No feedback loop, so noise grows forever

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.
