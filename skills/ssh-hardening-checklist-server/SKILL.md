---
name: ssh-hardening-checklist-server
description: Harden SSH on a Linux server with key-only auth, fail2ban, and safe lockout prevention.
---

# Ssh Hardening Checklist Server

Harden SSH on a Linux server with key-only auth, fail2ban, and safe lockout prevention.

## When to use

- New VPS exposed to internet brute force.
- Security review of remote access.

## Workflow

1. Create admin user with sudo and install key; test new session before disabling password auth.
2. Set PasswordAuthentication no, PermitRootLogin no (or prohibit-password), and allow only needed users/groups.
3. Consider non-standard port to cut noise (not security alone) and update firewall accordingly.
4. Install fail2ban or use SSH rate limiting; set MaxAuthTries low and LoginGraceTime short.
5. Keep one existing session open while restarting sshd; verify config with sshd -t first.
6. Document break-glass: provider console access if keys are lost.

## Example

```text
sshd -t && systemctl reload ssh  # keep current session open
```

## Quality checks

- [ ] Key login tested before password off.
- [ ] Root password login disabled.
- [ ] Config validated with sshd -t.
- [ ] Break-glass path documented.

## Pitfalls

- Disabling passwords before key works and locking out.
- PermitRootLogin yes with password.
- Sharing one key across team.
- No fail2ban/rate limit on public SSH.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
