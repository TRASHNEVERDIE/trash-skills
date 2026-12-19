---
name: csharp-aspnet-core-apis
description: Build ASP.NET Core APIs with minimal APIs or controllers, DI, validation, and OpenAPI.
---

# Csharp Aspnet Core APIs

Build ASP.NET Core APIs with minimal APIs or controllers, DI, validation, and OpenAPI.

## When to use

- The task involves csharp aspnet core apis and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Register services with correct lifetimes: singleton for stateless, scoped per request, transient for light helpers.
2. Validate input with data annotations or FluentValidation and return problem details consistently.
3. Use async all the way down and pass CancellationToken so aborted requests stop database work.
4. Configure authentication and authorization policies per endpoint; default to requiring auth.
5. Version the API explicitly and generate OpenAPI docs that match real behavior, including error shapes.
6. Add health checks for database and downstream dependencies with separate liveness and readiness.
7. Log structured messages with scopes for request id and user id, never string-concatenated secrets.
8. Test with WebApplicationFactory integration tests against a test database.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Blocking on async code with .Result and causing thread-pool starvation.
- Scoped services captured inside singletons, leaking per-request state.
- Returning entity models with navigation properties that loop during serialization.
- Forgetting cancellation tokens so cancelled requests keep burning resources.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
