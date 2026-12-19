---
name: linux-user-permission-audit
description: Audit Linux users, sudo rights, SSH keys, and file permissions on a server.
---

# Linux User Permission Audit

Audit Linux users, sudo rights, SSH keys, and file permissions on a server.

## When to use

- Hardening a server or offboarding a team member.
- Unknown accounts or sudoers entries found.

## Workflow

1. List UID 0 accounts, interactive shells in /etc/passwd, and members of sudo/wheel groups.
2. Review /etc/sudoers and sudoers.d for NOPASSWD and broad grants; justify each.
3. Audit authorized_keys per user and remove departed staff keys; check last login times.
4. Find world-writable files/dirs and setuid binaries outside expected set.
5. Check service accounts have nologin shells and own only their data directories.
6. Record audit date, removals, and schedule quarterly re-audit.

## Example

```text
getent passwd | awk -F: '$3==0'; sudo -l -U <user>
```

## Quality checks

- [ ] Only root has UID 0.
- [ ] Sudo grants justified.
- [ ] Stale keys removed.
- [ ] World-writable findings resolved.

## Pitfalls

- Shared admin account for whole team.
- NOPASSWD ALL for convenience.
- Forgotten ex-employee keys.
- chmod 777 to fix permission errors.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
