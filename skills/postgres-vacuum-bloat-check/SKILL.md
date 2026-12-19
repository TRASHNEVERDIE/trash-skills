---
name: postgres-vacuum-bloat-check
description: Diagnose PostgreSQL table and index bloat and tune autovacuum for update-heavy tables.
---

# Postgres Vacuum Bloat Check

Diagnose PostgreSQL table and index bloat and tune autovacuum for update-heavy tables.

## When to use

- Tables grow despite stable row counts or queries slow after heavy updates.
- Autovacuum seems to lag on hot tables.

## Workflow

1. Check n_dead_tup, last_autovacuum, and autovacuum_count in pg_stat_user_tables for the suspect tables.
2. Estimate bloat via pgstattuple on a sample or compare relpages against expected live tuples; confirm before acting.
3. Look for long-running transactions or idle-in-transaction sessions holding xmin and preventing cleanup.
4. Tune per-table autovacuum_vacuum_scale_factor lower (e.g. 0.05) for large hot tables instead of global changes.
5. Use VACUUM (not FULL) routinely; reserve VACUUM FULL or pg_repack for proven severe bloat with a maintenance window.
6. Re-measure size and dead tuples after a cycle and set an alert on dead-tuple ratio.

## Example

```text
ALTER TABLE events SET (autovacuum_vacuum_scale_factor=0.05);
```

## Quality checks

- [ ] Blocker transactions checked first.
- [ ] Per-table settings preferred over global.
- [ ] No VACUUM FULL without downtime plan.
- [ ] Dead-tuple trend monitored after change.

## Pitfalls

- Running VACUUM FULL during peak traffic and locking the table.
- Disabling autovacuum to 'save CPU'.
- Ignoring idle-in-transaction sessions from leaked connections.
- Assuming bloat without measuring.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
