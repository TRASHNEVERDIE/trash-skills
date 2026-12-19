---
name: end-to-end-testing-playwright
description: Build reliable Playwright end-to-end tests with locators, fixtures, and trace debugging.
---

# End To End Testing Playwright

Build reliable Playwright end-to-end tests with locators, fixtures, and trace debugging.

## When to use

- The task involves end to end testing playwright and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Select elements by role, label, and text the way users perceive them, not fragile CSS paths.
2. Use web-first assertions that auto-wait instead of fixed sleeps.
3. Isolate tests with fresh contexts and seeded data through APIs, not shared UI setup.
4. Capture traces, screenshots, and video on failure so CI failures are debuggable without reruns.
5. Mock only third-party services at the network layer; keep your own stack real.
6. Run shards in parallel and quarantine flaky tests with an owner and a fix deadline.
7. Cover critical user journeys deeply and leave edge cases to unit and integration tests.
8. Test on the browsers your users actually use, weighted by analytics.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Fixed sleeps making suites slow and still flaky.
- One mega-test covering everything that fails without localizing the bug.
- Selectors tied to styling classes that change in redesigns.
- Shared test accounts causing collisions in parallel runs.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
