---
name: kafka-streams-processing
description: Process event streams with Kafka Streams state stores, windowing, and exactly-once configuration.
---

# Kafka Streams Processing

Process event streams with Kafka Streams state stores, windowing, and exactly-once configuration.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Aggregations must update in real time.
- Joins between streams and tables.
- Late events distort windows.
- Reprocessing needs a safe reset path.

## Workflow

1. **Model topics as contracts.** Schema registry with compatibility checks enforced.
2. **Choose state stores deliberately.** Windowed versus key-value, retention sized.
3. **Handle late data.** Grace periods set from real event delay measurements.
4. **Enable exactly-once where needed.** Processing guarantee weighed against throughput.
5. **Partition by key for locality.** Joins require co-partitioned topics.
6. **Plan reprocessing.** Reset offsets and state stores as a rehearsed procedure.
7. **Monitor consumer lag and state size.** Alerts before stores outgrow disk.

## Example

```java
KStream<String, Event> events = builder.stream("events");
events.groupByKey().windowedBy(TimeWindows.ofSizeWithNoGrace(Duration.ofMinutes(5)))
      .count(Materialized.as("counts-store"));
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Joins on non-co-partitioned topics.
- Unbounded state stores with no retention.
- Schema changes without compatibility checks.
- Exactly-once assumed without configuration.
- No rehearsed plan for reprocessing history.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
