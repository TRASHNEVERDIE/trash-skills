---
name: funnel-conversion-diagnosis
description: Diagnose funnel drop-off by validating step definitions, segmenting converters, and sizing each leak before proposing fixes.
---

# Funnel Conversion Diagnosis

Diagnose funnel drop-off by validating step definitions, segmenting converters, and sizing each leak before proposing fixes.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Signup or checkout conversion fell
- One step loses most users
- Teams disagree where the leak is

## Workflow
1. **Freeze step definitions.** Exact event per step, order, and allowed time window between steps.
   - Note the inputs and assumptions used here before moving on.
2. **Validate instrumentation.** Check event counts vs raw logs; a missing tag mimics a conversion crash.
   - Save the evidence for this step where a reviewer can find it.
3. **Compute step and overall rates.** Step-to-step and cumulative conversion with absolute counts.
   - If this step fails, stop and fix it rather than working around it.
4. **Segment the leak.** Device, channel, geography, new vs returning, app version.
   - Compare the output against the previous step for unexplained jumps.
5. **Compare periods carefully.** Align weekdays and campaign mix; annotate releases, prices, outages.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Size the prize.** Users and revenue recovered if worst step matched historical or segment-best rate.
   - Flag anything surprising here instead of smoothing it over.
7. **Form testable hypotheses.** Each suspected cause becomes an experiment with primary metric and guardrails.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Step events fire once per user as intended.
- [ ] Counts reconcile with an independent source.
- [ ] Absolute numbers accompany percentages.
- [ ] Biggest leak sized in users, not just percent.

## Pitfalls
- Treating a tracking bug as user behaviour.
- Comparing funnels with different time windows.
- Optimizing a tiny step while main leak is upstream.
- Averaging segments with opposite trends.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
