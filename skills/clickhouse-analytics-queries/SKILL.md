---
name: clickhouse-analytics-queries
description: Run fast ClickHouse analytics with MergeTree design, materialized views, and columnar query habits.
---

# ClickHouse Analytics Queries

Run fast ClickHouse analytics with MergeTree design, materialized views, and columnar query habits.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Event analytics need sub-second aggregates.
- Inserts arrive in large batches.
- Dashboards query billions of rows.
- Storage costs need compression discipline.

## Workflow

1. **Design MergeTree keys by query.** Order by the filters dashboards actually use.
2. **Insert in batches.** Thousands of rows per insert, never row-by-row streams.
3. **Pre-aggregate with materialized views.** Rollups maintained at insert time.
4. **Use approximate functions where fine.** Uniq, quantile with known error bounds.
5. **Partition by month or day.** Pruning helps, too many partitions hurt merges.
6. **Encode low-cardinality strings.** LowCardinality and codecs chosen per column.
7. **Profile with system tables.** Query log shows rows read versus returned.

## Example

```sql
SELECT toDate(ts) AS day, count() AS events, uniq(user_id) AS users
FROM events WHERE ts >= now() - INTERVAL 7 DAY
GROUP BY day ORDER BY day;
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Row-by-row inserts creating part explosion.
- SELECT star on wide event tables.
- Partitioning by high-cardinality keys.
- Exact distinct counts where approximate suffices.
- Updating rows like an OLTP database.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
