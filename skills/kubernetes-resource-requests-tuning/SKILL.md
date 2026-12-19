---
name: kubernetes-resource-requests-tuning
description: Tune Kubernetes CPU/memory requests and limits from real usage to stop throttling and OOMKills.
---

# Kubernetes Resource Requests Tuning

Tune Kubernetes CPU/memory requests and limits from real usage to stop throttling and OOMKills.

## When to use

- Pods throttled, OOMKilled, or nodes underutilized.
- Setting resources for a new service.

## Workflow

1. Pull 7-14 days of usage (metrics-server/Prometheus): p95 CPU, peak memory per container.
2. Set memory request near typical peak, limit above peak with headroom; memory is incompressible.
3. Set CPU request for scheduling fairness; consider no CPU limit to avoid throttling if noisy-neighbor risk acceptable.
4. Use VPA in recommendation mode first; do not auto-apply without review.
5. Load test at 2x expected traffic and watch throttling metrics (container_cpu_cfs_throttled).
6. Revisit after major releases; resource settings rot as traffic grows.

## Example

```text
resources: { requests: {cpu: 250m, memory: 256Mi}, limits: {memory: 512Mi} }
```

## Quality checks

- [ ] Requests from measured usage, not guesses.
- [ ] Memory limit headroom above peak.
- [ ] Throttling checked under load.
- [ ] Review cadence set.

## Pitfalls

- Copying resources from another service.
- Memory limit below working set.
- CPU limit causing throttling at low usage.
- Requests so high pods cannot schedule.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
