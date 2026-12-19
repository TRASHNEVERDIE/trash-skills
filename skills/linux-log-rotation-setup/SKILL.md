---
name: linux-log-rotation-setup
description: Set up logrotate and journald limits so logs never fill the disk while retaining needed history.
---

# Linux Log Rotation Setup

Set up logrotate and journald limits so logs never fill the disk while retaining needed history.

## When to use

- Logs grow unbounded or rotation breaks the app.
- New service writing file logs.

## Workflow

1. Configure logrotate per app: daily or size-based, rotate count by retention need, compress, delaycompress if needed.
2. Use copytruncate only if app cannot reopen log file; prefer postrotate reload signal.
3. Cap journald with SystemMaxUse and MaxRetentionSec in journald.conf.
4. Ensure rotated logs keep correct ownership/permissions (create directive) so app can write.
5. Test with logrotate --debug and forced rotation in staging; verify app keeps logging.
6. Align retention with compliance/debug needs and ship important logs off-box.

## Example

```text
/var/log/app/*.log { daily rotate 14 compress missingok notifempty }
```

## Quality checks

- [ ] Rotation tested forced.
- [ ] Journald capped.
- [ ] Permissions preserved after rotate.
- [ ] Retention matches policy.

## Pitfalls

- copytruncate losing lines under heavy logging.
- Rotating but app writes to deleted inode.
- Keeping 365 days uncompressed on small disk.
- No off-box copy for incident forensics.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
