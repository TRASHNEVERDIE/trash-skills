---
name: ab-test-sample-size-planning
description: Plan A/B test sample size and duration from baseline rate, minimum detectable effect, power, and traffic reality.
---

# Ab Test Sample Size Planning

Plan A/B test sample size and duration from baseline rate, minimum detectable effect, power, and traffic reality.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A test lacks duration estimate
- Past tests ended inconclusive
- Stakeholders want results in two days

## Workflow
1. **Fix primary metric.** One metric, baseline rate or mean/variance from recent representative data.
   - Note the inputs and assumptions used here before moving on.
2. **Set minimum detectable effect.** Smallest effect worth acting on, in business terms.
   - Save the evidence for this step where a reviewer can find it.
3. **Choose error rates.** Significance and power, typically 5% and 80%; note false-positive cost.
   - If this step fails, stop and fix it rather than working around it.
4. **Compute sample.** Two-proportion or two-mean per variant; inflate for exclusions/bots.
   - Compare the output against the previous step for unexplained jumps.
5. **Convert to duration.** Eligible daily traffic, round to whole weeks; check holidays/campaigns.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Pre-register plan.** Hypothesis, metric, sample, duration, stopping rule before launch.
   - Flag anything surprising here instead of smoothing it over.
7. **Plan readout.** Segments, guardrails, ship/iterate/kill rule decided in advance.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Baseline from recent representative data.
- [ ] Duration covers full weekly cycles.
- [ ] Stopping rule fixed pre-launch.
- [ ] Guardrails named in advance.

## Pitfalls
- Powering for huge effect to shorten test.
- Stopping early on a significant peek.
- Traffic excluding target population.
- Many variants without error adjustment.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
