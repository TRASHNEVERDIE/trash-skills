---
name: cohort-retention-curve-reading
description: Read cohort retention curves correctly by separating cohort size, age, calendar effects, and right-censoring.
---

# Cohort Retention Curve Reading

Read cohort retention curves correctly by separating cohort size, age, calendar effects, and right-censoring.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Retention shifts after a release
- Cohorts of different sizes are compared
- Recent cohorts seem to drop faster

## Workflow
1. **Define cohort and event.** Fix entry event (signup, first purchase) and retention event and period.
   - Note the inputs and assumptions used here before moving on.
2. **Build the triangle.** Cohorts as rows, age as columns; mark not-yet-observable cells blank, never zero.
   - Save the evidence for this step where a reviewer can find it.
3. **Normalize by size.** Show percentages with cohort sizes so tiny cohorts do not look like trends.
   - If this step fails, stop and fix it rather than working around it.
4. **Compare at equal ages.** Week-4 retention only among cohorts old enough to have week 4.
   - Compare the output against the previous step for unexplained jumps.
5. **Separate calendar effects.** Dips aligned by calendar date suggest seasonality, outages, or campaigns, not age.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Read curve shape.** Steep early drop then flat suggests onboarding loss; steady slope suggests weak ongoing value.
   - Flag anything surprising here instead of smoothing it over.
7. **Segment first.** Split by channel, plan, platform; mix shift can move the blended curve alone.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Future cells are blank, not zero.
- [ ] Every percentage traces to a cohort size.
- [ ] Comparisons use equal cohort ages.
- [ ] Calendar vs age effects distinguished in write-up.

## Pitfalls
- Reading the triangle diagonal as one cohort.
- Celebrating a small noisy recent cohort.
- Changing retention definition mid-series.
- Ignoring channel or plan mix shift.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
