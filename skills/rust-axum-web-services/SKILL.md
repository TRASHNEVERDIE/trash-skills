---
name: rust-axum-web-services
description: Build Rust web services with Axum, Tokio, typed extractors, and structured error handling.
---

# Rust Axum Web Services

Build Rust web services with Axum, Tokio, typed extractors, and structured error handling.

## When to use

- The task involves rust axum web services and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Define shared state once and inject it through Axum State instead of globals or lazy statics.
2. Use typed extractors for path, query, and JSON so invalid input fails before handler logic runs.
3. Return a custom error type implementing IntoResponse with consistent status codes and bodies.
4. Layer middleware for tracing, timeouts, and request ids with tower, in a deliberate order.
5. Keep handlers async-clean: offload CPU-heavy or blocking work to spawn_blocking.
6. Pool database connections and size the pool against the database limit, not the request count.
7. Add graceful shutdown on signal so in-flight requests finish during deploys.
8. Test handlers with tower ServiceExt oneshot calls without binding a real port.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Blocking the Tokio runtime with synchronous file or CPU work in handlers.
- Unbounded request bodies that let clients exhaust memory.
- Error responses that leak internal messages to clients.
- Connection pools larger than the database can serve.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
