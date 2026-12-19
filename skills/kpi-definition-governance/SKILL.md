---
name: kpi-definition-governance
description: Govern KPI definitions with owners, formulas, and change logs so the same metric means the same thing everywhere.
---

# Kpi Definition Governance

Govern KPI definitions with owners, formulas, and change logs so the same metric means the same thing everywhere.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Teams report different revenue numbers
- Dashboards disagree
- A definition changed silently

## Workflow
1. **Inventory KPIs.** Every metric, where it appears, owner, consumers.
   - Note the inputs and assumptions used here before moving on.
2. **Write definition card.** Purpose, exact formula, inclusions/exclusions, timezone, granularity, source.
   - Save the evidence for this step where a reviewer can find it.
3. **Resolve conflicts openly.** One canonical definition or rename variants like gross vs net revenue.
   - If this step fails, stop and fix it rather than working around it.
4. **Assign owner.** One person approves changes and answers questions.
   - Compare the output against the previous step for unexplained jumps.
5. **Version changes.** Effective dates; restate or annotate history so trends are not misread.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Certify dashboards.** Mark canonical ones; retire or label uncertified copies.
   - Flag anything surprising here instead of smoothing it over.
7. **Review quarterly.** Relevance, gaming, whether metric drives intended behaviour.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] One owner and canonical formula per KPI.
- [ ] Variants renamed, not silently different.
- [ ] Changes carry effective dates.
- [ ] Dashboards cite their definition.

## Pitfalls
- Defining KPI by pointing at a dashboard.
- Changing definition without restating history.
- Private team versions of revenue.
- KPIs nobody owns or reviews.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
