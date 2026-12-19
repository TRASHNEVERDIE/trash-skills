---
name: unit-testing-mocking-strategies
description: Write unit tests with fakes, mocks, and seams that verify behavior without brittle coupling.
---

# Unit Testing Mocking Strategies

Write unit tests with fakes, mocks, and seams that verify behavior without brittle coupling.

## When to use

- The task involves unit testing mocking strategies and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Test behavior through public interfaces; avoid asserting private implementation details.
2. Prefer fakes and in-memory implementations over deep mock chains that mirror the code.
3. Mock only at boundaries you own: clock, network client, repository interface.
4. Arrange, act, assert with one logical assertion focus per test and descriptive names.
5. Use builders or factories for test data so each test shows only what makes it unique.
6. Cover edge cases: empty, boundary, error path, and the bug that prompted the test.
7. Keep tests deterministic: inject time and randomness, never sleep in unit tests.
8. Measure coverage to find untested branches, not as a target to game.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Mocking everything so tests pass while integration is broken.
- Tests that break on every refactor because they assert internals.
- Shared mutable fixtures making test order matter.
- Sleep-based timing tests that flake under load.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
