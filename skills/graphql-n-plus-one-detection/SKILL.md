---
name: graphql-n-plus-one-detection
description: Detect and fix GraphQL N+1 queries with DataLoader batching and query logging.
---

# Graphql N Plus One Detection

Detect and fix GraphQL N+1 queries with DataLoader batching and query logging.

## When to use

- GraphQL resolvers fire hundreds of SQL queries per request.
- A list field with nested relations is slow.

## Workflow

1. Enable query counting per operation in development and log resolver paths with high child query counts.
2. Reproduce with a list query and count SQL statements; N+1 shows as 1 + N identical-shape queries.
3. Introduce DataLoader per entity type: batch IDs within a tick, cache per request only.
4. Ensure loaders handle missing IDs (return null in position) and preserve ordering.
5. For aggregations, batch with GROUP BY instead of per-item counts.
6. Add a query-count budget test for key operations so regressions fail CI.

## Example

```text
const userLoader = new DataLoader(ids => db.users.findByIds(ids)); // per-request
```

## Quality checks

- [ ] Query count measured before/after.
- [ ] DataLoader scoped per request.
- [ ] Ordering and nulls preserved.
- [ ] CI budget test added.

## Pitfalls

- Global DataLoader cache leaking data across users.
- Batching but still querying per field group.
- Ignoring N+1 in mutations and subscriptions.
- Caching authorization-sensitive data in loader.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
