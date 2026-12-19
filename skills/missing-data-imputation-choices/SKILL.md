---
name: missing-data-imputation-choices
description: Choose missing-data treatments by diagnosing why values are missing and testing sensitivity of conclusions.
---

# Missing Data Imputation Choices

Choose missing-data treatments by diagnosing why values are missing and testing sensitivity of conclusions.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A dataset has gaps in key fields
- Dropping rows loses half the sample
- A model rejects nulls

## Workflow
1. **Map missingness.** Percent missing per column, per segment, over time; patterns often reveal collection bugs.
   - Note the inputs and assumptions used here before moving on.
2. **Diagnose mechanism.** Missing completely at random, at random given observables, or not at random (e.g. high earners skip income).
   - Save the evidence for this step where a reviewer can find it.
3. **Fix collection first.** If a form or sensor caused gaps, repair source and mark affected period.
   - If this step fails, stop and fix it rather than working around it.
4. **Choose treatment.** Complete-case, mean/median, group-conditional, regression, or multiple imputation matched to mechanism and stakes.
   - Compare the output against the previous step for unexplained jumps.
5. **Add missingness indicators.** Where absence itself predicts outcome, flag it instead of only filling values.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Never impute the target carelessly.** Training labels imputed from features leak and fabricate performance.
   - Flag anything surprising here instead of smoothing it over.
7. **Sensitivity-check conclusions.** Compare results under at least two treatments; report if decisions change.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Missingness mapped by segment and time.
- [ ] Mechanism hypothesis stated.
- [ ] Conclusions tested under alternative treatment.
- [ ] Imputed values flagged in dataset.

## Pitfalls
- Mean-filling everything by default.
- Dropping rows when missingness is systematic.
- Imputing before train/test split, leaking test data.
- Hiding imputation from report readers.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
