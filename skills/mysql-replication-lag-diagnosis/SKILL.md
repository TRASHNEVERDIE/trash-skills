---
name: mysql-replication-lag-diagnosis
description: Diagnose MySQL replica lag from long transactions, single-threaded apply, or network and disk bottlenecks.
---

# Mysql Replication Lag Diagnosis

Diagnose MySQL replica lag from long transactions, single-threaded apply, or network and disk bottlenecks.

## When to use

- Read replicas fall behind primary during writes or batch jobs.
- Failover readiness is questioned due to lag.

## Workflow

1. Measure lag properly: Seconds_Behind_Master plus relay log position vs primary binlog position; note whether SQL or IO thread lags.
2. Check replica CPU, disk I/O wait, and whether parallel replication (replica_parallel_workers) is enabled and effective.
3. Find long or huge transactions on the primary (bulk UPDATE without chunking) that serialize apply.
4. Look for DDL, missing primary keys causing full scans on replica row apply, and lock waits from replica reads.
5. Chunk bulk writes on primary, add primary keys, tune parallel workers by logical clock, and separate analytics reads.
6. Set lag alert thresholds tied to read-your-writes needs and route critical reads to primary when lag exceeds it.

## Example

```text
SHOW REPLICA STATUS\G  -- check Replica_IO_Running, Replica_SQL_Running
```

## Quality checks

- [ ] IO vs SQL thread lag distinguished.
- [ ] Huge transactions chunked.
- [ ] Tables without PK flagged.
- [ ] Alert threshold matches product need.

## Pitfalls

- Trusting Seconds_Behind_Master alone during idle periods.
- Running heavy analytics on the replica meant for failover.
- One giant UPDATE for a backfill.
- Promoting a lagging replica without checking position.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
