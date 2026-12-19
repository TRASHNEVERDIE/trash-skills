---
name: python-asyncio-concurrency
description: Design and debug Python asyncio programs with tasks, queues, timeouts, and structured cancellation.
---

# Python Asyncio Concurrency

Design and debug Python asyncio programs with tasks, queues, timeouts, and structured cancellation.

## When to use

- The task involves python asyncio concurrency and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Map every blocking call first; move CPU work to a process pool and blocking I/O to a thread pool so the event loop never stalls.
2. Model concurrency with asyncio.TaskGroup so child tasks are awaited together and one failure cancels siblings predictably.
3. Bound parallelism with a Semaphore sized to the downstream limit, not to the number of items you happen to have.
4. Use asyncio.Queue between producers and consumers and signal completion with queue.join instead of sleep polling.
5. Wrap every external await in asyncio.timeout and decide per call whether a timeout means retry, fallback, or fail.
6. Make cancellation safe: catch CancelledError only to clean up, then re-raise it so callers see the cancellation.
7. Protect shared state with asyncio.Lock only around the smallest critical section; never hold it across unrelated awaits.
8. Test with a fake clock or short timeouts and assert no task is left pending after the main coroutine returns.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Calling time.sleep or requests inside a coroutine, which freezes every other task.
- Creating tasks with create_task and never awaiting them, so exceptions vanish silently.
- Unbounded fan-out that overwhelms an API or database connection pool.
- Swallowing CancelledError, which breaks timeouts and graceful shutdown.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
