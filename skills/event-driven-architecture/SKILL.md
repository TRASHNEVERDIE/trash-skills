---
name: event-driven-architecture
description: Design event-driven systems with clear event contracts, outbox pattern, and eventual consistency.
---

# Event Driven Architecture

Design event-driven systems with clear event contracts, outbox pattern, and eventual consistency.

## When to use

- The task involves event driven architecture and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Name events as past-tense facts, OrderPlaced, with the data consumers need to react without callbacks.
2. Publish events through a transactional outbox so database writes and events cannot diverge.
3. Give every event an id, timestamp, version, and correlation id for tracing across services.
4. Design consumers to be idempotent and tolerant of out-of-order delivery.
5. Keep event schemas in a registry with compatibility checks on every change.
6. Decide per flow where eventual consistency is acceptable and where users need immediate confirmation.
7. Build replay tooling so a fixed consumer can reprocess history safely.
8. Document the event catalog so new services discover facts instead of polling tables.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Dual writes to database and broker without an outbox, losing events on crash.
- Events named as commands that couple producers to one consumer.
- Consumers assuming strict ordering the broker does not guarantee.
- Schema changes breaking every consumer at deploy time.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
