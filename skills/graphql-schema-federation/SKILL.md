---
name: graphql-schema-federation
description: Federate GraphQL schemas across services with entities, keys, and composition checks.
---

# Graphql Schema Federation

Federate GraphQL schemas across services with entities, keys, and composition checks.

## When to use

- The task involves graphql schema federation and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Assign each entity a clear owning subgraph and reference it elsewhere by key fields only.
2. Define keys on stable identifiers and resolve references with entity fetchers that batch.
3. Run composition checks in CI so a subgraph change cannot break the supergraph silently.
4. Version fields by deprecating with reasons and timelines instead of removing them outright.
5. Budget query complexity and depth at the gateway to stop abusive nested queries.
6. Trace requests across subgraphs with a shared operation id in logs.
7. Test reference resolvers for missing entities; partial data should degrade gracefully.
8. Document ownership per type so teams know whom to ask before changing a field.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Two subgraphs both owning the same field with diverging logic.
- Keys built on mutable fields like email addresses.
- Removing fields without checking client usage in gateway metrics.
- N+1 entity fetching because batching was never implemented.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
