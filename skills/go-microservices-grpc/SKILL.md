---
name: go-microservices-grpc
description: Build Go gRPC services with protobuf contracts, deadlines, interceptors, and graceful shutdown.
---

# Go Microservices gRPC

Build Go gRPC services with protobuf contracts, deadlines, interceptors, and graceful shutdown.

## When to use

- The task involves go microservices grpc and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Design protobuf messages first, with field numbers treated as permanent once shipped to clients.
2. Evolve schemas additively: add optional fields, never renumber or repurpose existing ones.
3. Set a deadline on every client call and propagate context so slow dependencies cannot pile up goroutines.
4. Add interceptors for logging, metrics, auth, and panic recovery in one consistent chain.
5. Map domain errors to gRPC status codes deliberately and include machine-readable details where useful.
6. Implement health checking and reflection only where appropriate, and gate reflection in production.
7. Handle SIGTERM by draining in-flight RPCs with GracefulStop and a hard timeout fallback.
8. Test with bufconn in-memory listeners for fast contract tests without real ports.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Breaking clients by renaming fields or changing types in a shipped proto.
- Calls without deadlines that hang forever behind a sick dependency.
- Returning internal error strings that leak stack or SQL details.
- Forgetting to stop the server gracefully, dropping in-flight requests on deploy.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
