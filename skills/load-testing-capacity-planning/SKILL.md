---
name: load-testing-capacity-planning
description: Plan load tests that find capacity limits safely with realistic traffic models and SLO thresholds.
---

# Load Testing Capacity Planning

Plan load tests that find capacity limits safely with realistic traffic models and SLO thresholds.

## When to use

- Uncertain how much traffic the system handles.
- Before launch, sale, or marketing spike.

## Workflow

1. Model traffic from analytics: peak RPS, read/write mix, payload sizes, think time, top endpoints.
2. Define SLO thresholds upfront: p95 latency, error rate, saturation point to find.
3. Test in staging scaled like production or production with safeguards and abort criteria.
4. Ramp gradually (steps with hold periods) to find knee where latency explodes.
5. Watch bottlenecks: DB connections, CPU, downstream rate limits, connection pools, queue depth.
6. Report max sustainable RPS with headroom factor and scaling actions with costs.

## Example

```text
ramp 100->500->1000 rps, hold 10m each; abort if errors>2%
```

## Quality checks

- [ ] Traffic model from real analytics.
- [ ] Abort criteria defined.
- [ ] Bottleneck identified with metrics.
- [ ] Capacity number includes headroom.

## Pitfalls

- Load testing production without warning/abort plan.
- Single endpoint hammering unrealistic cache hits.
- Testing from one IP hitting rate limits.
- Reporting peak RPS at 50% errors as capacity.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
