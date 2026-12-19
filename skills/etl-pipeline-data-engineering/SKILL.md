---
name: etl-pipeline-data-engineering
description: Build ETL pipelines with idempotent loads, data quality checks, and lineage.
---

# ETL Pipeline Data Engineering

Build ETL pipelines with idempotent loads, data quality checks, and lineage.

## When to use

- The task involves etl pipeline data engineering and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Land raw data immutably first so transforms can be replayed without re-extracting.
2. Make every load idempotent with merge keys or partition replacement, safe to rerun.
3. Validate schemas on ingest and quarantine malformed records instead of failing the batch.
4. Add data quality checks: row counts, null rates, freshness, and referential integrity.
5. Partition by date and process incrementally with watermarks, not full scans.
6. Track lineage and run metadata so any output row traces to its inputs.
7. Alert on freshness and volume anomalies, the failures users notice first.
8. Backfill with the same code path as daily runs, parameterized by date range.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Non-idempotent appends duplicating data on every retry.
- Silent schema changes from upstream breaking transforms at 3 a.m.
- Full-table reloads that grow slower every month.
- No quarantine, so one bad record blocks all data.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
