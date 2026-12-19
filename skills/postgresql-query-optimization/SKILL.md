---
name: postgresql-query-optimization
description: Optimize PostgreSQL queries with EXPLAIN ANALYZE, indexes, and statistics awareness.
---

# Postgresql Query Optimization

Optimize PostgreSQL queries with EXPLAIN ANALYZE, indexes, and statistics awareness.

## When to use

- The task involves postgresql query optimization and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Reproduce the slow query with realistic parameters and capture EXPLAIN (ANALYZE, BUFFERS) output.
2. Read the plan bottom-up: find the node with the highest actual time and row misestimates.
3. Check whether estimates are off; stale statistics need ANALYZE, skewed data may need extended statistics.
4. Add indexes that match filter and sort columns in order, and verify the planner actually uses them.
5. Prefer partial and expression indexes for common filtered or computed predicates.
6. Watch for sequential scans on big tables, nested loops with huge row counts, and sort spills to disk.
7. Rewrite correlated subqueries as joins or lateral joins when the plan shows repeated execution.
8. Re-measure after each change and keep the before and after plans in the pull request.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Adding indexes blindly until writes slow down and disk fills.
- Testing with tiny dev data where every plan looks fine.
- Ignoring row estimate errors that make the planner choose bad joins.
- Optimizing a query that runs once a day while the hot path stays slow.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
