---
name: postgres-index-design-review
description: Review PostgreSQL index proposals for column order, selectivity, partial predicates, and write overhead.
---

# Postgres Index Design Review

Review PostgreSQL index proposals for column order, selectivity, partial predicates, and write overhead.

## When to use

- Adding an index to fix a slow query or unique constraint.
- Auditing unused or duplicate indexes before a release.

## Workflow

1. Write down the queries the index must serve, including equality, range, sort, and join columns in that priority order.
2. Check selectivity: equality columns first, then range/sort column; avoid leading with low-cardinality booleans unless combined.
3. Consider partial index WHERE clause for hot subsets (e.g. status='pending') and expression indexes for lower(email) style lookups.
4. Estimate size with pg_relation_size on a comparable index and weigh INSERT/UPDATE cost on write-heavy tables.
5. Create with CREATE INDEX CONCURRENTLY in production and monitor progress; never block writes with a plain build on a busy table.
6. After deploy, verify index scans in pg_stat_user_indexes and drop superseded indexes only after a full traffic cycle.

## Example

```text
CREATE INDEX CONCURRENTLY idx_orders_user_created ON orders(user_id, created_at DESC);
```

## Quality checks

- [ ] Column order matches query predicates.
- [ ] Concurrent build used on live tables.
- [ ] Unused/duplicate indexes identified via stats.
- [ ] Rollback is a simple DROP INDEX CONCURRENTLY.

## Pitfalls

- Indexing every column individually instead of one composite.
- Forgetting NULLS ordering for ORDER BY ... DESC queries.
- Keeping indexes that no query uses.
- Building indexes inside a transaction block with CONCURRENTLY.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
