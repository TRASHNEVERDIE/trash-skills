---
name: secrets-rotation-runbook
description: Rotate application secrets and API keys with dual-credential overlap and zero downtime.
---

# Secrets Rotation Runbook

Rotate application secrets and API keys with dual-credential overlap and zero downtime.

## When to use

- Key leaked, employee departed, or rotation overdue.
- Setting up scheduled secret rotation.

## Workflow

1. Inventory where secret is used: services, CI, third parties, developer machines.
2. Create new credential alongside old; deploy services accepting/using new while old still valid.
3. Verify traffic on new credential via provider logs/metrics before revoking old.
4. Revoke old credential and monitor errors for a full business cycle.
5. Update secret manager as source of truth; never commit new value to git or chat.
6. Record rotation date, owner, next due date; automate reminder.

## Example

```text
create new key -> deploy -> verify logs -> revoke old -> monitor
```

## Quality checks

- [ ] Overlap period with both valid.
- [ ] Usage verified before revoke.
- [ ] Secret manager updated.
- [ ] Next rotation scheduled.

## Pitfalls

- Revoking old before deploy completes.
- New secret pasted in chat/ticket.
- Forgetting CI or cron copies.
- Rotating app key but not webhook signing secret.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
