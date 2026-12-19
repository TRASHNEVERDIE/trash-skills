---
name: java-spring-boot-apis
description: Build Spring Boot REST APIs with layered design, validation, security, and test slices.
---

# Java Spring Boot APIs

Build Spring Boot REST APIs with layered design, validation, security, and test slices.

## When to use

- The task involves java spring boot apis and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Separate controller, service, and repository layers; controllers translate HTTP, services own transactions.
2. Validate request DTOs with Bean Validation annotations and return field errors in a consistent format.
3. Use constructor injection everywhere so dependencies are explicit and tests need no reflection tricks.
4. Configure Spring Security with explicit matchers per route and method-level checks for sensitive actions.
5. Map entities to DTOs at the boundary so lazy-loading and internal fields never reach JSON output.
6. Handle exceptions centrally with ControllerAdvice mapping domain errors to problem details.
7. Write slice tests for controllers and repositories, plus a few full integration tests with Testcontainers.
8. Externalize configuration per environment and fail fast when required properties are missing.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Field injection hiding dependencies and complicating tests.
- Returning JPA entities directly and triggering lazy-load explosions in serialization.
- permitAll left on sensitive endpoints during development and shipped.
- Transactions spanning remote calls, holding connections hostage.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
