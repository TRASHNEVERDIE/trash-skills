---
name: cron-job-idempotency-audit
description: Audit cron and scheduled jobs for idempotency, overlap locking, and missed-run recovery.
---

# Cron Job Idempotency Audit

Audit cron and scheduled jobs for idempotency, overlap locking, and missed-run recovery.

## When to use

- Scheduled jobs double-run, overlap, or silently stop.
- Moving cron from one server to a cluster.

## Workflow

1. Inventory every scheduled job: owner, schedule, timezone, expected duration, and side effects.
2. Add distributed lock or single-runner election so two instances never run the same job concurrently.
3. Make each run idempotent with a run key (job + scheduled time) recorded in DB; re-runs no-op safely.
4. Decide missed-run policy per job: skip, run once on recovery, or backfill each missed window.
5. Alert on absence: heartbeat expected by time X, page if missing, not only on failure.
6. Log start, end, rows affected, and run key for every execution.

## Example

```text
INSERT INTO job_runs(job,run_key) VALUES('digest','2026-01-01') ON CONFLICT DO NOTHING;
```

## Quality checks

- [ ] Overlap prevented by lock.
- [ ] Run key dedupes re-runs.
- [ ] Missed-run policy explicit.
- [ ] Missing-run alert exists.

## Pitfalls

- Cron on every replica without locking.
- Timezone-naive schedules breaking at DST.
- Job that emails customers re-running after deploy.
- No alert when job silently disappears.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
