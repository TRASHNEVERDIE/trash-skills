---
name: postgresql-basics
description: Model data and write safe, indexed queries in PostgreSQL with migrations and transactions.
---

# PostgreSQL Basics

## When to use

- Designing tables, relationships, and constraints for a new feature.
- Writing queries, joins, and aggregations that stay fast as data grows.
- Adding indexes or diagnosing a slow query with `EXPLAIN`.
- Setting up migrations, backups, or connection pooling.
- Fixing constraint violations, deadlocks, or N+1 query patterns.

## Workflow

1. Connect with `psql "$DATABASE_URL"` using a connection string from an environment variable, never a password in code or shell history.
2. Model entities as tables with primary keys (`bigint generated always as identity` or `uuid`), foreign keys, and `created_at`/`updated_at` timestamps.
3. Enforce integrity in the database: `NOT NULL`, `UNIQUE`, `CHECK`, and foreign keys with deliberate `ON DELETE` behaviour.
4. Normalise first (no repeated groups, no comma lists in a column); denormalise only with a measured reason.
5. Write queries with parameter placeholders (`$1`, `$2`) from your driver — never string-interpolate user input.
6. Add indexes for columns used in `WHERE`, `JOIN`, and `ORDER BY`; verify with `EXPLAIN ANALYZE` before and after.
7. Wrap multi-step writes in a transaction (`BEGIN`/`COMMIT`) so partial updates cannot corrupt state.
8. Manage schema changes with versioned migrations checked into git; test each migration on a copy of production-like data.
9. Use a connection pool sized to the database, not the app count; consider PgBouncer when many app instances connect.
10. Schedule automated backups (`pg_dump` or managed snapshots) and practise restoring one before you need it.

```sql
CREATE TABLE orders (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id     bigint NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  status      text NOT NULL DEFAULT 'pending'
              CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled')),
  total_cents integer NOT NULL CHECK (total_cents >= 0),
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX orders_user_created_idx ON orders (user_id, created_at DESC);

-- Parameterised from application code ($1 = user id)
SELECT id, status, total_cents, created_at
FROM orders
WHERE user_id = $1
ORDER BY created_at DESC
LIMIT 20;
```

## Quality checks

- [ ] Every table has a primary key; relationships use foreign keys.
- [ ] Money is stored as integer cents or `numeric`, never float.
- [ ] Slow queries have been checked with `EXPLAIN ANALYZE`.
- [ ] All application queries are parameterised.
- [ ] Migrations run cleanly forward on a fresh database.
- [ ] A backup restore has been tested, not just scheduled.

## Pitfalls

- Storing money or precise decimals in `float`/`real` columns.
- Missing indexes on foreign keys, making joins and deletes scan whole tables.
- Long-running transactions holding locks and blocking other writers.
- Editing production schema by hand instead of through migrations.
- Using `SELECT *` in application code, breaking when columns change.
- Timezone-naive `timestamp` columns; prefer `timestamptz` and store UTC.
