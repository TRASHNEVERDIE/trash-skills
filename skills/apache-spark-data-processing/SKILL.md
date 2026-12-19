---
name: apache-spark-data-processing
description: Process big data with Spark: partitioning, shuffles, joins, and memory tuning.
---

# Apache Spark Data Processing

Process big data with Spark: partitioning, shuffles, joins, and memory tuning.

## When to use

- The task involves apache spark data processing and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Partition data by the columns you filter and join on most, sized to avoid tiny files.
2. Read execution plans to find shuffles, then reduce them with broadcast joins for small tables.
3. Handle skew with salting or adaptive query execution instead of adding executors blindly.
4. Cache only reused datasets and unpersist when done; memory is the scarce resource.
5. Prefer DataFrame and SQL APIs so the optimizer can help; drop to RDDs rarely.
6. Write output in columnar formats with sensible file sizes for downstream readers.
7. Tune executor memory and cores from observed spill and GC, not folklore ratios.
8. Test transforms on sampled data with unit tests before full cluster runs.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Collecting data to the driver and crashing it.
- Thousands of tiny output files slowing every reader.
- Joins on skewed keys leaving one executor running for hours.
- Caching everything until executors spill constantly.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
