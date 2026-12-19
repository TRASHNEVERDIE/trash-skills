---
name: python-fastapi-production-apis
description: Build production FastAPI services with typed schemas, dependency injection, auth boundaries, and observability.
---

# Python Fastapi Production APIs

Build production FastAPI services with typed schemas, dependency injection, auth boundaries, and observability.

## When to use

- The task involves python fastapi production apis and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Define request and response models with Pydantic and keep them separate from database models so internal fields never leak.
2. Split routers by resource and keep handlers thin: parse input, call a service function, return a typed response.
3. Use dependencies for database sessions, current user, and pagination so cross-cutting logic is testable and reused.
4. Return consistent error shapes through exception handlers; map domain errors to status codes in one place.
5. Make list endpoints paginate with a stable sort key and a maximum page size enforced server-side.
6. Add health and readiness endpoints that check real dependencies without exposing internal details.
7. Log a request id on every line and include it in error responses so support can trace a failure.
8. Write tests with TestClient or httpx AsyncClient covering auth failure, validation failure, and the happy path.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Returning ORM objects directly and accidentally exposing password hashes or internal flags.
- Doing blocking database or file work inside async handlers.
- Accepting unbounded page sizes that let one request scan a whole table.
- Putting business rules inside route handlers, making them impossible to reuse or unit test.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
