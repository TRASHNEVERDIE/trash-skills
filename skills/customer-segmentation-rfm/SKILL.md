---
name: customer-segmentation-rfm
description: Segment customers with recency, frequency, and monetary scoring and turn segments into distinct actions.
---

# Customer Segmentation Rfm

Segment customers with recency, frequency, and monetary scoring and turn segments into distinct actions.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A shop wants targeted offers
- Everyone gets the same message
- Repeat-buyer value is unclear

## Workflow
1. **Set analysis window.** Long enough for repeat behaviour, e.g. 12 months; state it on outputs.
   - Note the inputs and assumptions used here before moving on.
2. **Compute R, F, M.** Days since last order, order count, total or average spend; document the choice.
   - Save the evidence for this step where a reviewer can find it.
3. **Score carefully.** Quintiles or business thresholds; handle frequency ties so one-order buyers stay together.
   - If this step fails, stop and fix it rather than working around it.
4. **Name by behaviour.** Champions, loyal, at-risk, hibernating; check size and revenue share each.
   - Compare the output against the previous step for unexplained jumps.
5. **Validate segments differ.** Compare response, margin, churn; merge segments behaving identically.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Attach one action each.** Distinct treatment, channel, budget rule, plus holdout to measure lift.
   - Flag anything surprising here instead of smoothing it over.
7. **Refresh on cadence.** Recompute monthly/quarterly; track migration, especially champions slipping.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Every customer in exactly one segment.
- [ ] Segment revenue shares sum to total.
- [ ] Frequency ties handled by stated rule.
- [ ] Each segment has distinct action and holdout.

## Pitfalls
- Scoring gross revenue ignoring refunds and margin.
- Whales distorting quantile cut-offs.
- Twelve segments nobody can act on differently.
- Discounting at-risk customers who need none.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
