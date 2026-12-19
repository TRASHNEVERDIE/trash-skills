---
name: prisma-orm-data-modeling
description: Model data with Prisma schema, relations, migrations, and query patterns that avoid N+1 traps.
---

# Prisma ORM Data Modeling

Model data with Prisma schema, relations, migrations, and query patterns that avoid N+1 traps.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A TypeScript app needs typed database access.
- Relations and cascades are unclear.
- Migrations must be safe in production.
- Queries fetch far more than needed.

## Workflow

1. **Design schema from access patterns.** Indexes for every frequent filter and sort.
2. **Choose relation actions explicitly.** Cascade, restrict, or set null per relation.
3. **Select only needed fields.** Select and include shaped per endpoint.
4. **Batch with transactions.** Interactive transactions for multi-step invariants.
5. **Migrate in stages.** Expand, backfill, contract for zero-downtime changes.
6. **Seed deterministically.** Idempotent seeds for dev and test environments.
7. **Inspect generated SQL.** Log queries in development to catch N+1 early.

## Example

```typescript
const items = await prisma.item.findMany({
  where: { ownerId },
  select: { id: true, title: true },
  orderBy: { createdAt: "desc" },
});
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Fetching whole relations to read one field.
- Cascade deletes chosen by default.
- Editing applied migrations by hand.
- No indexes on foreign keys used in filters.
- Transactions wrapping slow external calls.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
