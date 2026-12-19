---
name: linux-systemd-service-authoring
description: Author systemd units with restart policy, sandboxing, resource limits, and journal logging.
---

# Linux Systemd Service Authoring

Author systemd units with restart policy, sandboxing, resource limits, and journal logging.

## When to use

- Running a custom daemon reliably on Linux.
- Service dies and nobody notices or it runs as root.

## Workflow

1. Write unit with ExecStart absolute path, WorkingDirectory, User/Group dedicated non-root account.
2. Set Restart=on-failure with RestartSec and StartLimitBurst to avoid crash loops hammering.
3. Add sandboxing: ProtectSystem=strict, PrivateTmp, NoNewPrivileges, ReadWritePaths only where needed.
4. Load secrets via EnvironmentFile with 600 permissions or systemd credentials, never in unit file in git.
5. Set MemoryMax/CPUQuota if service must not starve host; test under load.
6. systemctl daemon-reload, enable --now, then verify journalctl -u service and reboot persistence.

## Example

```text
[Service] User=app Restart=on-failure ProtectSystem=strict
```

## Quality checks

- [ ] Runs as dedicated user.
- [ ] Restart policy bounded.
- [ ] Sandbox options applied.
- [ ] Survives reboot, logs in journal.

## Pitfalls

- Running as root because permissions were easier.
- Restart=always with no backoff.
- Secrets in unit file committed to repo.
- No enable, service gone after reboot.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
