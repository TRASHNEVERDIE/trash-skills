---
name: mongodb-basics
description: Model documents, query, index, and aggregate data in MongoDB without common schema traps.
---

# MongoDB Basics

## When to use

- Designing collections and document shapes for a new feature.
- Deciding what to embed versus reference between collections.
- Writing queries, updates, and aggregation pipelines.
- Adding indexes or diagnosing slow queries.
- Setting up validation, backups, or a managed cluster connection.

## Workflow

1. Connect with the official driver using a connection string from an environment variable (`MONGODB_URI`); never commit credentials.
2. Design documents around how the app reads them: embed data that is always fetched together and bounded in size.
3. Reference instead of embedding when the related set grows unboundedly (comments, events, log entries) or is shared across parents.
4. Add a JSON Schema validator per collection so malformed documents are rejected at the database, not discovered later.
5. Query with explicit filters and projections; return only the fields the caller needs.
6. Update with atomic operators (`$set`, `$inc`, `$push` with `$slice`) instead of read-modify-write cycles that race.
7. Create indexes for your real query patterns, including compound indexes in equality-then-sort order; check with `explain()`.
8. Use aggregation pipelines (`$match` early, then `$group`, `$sort`, `$limit`) for reporting instead of pulling everything into app code.
9. Paginate with a cursor (`_id` or `createdAt` + `_id`) rather than large `skip` values.
10. Enable automated backups and test a restore; set a least-privilege database user per application.

```js
import { MongoClient } from "mongodb";

const client = new MongoClient(process.env.MONGODB_URI);
const orders = client.db("shop").collection("orders");

await orders.createIndex({ userId: 1, createdAt: -1 });

await orders.insertOne({
  userId: "user_123",
  status: "pending",
  items: [{ sku: "ABC-1", qty: 2, priceCents: 1500 }],
  totalCents: 3000,
  createdAt: new Date(),
});

const recent = await orders
  .find({ userId: "user_123" }, { projection: { items: 0 } })
  .sort({ createdAt: -1 })
  .limit(20)
  .toArray();
```

## Quality checks

- [ ] Each collection has a validator and a documented document shape.
- [ ] Queries hit indexes; `explain()` shows no full collection scans on hot paths.
- [ ] Updates use atomic operators where concurrent writes are possible.
- [ ] List endpoints paginate with cursors and a maximum page size.
- [ ] Connection string comes from the environment; DB user is least-privilege.
- [ ] Backups run automatically and a restore has been tested.

## Pitfalls

- Embedding unbounded arrays that eventually hit the 16 MB document limit.
- Treating MongoDB as schema-less and letting every writer invent fields.
- Missing indexes, then blaming the database for slow queries.
- Read-modify-write updates that lose concurrent changes.
- Storing money as floating point instead of integer cents or Decimal128.
- Exposing the database port publicly without auth or IP restrictions.
