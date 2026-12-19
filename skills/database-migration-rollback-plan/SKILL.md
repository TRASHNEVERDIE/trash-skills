---
name: database-migration-rollback-plan
description: Write database migration plans with expand-contract steps and tested rollback for each change.
---

# Database Migration Rollback Plan

Write database migration plans with expand-contract steps and tested rollback for each change.

## When to use

- Schema change ships with application deploy.
- Migration is irreversible or locks large tables.

## Workflow

1. Use expand-contract: add new column/table, dual-write/backfill, switch reads, then drop old in later release.
2. Estimate lock time on production-size copy; use concurrent index builds and batched backfills.
3. Write rollback script or explicit 'roll forward only' decision with backup point before migration.
4. Make migrations idempotent or guarded so partial failure can resume safely.
5. Deploy order documented: migration before/after code, and old code compatibility window.
6. Test migration up and down on staging with realistic data volume and timing.

## Example

```text
Phase1 add column nullable -> backfill batches -> Phase2 code reads new -> Phase3 drop old
```

## Quality checks

- [ ] Expand-contract phases separated.
- [ ] Lock duration measured.
- [ ] Rollback or roll-forward decision explicit.
- [ ] Up/down tested on realistic data.

## Pitfalls

- Renaming column in same deploy as code using it.
- Backfill in one giant transaction.
- No backup/snapshot before destructive DDL.
- Migration that only works on empty DB.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
