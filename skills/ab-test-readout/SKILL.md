---
name: ab-test-readout
description: Read an experiment result honestly, including uncertainty and guardrails.
---

# A/B Test Readout

Read an experiment result honestly, including uncertainty and guardrails.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- An A/B test finished and a ship/no-ship call is needed
- A result looks huge but the sample is small
- Stakeholders want one number without caveats

## Workflow

1. Restate the hypothesis, primary metric, and decision rule set in advance
2. Verify randomisation: split ratio, balance checks, no cross-contamination
3. Report effect size with a confidence interval, not only a p-value
4. Check guardrails: revenue, errors, complaints, latency, refunds
5. Look at pre-declared segments only; label any new segment exploratory
6. State practical significance: is the lift worth the maintenance cost?
7. Write the decision, rollout plan, and what would reverse it

## Quality checks

- [ ] Sample size and runtime cover a full weekly cycle where relevant
- [ ] No peeking-based stopping unless a sequential method was planned
- [ ] Interval and baseline are shown beside the lift
- [ ] Null results are reported as plainly as wins

## Pitfalls

- Declaring victory from a secondary metric after the primary failed
- Stopping early on a lucky spike
- Ignoring a guardrail regression
- Presenting relative lift without the baseline rate

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.
