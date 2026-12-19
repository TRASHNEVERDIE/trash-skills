---
name: drizzle-orm-typescript
description: Use Drizzle for SQL-close TypeScript queries, schema-as-code, and lightweight migrations.
---

# Drizzle ORM with TypeScript

Use Drizzle for SQL-close TypeScript queries, schema-as-code, and lightweight migrations.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- SQL control matters more than abstraction.
- Edge runtimes need a light ORM.
- Schema should live in TypeScript.
- Raw SQL escape hatches are required.

## Workflow

1. **Define schema in TypeScript.** Tables, indexes, and relations as code.
2. **Write queries SQL-first.** Joins and aggregates explicit and reviewable.
3. **Generate migrations, review them.** Never apply unread SQL to production.
4. **Use prepared statements for hot paths.** Parameters typed and reused.
5. **Keep transactions short.** No network calls inside a transaction block.
6. **Type results from schema.** Infer select and insert types, no manual duplication.
7. **Test against a real database.** Ephemeral Postgres or SQLite in CI.

## Example

```typescript
const rows = await db.select({ id: items.id, title: items.title })
  .from(items).where(eq(items.ownerId, ownerId))
  .orderBy(desc(items.createdAt));
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Treating generated migrations as untouchable truth.
- String-interpolating values into raw SQL.
- Long transactions holding locks over HTTP calls.
- Schema drift between code and database.
- Testing only with mocks, never a real engine.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
