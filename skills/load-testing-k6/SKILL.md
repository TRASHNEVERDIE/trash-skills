---
name: load-testing-k6
description: Load test with k6: realistic scenarios, thresholds, and bottleneck analysis.
---

# Load Testing K6

Load test with k6: realistic scenarios, thresholds, and bottleneck analysis.

## When to use

- The task involves load testing k6 and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Model scenarios from real traffic: user journeys, think time, and peak multipliers.
2. Ramp gradually to find the knee where latency degrades, not just a pass or fail at one level.
3. Set thresholds on p95 latency and error rate so CI can gate on regressions.
4. Generate load from outside the target network segment to avoid measuring your own bottleneck.
5. Watch server metrics during the test: CPU, connections, queue depth, database saturation.
6. Use unique test data per virtual user to avoid cache and locking artifacts.
7. Run soak tests to catch leaks and connection exhaustion that short tests miss.
8. Report results with the exact build, data volume, and configuration tested.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Testing only the homepage while checkout melts under load.
- All virtual users hitting the same cached record.
- Ignoring error rates because average latency looked fine.
- Load testing production without coordination or safeguards.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
