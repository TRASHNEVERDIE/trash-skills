---
name: sql-window-functions-analytics
description: Use SQL window functions for rankings, running totals, and cohort analysis without self-joins.
---

# SQL Window Functions Analytics

Use SQL window functions for rankings, running totals, and cohort analysis without self-joins.

## When to use

- The task involves sql window functions analytics and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Define the window explicitly: PARTITION BY for groups, ORDER BY for sequence, frame for range.
2. Use ROW_NUMBER, RANK, and DENSE_RANK deliberately; they differ exactly where ties occur.
3. Compute running totals with SUM OVER and an explicit ROWS frame to avoid peer-row surprises.
4. Use LAG and LEAD for period-over-period comparisons instead of joining the table to itself.
5. Find each group's top row with a ranked subquery or QUALIFY where supported.
6. Build moving averages with a bounded frame and decide how partial windows at edges behave.
7. Check results on a tiny hand-verified dataset before trusting the full output.
8. Index partition and order columns when window queries run over large tables repeatedly.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Forgetting the frame clause and getting cumulative results by default.
- Ranking ties handled differently than the business expects.
- Filtering on window results in the same SELECT instead of a subquery.
- Ordering by a non-unique column and getting unstable row numbers.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
