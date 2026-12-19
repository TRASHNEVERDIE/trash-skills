---
name: dbt-analytics-engineering
description: Build dbt projects with layered models, tests, documentation, and slim CI for warehouse transforms.
---

# dbt Analytics Engineering

Build dbt projects with layered models, tests, documentation, and slim CI for warehouse transforms.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- SQL transforms are scattered in scripts.
- Metrics disagree between dashboards.
- Data quality failures reach stakeholders.
- Warehouse changes need review like code.

## Workflow

1. **Layer models.** Staging cleans, intermediate joins, marts serve consumers.
2. **Test every model.** Unique, not-null, relationships, and accepted values.
3. **Document columns and owners.** Descriptions generated into the catalog.
4. **Use sources with freshness checks.** Stale upstream data alerts before dashboards lie.
5. **Run slim CI.** Build only changed models and their downstream on pull requests.
6. **Snapshot slowly changing dimensions.** History preserved where reporting needs it.
7. **Name metrics once.** Semantic definitions shared instead of copied SQL.

## Example

```sql
-- models/marts/fct_orders.sql
select order_id, customer_id, sum(amount) as total_amount
from {{ ref('stg_orders') }}
group by 1, 2
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Business logic copied into every dashboard query.
- Models with no tests or descriptions.
- Full-refresh builds on every change.
- Hardcoded table names instead of ref and source.
- Snapshots missing where history matters.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
