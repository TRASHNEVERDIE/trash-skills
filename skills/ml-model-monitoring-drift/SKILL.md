---
name: ml-model-monitoring-drift
description: Watch a deployed model for data drift, decay, and silent failure.
---

# ML Model Monitoring and Drift

Watch a deployed model for data drift, decay, and silent failure.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- A model launched months ago and nobody checks it
- Inputs changed after a product update
- Performance complaints arrive before metrics move

## Workflow

1. Log inputs, predictions, and versions for every decision
2. Track input distributions vs training baseline weekly
3. Track outcome metrics when labels arrive, with delay accounted
4. Alert on missing or malformed inputs before accuracy drops
5. Slice performance by segment, region, and device
6. Set retrain triggers in advance: schedule, drift threshold, or error budget
7. Keep a rollback model and a kill switch tested, not theoretical

## Quality checks

- [ ] Dashboards show volume beside every rate
- [ ] Label delay is stated on performance charts
- [ ] Someone owns each alert with a runbook
- [ ] Rollback has been rehearsed

## Pitfalls

- Monitoring accuracy only, months late
- Retraining on unlabelled drifted data blindly
- Averaging away a failing segment
- No logs, so incidents cannot be reconstructed

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.
