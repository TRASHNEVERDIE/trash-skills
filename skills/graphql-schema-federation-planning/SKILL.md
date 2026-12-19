---
name: graphql-schema-federation-planning
description: Plan GraphQL federation boundaries, entity keys, and ownership across services.
---

# Graphql Schema Federation Planning

Plan GraphQL federation boundaries, entity keys, and ownership across services.

## When to use

- Multiple teams/services need one GraphQL graph.
- Splitting a monolith GraphQL schema.

## Workflow

1. Draw entity ownership: each type has one owning service; others reference by @key only.
2. Choose stable keys (id) and avoid keys that require joins across services to resolve.
3. Define which fields are computed where; cross-service field resolution adds latency hops.
4. Version subgraph schemas in CI with composition checks so breaking changes fail before deploy.
5. Plan gateway caching, persisted queries, and depth/complexity limits at the edge.
6. Start with two subgraphs and measure gateway latency before federating everything.

## Example

```text
type Product @key(fields:"id") { id: ID! name: String }
```

## Quality checks

- [ ] Single owner per entity type.
- [ ] Composition check in CI.
- [ ] Keys stable and minimal.
- [ ] Gateway limits configured.

## Pitfalls

- Two services owning same fields.
- Chatty entity resolution per item without batching.
- Federating before team boundaries are clear.
- No schema registry discipline.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
