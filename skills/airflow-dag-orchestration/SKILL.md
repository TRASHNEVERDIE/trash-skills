---
name: airflow-dag-orchestration
description: Orchestrate data pipelines with Airflow DAGs, idempotent tasks, sensors, and backfill discipline.
---

# Airflow DAG Orchestration

Orchestrate data pipelines with Airflow DAGs, idempotent tasks, sensors, and backfill discipline.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Scheduled pipelines depend on each other.
- Reruns duplicate or corrupt data.
- Backfills are feared operations.
- Failures need retries with sense.

## Workflow

1. **Make tasks idempotent.** Rerunning a date produces the same result, partitioned writes.
2. **Pass data via storage, not XCom.** XCom carries pointers and small metadata only.
3. **Set retries with backoff.** Transient failures retry, logic errors alert fast.
4. **Use sensors sparingly.** Deferrable operators free worker slots while waiting.
5. **Design for backfill.** Logical dates drive partitions, catchup behaviour explicit.
6. **Alert on SLA misses.** Owners and runbooks attached to each DAG.
7. **Test DAGs in CI.** Import errors and cycles caught before deploy.

## Example

```python
@task(retries=3, retry_delay=timedelta(minutes=5))
def load_partition(ds: str):
    write_partition(date=ds, mode="overwrite")

load_partition(ds="{{ ds }}")
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Tasks that append duplicates on rerun.
- Large dataframes pushed through XCom.
- Top-level code hitting APIs at parse time.
- Sensors occupying workers for hours.
- No owner or runbook on failing DAGs.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
