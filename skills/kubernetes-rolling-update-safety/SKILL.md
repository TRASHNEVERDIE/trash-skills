---
name: kubernetes-rolling-update-safety
description: Make Kubernetes rolling updates safe with readiness gates, surge settings, and rollback triggers.
---

# Kubernetes Rolling Update Safety

Make Kubernetes rolling updates safe with readiness gates, surge settings, and rollback triggers.

## When to use

- Deploys cause downtime or bad version reaches all pods.
- Tuning Deployment strategy.

## Workflow

1. Set maxUnavailable=0 and maxSurge=1 (or 25%) for zero-downtime when capacity allows.
2. Readiness probe must reflect real ability to serve, including warmup and dependency checks.
3. Add PodDisruptionBudget so voluntary disruptions keep minimum available.
4. Automate rollback on error-rate or latency SLO burn during rollout window.
5. Ensure app handles SIGTERM gracefully: stop accepting, drain in-flight, then exit within grace period.
6. Test rollback with kubectl rollout undo in staging before needing it in production.

## Example

```text
strategy: { type: RollingUpdate, rollingUpdate: { maxUnavailable: 0, maxSurge: 1 } }
```

## Quality checks

- [ ] maxUnavailable appropriate for capacity.
- [ ] Graceful shutdown verified.
- [ ] PDB in place.
- [ ] Rollback tested.

## Pitfalls

- Readiness probe that always returns 200.
- Killing connections on SIGTERM instantly.
- Surge exceeding node capacity causing stuck rollout.
- No automated halt on bad metrics.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
