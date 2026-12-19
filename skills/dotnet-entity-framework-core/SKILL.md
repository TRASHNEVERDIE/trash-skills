---
name: dotnet-entity-framework-core
description: Use EF Core efficiently: query shaping, tracking control, migrations, and concurrency handling.
---

# Dotnet Entity Framework Core

Use EF Core efficiently: query shaping, tracking control, migrations, and concurrency handling.

## When to use

- The task involves dotnet entity framework core and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Project to DTOs with Select for read queries instead of loading full entities you will discard.
2. Use AsNoTracking for read-only queries and tracking only when you intend to save changes.
3. Eager load with Include deliberately and check generated SQL for cartesian explosions on collections.
4. Add indexes for foreign keys and common filters through model configuration, verified against query plans.
5. Handle optimistic concurrency with rowversion tokens and translate conflicts into clear user messages.
6. Review every migration before applying it; scaffolded SQL can drop columns you meant to rename.
7. Batch saves and avoid SaveChanges inside loops; use bulk operations for large imports.
8. Log slow queries in development and fix them before they become production incidents.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- N+1 queries from lazy loading inside loops.
- Tracking thousands of entities in a long-lived context, slowing every save.
- Client-side evaluation silently pulling whole tables into memory.
- Applying unreviewed migrations to production.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
