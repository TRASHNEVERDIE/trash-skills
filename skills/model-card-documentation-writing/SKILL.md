---
name: model-card-documentation-writing
description: Write model cards documenting intended use, training data, performance by subgroup, limitations, and maintenance.
---

# Model Card Documentation Writing

Write model cards documenting intended use, training data, performance by subgroup, limitations, and maintenance.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A model ships to other teams/users
- Capabilities are oversold
- Limitations and biases are undocumented

## Workflow
1. **State intended use.** Primary uses, out-of-scope uses, users, decision stakes.
   - Note the inputs and assumptions used here before moving on.
2. **Describe training data.** Sources, period, size, labelling, known gaps and biases.
   - Save the evidence for this step where a reviewer can find it.
3. **Report performance honestly.** Metrics overall and by relevant subgroups, with evaluation data description.
   - If this step fails, stop and fix it rather than working around it.
4. **List limitations and risks.** Failure modes, populations/contexts where performance drops, misuse risks.
   - Compare the output against the previous step for unexplained jumps.
5. **Give operating guidance.** Thresholds, human oversight, monitoring metrics, retraining triggers.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Record provenance.** Model version, code/data versions, owners, contact, change history.
   - Flag anything surprising here instead of smoothing it over.
7. **Keep card living.** Update on retrain, incident, or new evaluation; archive prior versions.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Out-of-scope uses explicit.
- [ ] Subgroup performance reported.
- [ ] Limitations and failure modes listed.
- [ ] Version and owners recorded.

## Pitfalls
- Marketing copy instead of evidence.
- Overall metric hiding subgroup gaps.
- Card written once, never updated.
- Training data provenance omitted.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
