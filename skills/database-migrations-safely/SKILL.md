---
name: database-migrations-safely
description: Run database migrations safely with expand-contract, backfills, and rollback planning.
---

# Database Migrations Safely

Run database migrations safely with expand-contract, backfills, and rollback planning.

## When to use

- The task involves database migrations safely and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Split breaking changes into expand, migrate, contract phases so old and new code run side by side.
2. Add new columns nullable or with defaults, deploy code that writes both, then backfill in small batches.
3. Create indexes concurrently where supported to avoid long write locks on busy tables.
4. Make every migration idempotent or guarded so a partial failure can be retried safely.
5. Test migrations against a production-sized copy and time them before the real run.
6. Write the rollback or roll-forward plan before starting, including how data written mid-migration is handled.
7. Monitor replication lag during backfills and pause if replicas fall behind.
8. Remove old columns only after confirming no deployed code reads them.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Renaming a column in one step while old code still queries it.
- Backfilling millions of rows in a single transaction.
- Adding a non-null column without a default to a live table.
- Assuming rollback restores data that new code already wrote.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
