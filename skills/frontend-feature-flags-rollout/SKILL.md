---
name: frontend-feature-flags-rollout
description: Roll out frontend features safely with feature flags, percentage ramps, kill switches, and cleanup discipline.
---

# Frontend Feature Flags Rollout

Roll out frontend features safely with feature flags, percentage ramps, kill switches, and cleanup discipline.

## When to use

- Risky UI change needs gradual exposure
- Feature must be disabled instantly if metrics drop
- A/B test needs consistent user bucketing

## Workflow

1. Define flag with owner, expiry date, default off; evaluate server-side or via config to avoid flicker for above-fold UI
2. Bucket users consistently by hashed user id (not random per load) for percentage rollout
3. Ramp 1% → 10% → 50% → 100% watching error rate, Core Web Vitals, and conversion per cohort
4. Kill switch path tested: flag off returns to old UI without deploy; ensure both code paths tested in CI
5. Log flag exposure with analytics events for experiment analysis; avoid PII in flag targeting
6. After full rollout, remove flag and dead code within expiry; stale flags audited monthly

### Example: Flag check

```
if (flags.isEnabled('new-checkout', { userId })) { renderNewCheckout(); } else { renderLegacyCheckout(); }
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Rollout ramp with metric gates at each step
- [ ] Kill switch verified before launch
- [ ] Flag and dead code removed after rollout

## Pitfalls

- Client-side flag causing layout flicker/CLS
- Random bucketing flipping user experience between visits
- Flags never cleaned up accumulating dead branches

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
