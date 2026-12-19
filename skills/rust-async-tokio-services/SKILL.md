---
name: rust-async-tokio-services
description: Build cancellable, backpressure-aware async Rust services with Tokio tasks, channels, and timeouts.
---

# Rust Async Services with Tokio

Build cancellable, backpressure-aware async Rust services with Tokio tasks, channels, and timeouts.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A network service must handle many concurrent connections.
- Background jobs need graceful shutdown.
- CPU work blocks the async runtime.
- Channel queues grow without bound.

## Workflow

1. **Bound concurrency.** Use a semaphore around downstream calls instead of spawning unbounded tasks.
2. **Make cancellation explicit.** Select on a shutdown token in every long loop.
3. **Separate blocking work.** Move CPU or sync IO to spawn_blocking with a bounded pool.
4. **Apply timeouts.** Wrap external calls so one slow peer cannot pin a task forever.
5. **Use bounded channels.** Choose capacity deliberately and decide drop, block, or error on full.
6. **Propagate context.** Pass request IDs through tracing spans, not global state.
7. **Test cancellation.** Abort mid-operation and assert resources and locks are released.

## Example

```rust
let permit = sem.acquire().await?;
tokio::select! {
  _ = shutdown.cancelled() => return Ok(()),
  r = tokio::time::timeout(limit, fetch(url)) => r??,
}
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Spawning a task per item with no limit.
- Holding a MutexGuard across an await point.
- Ignoring JoinHandle errors from spawned tasks.
- Using unbounded channels as a memory leak in disguise.
- Blocking the runtime with sync file or CPU work.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
