---
name: ci-cd-pipeline-design
description: Design CI/CD pipelines with fast feedback, caching, quality gates, and safe promotion.
---

# Ci Cd Pipeline Design

Design CI/CD pipelines with fast feedback, caching, quality gates, and safe promotion.

## When to use

- The task involves ci cd pipeline design and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Order stages by failure speed: lint and unit tests first, slow integration and e2e later.
2. Cache dependencies keyed by lockfile hash and verify cache hits actually save time.
3. Run tests in parallel shards balanced by historical duration, not alphabetically.
4. Gate merges on required checks and gate production on staging verification plus approval where risk warrants.
5. Build the artifact once and promote the same image through environments.
6. Sign artifacts and record provenance so what runs in production is traceable to a commit.
7. Make pipelines reproducible locally with one command mirroring CI steps.
8. Track pipeline duration and flaky tests as metrics with owners, not background annoyance.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Rebuilding per environment so staging never tests the production artifact.
- Flaky tests ignored until the whole suite loses credibility.
- Secrets printed in logs through verbose debug output.
- A forty-minute pipeline developers route around instead of using.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
