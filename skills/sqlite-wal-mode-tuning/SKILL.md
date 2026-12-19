---
name: sqlite-wal-mode-tuning
description: Tune SQLite WAL mode, synchronous settings, and checkpointing for embedded and small-server workloads.
---

# Sqlite Wal Mode Tuning

Tune SQLite WAL mode, synchronous settings, and checkpointing for embedded and small-server workloads.

## When to use

- SQLite database has writer contention or slow commits.
- Shipping an app or edge service with local SQLite storage.

## Workflow

1. Enable WAL with PRAGMA journal_mode=WAL and confirm readers no longer block the single writer.
2. Choose synchronous=NORMAL for WAL as a durability/performance balance; document the power-loss window explicitly.
3. Set busy_timeout (e.g. 5000ms) so brief writer contention retries instead of erroring.
4. Tune wal_autocheckpoint and run periodic PRAGMA wal_checkpoint(TRUNCATE) in maintenance so the -wal file cannot grow unbounded.
5. Keep transactions short and batch writes; one transaction per row is the classic SQLite slowdown.
6. Test crash recovery by killing the process mid-write in staging and verifying integrity_check passes.

## Example

```text
PRAGMA journal_mode=WAL; PRAGMA synchronous=NORMAL; PRAGMA busy_timeout=5000;
```

## Quality checks

- [ ] WAL and synchronous choices documented.
- [ ] busy_timeout set on every connection.
- [ ] Checkpoint strategy prevents unbounded WAL.
- [ ] Crash test passed.

## Pitfalls

- Using WAL on a network filesystem.
- Forgetting -wal/-shm files in backups.
- Long read transactions blocking checkpoints.
- Assuming multiple writers scale.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
