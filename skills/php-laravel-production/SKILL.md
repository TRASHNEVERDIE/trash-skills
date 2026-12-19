---
name: php-laravel-production
description: Ship Laravel applications with clean architecture, queues, caching, and safe deployments.
---

# PHP Laravel Production

Ship Laravel applications with clean architecture, queues, caching, and safe deployments.

## When to use

- The task involves php laravel production and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Keep controllers thin: validate with form requests, delegate to action or service classes, return resources.
2. Use Eloquent relationships and eager loading deliberately; check query counts in development with a debug bar.
3. Move slow work such as mail, imports, and image processing onto queues with retries and failed-job alerts.
4. Cache expensive reads with explicit keys and invalidation, and measure hit rates before adding more layers.
5. Write migrations that are reversible and safe on large tables: add columns nullable, backfill in chunks.
6. Protect mass assignment with fillable lists and authorize every action with policies, not just authentication.
7. Schedule recurring tasks in the console kernel and monitor that the scheduler actually runs.
8. Deploy with zero-downtime steps: build assets, migrate compatibly, restart queue workers, verify health.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- N+1 queries from lazy-loaded relationships inside loops and views.
- Business logic buried in controllers and Blade templates.
- Migrations that lock a big table during peak traffic.
- Queue workers running old code after deploy because they were never restarted.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
