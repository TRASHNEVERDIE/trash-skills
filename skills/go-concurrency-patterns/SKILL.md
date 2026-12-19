---
name: go-concurrency-patterns
description: Write safe Go concurrency with goroutines, channels, context cancellation, and race detection.
---

# Go Concurrency Patterns

Write safe Go concurrency with goroutines, channels, context cancellation, and race detection.

## When to use

- The task involves go concurrency patterns and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Start a goroutine only when you know who stops it; every goroutine needs an owner and an exit path.
2. Pass context.Context as the first parameter and honor cancellation in loops, selects, and blocking calls.
3. Use channels to transfer ownership of data and mutexes to protect shared state; do not mix both for one resource.
4. Bound worker pools with a fixed number of workers and a jobs channel instead of spawning per item.
5. Close channels from the sender side only, and never send on a channel another goroutine might close.
6. Use errgroup to run parallel subtasks and propagate the first error with cancellation of the rest.
7. Run tests with the race detector in CI; a clean run once is not proof, so include concurrent stress cases.
8. Profile with pprof before optimizing; goroutine leaks show up as steadily growing counts.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Goroutine leaks from channels nobody reads after an early return.
- Capturing loop variables by reference in goroutines on older Go versions.
- Deadlocks from unbuffered channels where sender and receiver wait on each other.
- Shared maps accessed concurrently without synchronization.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
