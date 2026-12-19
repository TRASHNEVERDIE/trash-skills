---
name: ci-flaky-test-quarantine
description: Quarantine and fix flaky CI tests with detection, ownership, and expiry dates.
---

# Ci Flaky Test Quarantine

Quarantine and fix flaky CI tests with detection, ownership, and expiry dates.

## When to use

- Random CI failures erode trust and cause re-run culture.
- Same test fails intermittently on main.

## Workflow

1. Detect flakes by rerunning failed tests and tracking failure rate per test over 2 weeks.
2. Quarantine worst offenders to a non-blocking job with a ticket, owner, and expiry date (max 2 weeks).
3. Reproduce locally with repeat runs, randomized order, and time/network controls to find shared state.
4. Fix root cause: sleep-based waits, shared DB rows, timezone, unmocked network, order dependence.
5. Restore to blocking suite and monitor; flaky rate is a team metric.
6. Never allow unlimited retries to mask flakes in merge gate.

## Example

```text
for i in {1..50}; do npm test -- flaky.spec || break; done
```

## Quality checks

- [ ] Flake rate measured per test.
- [ ] Quarantine has owner and expiry.
- [ ] Root cause fixed, not retry-masked.
- [ ] Restored tests monitored.

## Pitfalls

- Deleting flaky test without replacement.
- Retries=5 hiding real race conditions.
- Quarantine forever with no ticket.
- Blaming CI infra without data.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
