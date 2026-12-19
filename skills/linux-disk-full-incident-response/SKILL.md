---
name: linux-disk-full-incident-response
description: Respond to Linux disk-full incidents by finding culprits safely without deleting needed data.
---

# Linux Disk Full Incident Response

Respond to Linux disk-full incidents by finding culprits safely without deleting needed data.

## When to use

- Disk at 100%, services failing to write logs or DB.
- Disk usage growing unexplained.

## Workflow

1. df -h and df -i first: distinguish space vs inode exhaustion.
2. du -xhd1 from / down the biggest branch; check journal, /var/log, docker volumes, and deleted-but-open files via lsof +L1.
3. Stop the bleeding: rotate/compress old logs, prune docker images, clear package cache; avoid deleting DB files.
4. Restart services holding deleted files to actually release space.
5. Find root cause: log without rotation, core dumps, backup accumulation, runaway app writes.
6. Add alert at 80% and a growth-rate alert; document cleanup runbook.

## Example

```text
df -h; du -xhd1 /var 2>/dev/null | sort -h; lsof +L1
```

## Quality checks

- [ ] Space vs inodes distinguished.
- [ ] Deleted-open files checked.
- [ ] Root cause fixed, not just cleanup.
- [ ] 80% alert added.

## Pitfalls

- rm -rf unknown directories in panic.
- Deleting database WAL files.
- Cleaning without stopping log source.
- No follow-up alerting.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
