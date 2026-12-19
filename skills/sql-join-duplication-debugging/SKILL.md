---
name: sql-join-duplication-debugging
description: Debug SQL joins that duplicate rows by checking key uniqueness, join grain, and fan-out before aggregating.
---

# Sql Join Duplication Debugging

Debug SQL joins that duplicate rows by checking key uniqueness, join grain, and fan-out before aggregating.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Row counts explode after a join
- Sums double after adding a lookup table
- A report changes with a new table

## Workflow
1. **State the grain.** Write what one output row represents, e.g. one row per order, before touching the query.
   - Note the inputs and assumptions used here before moving on.
2. **Count before and after.** Record rows and distinct keys per table and after each join, one at a time.
   - Save the evidence for this step where a reviewer can find it.
3. **Test key uniqueness.** Group each join key and list duplicates; a non-unique lookup fans out every match.
   - If this step fails, stop and fix it rather than working around it.
4. **Check many-to-many paths.** Trace orders-to-payments style paths; decide bridge or pre-aggregation.
   - Compare the output against the previous step for unexplained jumps.
5. **Pre-aggregate to grain.** Summarize the many side in a CTE before joining instead of DISTINCT-ing symptoms.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Verify join type and nulls.** Confirm inner vs left intent; count unmatched rows explicitly.
   - Flag anything surprising here instead of smoothing it over.
7. **Reconcile measures.** Compare sums pre/post join; investigate changes not explained by intended filtering.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Output grain matches stated definition.
- [ ] Distinct keys equal rows where uniqueness required.
- [ ] Totals reconcile or differences are explained.
- [ ] Unmatched and duplicate keys are counted.

## Pitfalls
- Using DISTINCT to hide fan-out while sums stay inflated.
- Joining on name or email instead of stable key.
- Aggregating after many-to-many join without pre-aggregation.
- Forgetting NULL keys never match on equality.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
