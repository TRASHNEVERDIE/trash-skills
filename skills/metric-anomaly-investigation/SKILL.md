---
name: metric-anomaly-investigation
description: Investigate a sudden metric movement by checking data pipelines, segmentation, and external events before declaring a real change.
---

# Metric Anomaly Investigation

Investigate a sudden metric movement by checking data pipelines, segmentation, and external events before declaring a real change.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A metric spikes or crashes overnight
- Leadership asks what happened
- An alert fires without context

## Workflow
1. **Confirm data first.** Pipeline freshness, row counts, late data, deploys, tracking changes.
   - Note the inputs and assumptions used here before moving on.
2. **Quantify move.** Absolute and percent vs same-weekday baseline over prior weeks.
   - Save the evidence for this step where a reviewer can find it.
3. **Segment to localize.** Platform, geography, channel, version, new vs returning.
   - If this step fails, stop and fix it rather than working around it.
4. **Check denominator.** For rates verify numerator and denominator separately.
   - Compare the output against the previous step for unexplained jumps.
5. **Correlate events.** Releases, campaigns, outages, pricing, holidays on same timeline.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Rule out mix shift.** Blended metric can move while every segment is stable; test it.
   - Flag anything surprising here instead of smoothing it over.
7. **Write verdict.** Data issue, mix shift, external event, or genuine change, with evidence and next check.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Pipeline/tracking checked first.
- [ ] Move localized or shown broad.
- [ ] Numerator and denominator verified.
- [ ] Conclusion names evidence.

## Pitfalls
- Announcing business cause before checking instrumentation.
- Comparing to yesterday amid weekday seasonality.
- Cherry-picking segment fitting a story.
- Closing without follow-up date.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
