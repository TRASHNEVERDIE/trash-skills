---
name: vitest-unit-testing
description: Write fast Vitest suites with mocking, fake timers, coverage gates, and watch-mode discipline.
---

# Vitest Unit Testing

Write fast Vitest suites with mocking, fake timers, coverage gates, and watch-mode discipline.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A Vite project needs unit tests.
- Mocks are brittle or overused.
- Timers and dates make tests flaky.
- Coverage numbers hide weak assertions.

## Workflow

1. **Test behaviour, not implementation.** Assert outputs and effects, not internals.
2. **Mock at boundaries.** Network, clock, and storage, never the unit under test.
3. **Use fake timers for time logic.** Advance clocks instead of sleeping.
4. **Name tests as specifications.** Should reject expired tokens reads as documentation.
5. **Set coverage thresholds per folder.** Critical logic higher than glue code.
6. **Keep watch mode fast.** Related-test runs on save, full suite in CI.
7. **Snapshot sparingly.** Small, reviewed snapshots only where shape is the point.

## Example

```typescript
vi.useFakeTimers();
const p = scheduleReminder(60_000);
vi.advanceTimersByTime(60_000);
await expect(p).resolves.toBe("sent");
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Mocking everything until tests prove nothing.
- Real timers and sleeps causing flakiness.
- Giant snapshots nobody reviews.
- Tests sharing mutable state between cases.
- Coverage chased instead of assertions.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
