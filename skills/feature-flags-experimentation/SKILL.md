---
name: feature-flags-experimentation
description: Release safely with feature flags, gradual rollouts, kill switches, and experiment hygiene.
---

# Feature Flags and Experimentation

Release safely with feature flags, gradual rollouts, kill switches, and experiment hygiene.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Deploys should decouple from releases.
- Risky features need instant rollback.
- Experiments need clean assignment.
- Stale flags accumulate as debt.

## Workflow

1. **Flag by purpose.** Release, experiment, ops kill switch, each with an owner.
2. **Roll out gradually.** Percentage ramps with metrics checked at each step.
3. **Default safely.** Flag service down means the safe variant, never a crash.
4. **Assign experiments consistently.** Stable hashing so users do not flip groups.
5. **Remove flags after launch.** Cleanup ticket created when the flag is created.
6. **Audit flag changes.** Who flipped production, when, and why, all logged.
7. **Test both variants.** CI covers flag-on and flag-off paths for critical flows.

## Example

```typescript
if (flags.isEnabled("new-checkout", { userId })) {
  return renderNewCheckout();
}
return renderLegacyCheckout();
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Flags with no owner or removal date.
- Experiment groups flipping between visits.
- Flag defaults that enable risky paths.
- Nested flags creating untestable combinations.
- Kill switches nobody has ever tested.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
