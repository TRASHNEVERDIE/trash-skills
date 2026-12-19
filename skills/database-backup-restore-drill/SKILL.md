---
name: database-backup-restore-drill
description: Run database backup and restore drills proving RPO/RTO with timed, verified recovery.
---

# Database Backup Restore Drill

Run database backup and restore drills proving RPO/RTO with timed, verified recovery.

## When to use

- Backups exist but restore has never been tested.
- Compliance or customer asks recovery proof.

## Workflow

1. Document RPO (max data loss) and RTO (max downtime) the business actually needs.
2. Verify backup schedule, retention, encryption, and off-site/immutable copy against RPO.
3. Restore latest backup to isolated environment and time every step from decision to app serving.
4. Verify data integrity: row counts, checksums on key tables, app smoke tests against restored DB.
5. Test point-in-time recovery to a timestamp before a simulated bad migration.
6. Record drill results, gaps, and fix owners; repeat quarterly.

## Example

```text
restore to staging; SELECT count(*) FROM orders; compare with source snapshot
```

## Quality checks

- [ ] Restore timed end-to-end.
- [ ] Integrity checks pass on restored data.
- [ ] PITR tested, not just full backup.
- [ ] Drill repeated on schedule.

## Pitfalls

- Assuming backup success emails mean restorable.
- Backups only on same disk/account as DB.
- Restore needs credentials nobody can find.
- Drill on tiny dev dataset only.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
