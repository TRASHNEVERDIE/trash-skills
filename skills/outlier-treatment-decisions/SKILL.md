---
name: outlier-treatment-decisions
description: Decide whether outliers are errors, rare real events, or signal, and treat them transparently in analysis and models.
---

# Outlier Treatment Decisions

Decide whether outliers are errors, rare real events, or signal, and treat them transparently in analysis and models.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A few extreme values dominate averages
- A model is skewed by anomalies
- Fraud or vips hide in tails

## Workflow
1. **Detect with context.** Use domain ranges, IQR or z-scores within segments, and time plots; global cutoffs mislabel segments.
   - Note the inputs and assumptions used here before moving on.
2. **Classify each extreme.** Data error, measurement artifact, rare legitimate event, or the phenomenon under study.
   - Save the evidence for this step where a reviewer can find it.
3. **Verify against source.** Trace top outliers to raw records; unit errors (cents vs dollars) are common.
   - If this step fails, stop and fix it rather than working around it.
4. **Choose treatment per class.** Correct errors, cap/winsorize for robust estimates, keep and model separately if real.
   - Compare the output against the previous step for unexplained jumps.
5. **Use robust summaries.** Median and trimmed means beside means so readers see outlier influence.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Check model sensitivity.** Refit with and without treatment; report coefficient or forecast movement.
   - Flag anything surprising here instead of smoothing it over.
7. **Document decisions.** List thresholds, counts affected, and rationale in methods notes.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Outliers traced to source records.
- [ ] Treatment differs by error vs real event.
- [ ] Robust and raw summaries both shown.
- [ ] Sensitivity of conclusions reported.

## Pitfalls
- Deleting inconvenient real extremes.
- One global threshold across segments.
- Winsorizing without disclosing.
- Letting unit errors set strategy.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
