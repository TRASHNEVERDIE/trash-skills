---
name: churn-prediction-workflow
description: Predict which customers may leave, then act helpfully rather than punitively.
---

# Churn Prediction Workflow

Predict which customers may leave, then act helpfully rather than punitively.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Subscription cancellations surprise the team
- Retention offers go to everyone, wasting margin
- Usage drops before churn and nobody watches it

## Workflow

1. Define churn precisely for your billing cycle and grace period
2. Build features only from data available before the prediction date
3. Validate on a later time period, not a random split
4. Rank by risk and expected value; a saveable mid-risk user beats a lost cause
5. Design interventions: help, plan change, pause — not dark patterns
6. Measure uplift with a holdout group that gets no intervention
7. Review false positives for fairness across customer groups

## Quality checks

- [ ] No leakage from cancellation-flow events
- [ ] Calibration checked: predicted 30% roughly means 30%
- [ ] Intervention effect measured against holdout
- [ ] Easy cancellation remains easy for everyone

## Pitfalls

- Making cancellation harder for predicted churners
- Discounting customers who would have stayed anyway
- Using protected traits as features
- Treating the score as certainty about a person

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.
