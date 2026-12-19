---
name: blue-green-deployment-plan
description: Plan blue-green deployments with traffic switching, DB compatibility, and instant rollback.
---

# Blue Green Deployment Plan

Plan blue-green deployments with traffic switching, DB compatibility, and instant rollback.

## When to use

- Releases need near-zero downtime and fast rollback.
- Deploying a risky major version.

## Workflow

1. Provision green identical to blue; deploy new version to green with production-like config.
2. Ensure DB migrations are backward compatible so blue and green can run simultaneously during switch.
3. Smoke test green on internal URL: health, critical flows, background workers paused or partitioned.
4. Switch traffic via load balancer/DNS with low TTL prepared in advance; watch error rate and latency.
5. Keep blue warm for rollback window; define rollback trigger metrics before switching.
6. Decommission or recycle old environment after window; document switch timestamps.

## Example

```text
switch LB target group blue->green; rollback = switch back
```

## Quality checks

- [ ] Migration compatible both versions.
- [ ] Smoke tests on green pass.
- [ ] Rollback trigger predefined.
- [ ] Blue kept during window.

## Pitfalls

- Destructive migration before switch.
- Workers double-processing jobs from both colors.
- DNS TTL hours long on switch day.
- Deleting blue immediately after switch.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
