---
name: message-queues-rabbitmq-kafka
description: Choose and operate RabbitMQ or Kafka with delivery semantics, retries, and dead-letter handling.
---

# Message Queues Rabbitmq Kafka

Choose and operate RabbitMQ or Kafka with delivery semantics, retries, and dead-letter handling.

## When to use

- The task involves message queues rabbitmq kafka and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Decide semantics first: at-least-once with idempotent consumers is the practical default.
2. Use RabbitMQ for task queues and routing; use Kafka for durable event streams and replay.
3. Make consumers idempotent with deduplication keys because redelivery will happen.
4. Bound retries with backoff and route poison messages to a dead-letter queue with alerting.
5. Set consumer prefetch or max poll sizes so one worker cannot hoard messages it cannot process.
6. Monitor consumer lag as the primary health signal and alert on sustained growth.
7. Version message schemas and keep consumers tolerant of unknown fields.
8. Test failure drills: kill a consumer mid-batch and verify no message is lost or double-applied.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Acknowledging messages before processing completes.
- Infinite retry loops on a poison message blocking the queue.
- Assuming exactly-once delivery without idempotent design.
- One giant queue for unrelated workloads with different priorities.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
