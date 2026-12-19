---
name: cassandra-wide-column-modeling
description: Model Cassandra tables query-first with partition keys, clustering order, and compaction awareness.
---

# Cassandra Wide-Column Modeling

Model Cassandra tables query-first with partition keys, clustering order, and compaction awareness.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Write-heavy workloads outgrow one node.
- Queries must be known in advance.
- Hot partitions throttle throughput.
- TTL and tombstones need planning.

## Workflow

1. **Start from queries.** One table per query pattern, denormalise deliberately.
2. **Choose partition keys for spread.** Cardinality high, size bounded per partition.
3. **Order clustering columns by access.** Range scans follow the sort you design.
4. **Avoid secondary indexes at scale.** Build lookup tables instead.
5. **Plan TTL and deletes.** Tombstones compact away only with the right strategy.
6. **Size partitions by measurement.** Rows and bytes per partition monitored.
7. **Test with realistic volume.** Local single-node behaviour hides distribution bugs.

## Example

```sql
CREATE TABLE items_by_owner (
  owner_id uuid, created_at timestamp, item_id uuid, title text,
  PRIMARY KEY (owner_id, created_at, item_id)
) WITH CLUSTERING ORDER BY (created_at DESC);
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Modelling like a relational schema with joins.
- Partition keys with tiny cardinality.
- Unbounded partitions growing forever.
- Lightweight transactions on hot paths.
- Deletes without understanding tombstones.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
