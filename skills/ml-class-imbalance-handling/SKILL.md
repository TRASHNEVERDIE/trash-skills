---
name: ml-class-imbalance-handling
description: Handle imbalanced classification with appropriate metrics, resampling, thresholds, and cost-sensitive decisions.
---

# Ml Class Imbalance Handling

Handle imbalanced classification with appropriate metrics, resampling, thresholds, and cost-sensitive decisions.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Fraud/defect/churn positives are rare
- Accuracy looks high while model catches nothing
- Alerts overwhelm teams

## Workflow
1. **Measure base rate.** Positive prevalence in train and expected production; report it with every metric.
   - Note the inputs and assumptions used here before moving on.
2. **Choose right metrics.** Precision, recall, PR-AUC, cost-weighted errors instead of accuracy.
   - Save the evidence for this step where a reviewer can find it.
3. **Split stratifiably.** Preserve prevalence in folds; time-based split if production is future data.
   - If this step fails, stop and fix it rather than working around it.
4. **Try weighting before resampling.** Class weights or focal loss often beat naive oversampling; compare honestly.
   - Compare the output against the previous step for unexplained jumps.
5. **Resample inside folds only.** SMOTE/oversampling applied to training fold to avoid leakage.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Tune threshold to capacity.** Alert volume and review capacity set operating point, not default 0.5.
   - Flag anything surprising here instead of smoothing it over.
7. **Monitor prevalence drift.** Production base rate shifts invalidate thresholds; recalibrate.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] PR metrics and base rate reported.
- [ ] Resampling inside training folds.
- [ ] Threshold set by capacity/cost.
- [ ] Prevalence drift monitored.

## Pitfalls
- Celebrating 99% accuracy on 1% positives.
- SMOTE before splitting, leaking duplicates.
- Default 0.5 threshold unexamined.
- Oversampling test set too.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
