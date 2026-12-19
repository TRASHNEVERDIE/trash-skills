---
name: synthetic-data-generation-privacy
description: Generate synthetic data that preserves statistical utility while protecting privacy of real records.
---

# Synthetic Data Generation Privacy

Generate synthetic data that preserves statistical utility while protecting privacy of real records.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Teams need shareable test/training data
- Real data is sensitive
- Naive anonymization leaks identities

## Workflow
1. **Define use and threat model.** Who receives data, what re-identification attacks matter, utility needed.
   - Note the inputs and assumptions used here before moving on.
2. **Profile real distributions.** Marginals, correlations, rare categories the synthetic data must preserve.
   - Save the evidence for this step where a reviewer can find it.
3. **Choose generation method.** Statistical sampling, differential-privacy mechanisms, or generative models matched to risk.
   - If this step fails, stop and fix it rather than working around it.
4. **Remove direct identifiers.** Names, IDs, exact addresses never copied; quasi-identifiers generalized.
   - Compare the output against the previous step for unexplained jumps.
5. **Test privacy empirically.** Nearest-neighbour distance to real records, membership inference checks, rare-combo audit.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Test utility.** Downstream model/report results on synthetic vs real compared within tolerance.
   - Flag anything surprising here instead of smoothing it over.
7. **Document limitations.** Synthetic data labelled as such; not used for decisions requiring real records.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Re-identification checks performed.
- [ ] Utility compared vs real data.
- [ ] Rare combinations audited.
- [ ] Synthetic origin labelled.

## Pitfalls
- Shuffling columns and calling it anonymous.
- Copying rare real records verbatim.
- Utility untested, data useless.
- Synthetic data used as real evidence.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
