---
name: postgres-slow-query-triage
description: Triage slow PostgreSQL queries using EXPLAIN ANALYZE, pg_stat_statements, and wait events before changing indexes or code.
---

# Postgres Slow Query Triage

Triage slow PostgreSQL queries using EXPLAIN ANALYZE, pg_stat_statements, and wait events before changing indexes or code.

## When to use

- An endpoint or job slowed down and the database is suspected.
- pg_stat_statements shows high mean time or total time for a query.

## Workflow

1. Capture the exact query with representative parameters; note frequency, mean/p95 time, and rows returned from pg_stat_statements, not just one anecdotal run.
2. Run EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) in a safe environment; compare estimated vs actual rows at each node to find planner misestimates.
3. Identify the dominant cost: seq scan on large table, nested loop explosion, sort/hash spill to disk, or I/O wait; check shared read vs hit buffers.
4. Check table stats freshness with pg_stats and last ANALYZE time; stale stats after bulk loads often explain bad plans.
5. Test one change at a time: rewritten predicate, added index, or increased work_mem for that session only, then re-run the same EXPLAIN.
6. Record before/after timings with identical parameters and cache state noted; ship only if total time and buffers both improve.

## Example

```text
EXPLAIN (ANALYZE, BUFFERS) SELECT ... WHERE user_id=$1 AND created_at>$2;
```

## Quality checks

- [ ] Plan compared with same parameters and data volume.
- [ ] Estimated vs actual rows explained, not ignored.
- [ ] No index added without write-cost consideration.
- [ ] Improvement verified over multiple runs, not one warm-cache run.

## Pitfalls

- Running EXPLAIN ANALYZE on a destructive query in production without a transaction rollback.
- Adding indexes for every slow query and bloating writes.
- Tuning work_mem globally to fix one sort.
- Trusting a plan from a tiny dev database.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
