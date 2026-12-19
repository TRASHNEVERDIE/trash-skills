---
name: mysql-schema-and-indexing
description: Design MySQL schemas and indexes for InnoDB, covering keys, and safe online changes.
---

# Mysql Schema And Indexing

Design MySQL schemas and indexes for InnoDB, covering keys, and safe online changes.

## When to use

- The task involves mysql schema and indexing and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Pick primary keys that are short and ever-increasing to keep clustered index inserts efficient.
2. Design composite indexes in equality, range, sort order following how queries actually filter.
3. Use covering indexes for hot read paths so queries avoid table lookups entirely.
4. Choose column types tightly: smallest integer and string types that fit real data.
5. Plan schema changes with online DDL or a gh-ost style tool for large tables.
6. Monitor slow query log and performance schema digests to find the real top offenders.
7. Set charset and collation deliberately, usually utf8mb4, and keep them consistent across joins.
8. Test restore from backup; an untested backup is a hope, not a plan.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Random UUID primary keys fragmenting the clustered index.
- Indexes on low-cardinality columns the optimizer never uses.
- Implicit type conversions in WHERE clauses defeating indexes.
- Blocking ALTER TABLE on a huge table during business hours.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
