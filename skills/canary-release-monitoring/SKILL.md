---
name: canary-release-monitoring
description: Run canary releases with progressive traffic, SLO comparison, and automatic halt criteria.
---

# Canary Release Monitoring

Run canary releases with progressive traffic, SLO comparison, and automatic halt criteria.

## When to use

- New version risk should be exposed to small traffic first.
- Feature affects payments or core flows.

## Workflow

1. Route 1-5% traffic to canary, ideally consistent users to avoid flip-flopping experience.
2. Compare canary vs baseline: error rate, p95 latency, and business metric (conversion, success).
3. Define halt criteria numerically before starting (e.g. error rate +0.5pp for 5 minutes).
4. Progress 5->25->50->100% with bake time at each step covering peak pattern.
5. Ensure feature flags/kill switch can disable new behavior without redeploy.
6. Log canary decisions and metrics snapshot for post-release review.

## Example

```text
canary 5% for 30m: errors 0.12% vs baseline 0.10% -> proceed
```

## Quality checks

- [ ] Halt criteria numeric and pre-agreed.
- [ ] Baseline comparison dashboards ready.
- [ ] Kill switch tested.
- [ ] Bake time covers real traffic.

## Pitfalls

- Canary to internal users only and calling it validated.
- No baseline, judging absolute numbers.
- Jumping 5% to 100% in minutes.
- Canary without rollback automation.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
