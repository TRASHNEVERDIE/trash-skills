---
name: feature-flag-cleanup-audit
description: Audit and remove stale feature flags to reduce code paths and testing burden.
---

# Feature Flag Cleanup Audit

Audit and remove stale feature flags to reduce code paths and testing burden.

## When to use

- Hundreds of flags, nobody knows which are live.
- Flag launched 100% months ago but code remains.

## Workflow

1. Export flag list with age, owner, rollout %, and last evaluated time.
2. Classify: launched (remove flag, keep new path), abandoned (remove both), active experiment (keep with end date).
3. Check evaluations in production; zero-eval flags are safe removal candidates.
4. Remove flag and dead branch together with tests updated; one flag per PR for reviewability.
5. For risky removals, keep flag but set 100% and monitor before code deletion.
6. Add flag creation policy: owner, expiry date required at creation.

## Example

```text
flag: new_checkout rollout=100% age=180d owner=payments -> remove
```

## Quality checks

- [ ] Owner and expiry for every flag.
- [ ] Dead branches removed with flag.
- [ ] Zero-eval flags prioritized.
- [ ] Creation policy prevents recurrence.

## Pitfalls

- Removing flag but leaving dead code.
- Deleting flag still used by mobile old versions.
- No owner, nobody dares touch it.
- Flags as permanent config without review.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
