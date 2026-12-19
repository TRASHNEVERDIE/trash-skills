---
name: postgres-connection-pool-sizing
description: Size PostgreSQL connection pools (PgBouncer or app pools) from concurrency, query time, and database limits.
---

# Postgres Connection Pool Sizing

Size PostgreSQL connection pools (PgBouncer or app pools) from concurrency, query time, and database limits.

## When to use

- Too many connections, connection timeouts, or idle connections pile up.
- Scaling app replicas behind one database.

## Workflow

1. Count total demand: replicas x pool size per process, including workers, cron, and admin tools.
2. Measure average query duration and concurrency; use Little's Law (concurrency = throughput x latency) to estimate needed active connections.
3. Cap database active connections near CPU cores x 2-4 for OLTP; more usually adds context switching, not throughput.
4. Put PgBouncer in transaction mode for stateless apps; check for session features (prepared statements, LISTEN) that break it.
5. Set pool timeouts and queue limits so overload fails fast with a clear error instead of cascading latency.
6. Load test at expected peak and watch pg_stat_activity wait events and pool wait queue length.

## Example

```text
pool_mode=transaction  default_pool_size=20  max_client_conn=500
```

## Quality checks

- [ ] Total connections across all services inventoried.
- [ ] Pool timeouts explicit.
- [ ] Transaction vs session mode choice justified.
- [ ] Peak load test shows bounded wait queue.

## Pitfalls

- Setting pool=100 on every replica by default.
- No timeout, so requests queue forever.
- Ignoring background workers in the count.
- Raising max_connections instead of pooling.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
