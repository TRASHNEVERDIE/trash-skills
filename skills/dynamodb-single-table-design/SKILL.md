---
name: dynamodb-single-table-design
description: Design DynamoDB single-table schemas with access patterns, GSIs, and key overloading.
---

# DynamoDB Single-Table Design

Design DynamoDB single-table schemas with access patterns, GSIs, and key overloading.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Access patterns are known and stable.
- Joins must become key design.
- Costs scale with request units.
- Multiple entity types share one table.

## Workflow

1. **List access patterns first.** Every query, sort, and filter before any keys.
2. **Overload keys by entity.** PK and SK patterns documented in a schema table.
3. **Add GSIs for alternate access.** Project only attributes each pattern needs.
4. **Use conditional writes.** Optimistic locking and idempotency via conditions.
5. **Design for hot partitions.** Write sharding where one key dominates.
6. **Model TTL for ephemeral data.** Expiry handled by the database, not cron jobs.
7. **Test with DynamoDB Local or ephemeral tables.** Key conditions verified early.

## Example

```javascript
await client.send(new QueryCommand({
  TableName: process.env.TABLE_NAME,
  KeyConditionExpression: "PK = :pk AND begins_with(SK, :sk)",
  ExpressionAttributeValues: { ":pk": `OWNER#${id}`, ":sk": "ITEM#" },
}));
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Designing tables before access patterns.
- Scan operations in production paths.
- GSIs projecting everything by default.
- One hot partition key for all writes.
- Forgetting item size limits in design.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
