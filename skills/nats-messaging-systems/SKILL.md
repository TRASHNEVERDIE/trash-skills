---
name: nats-messaging-systems
description: Build lightweight messaging with NATS core, JetStream persistence, and request-reply patterns.
---

# NATS Messaging Systems

Build lightweight messaging with NATS core, JetStream persistence, and request-reply patterns.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Services need simple pub-sub without heavy brokers.
- Request-reply with load balancing.
- Streams need replay and retention.
- Edge locations need leaf nodes.

## Workflow

1. **Design subject hierarchies.** Tokens encode domain, entity, and event type.
2. **Use queue groups for workers.** Load balancing built into subscriptions.
3. **Persist with JetStream where replay matters.** Streams, consumers, ack policies explicit.
4. **Acknowledge deliberately.** Explicit ack, redelivery limits, dead-letter handling.
5. **Secure with accounts and users.** Subject permissions per service, TLS everywhere.
6. **Keep messages small.** Claim-check pattern for large payloads in object storage.
7. **Observe with monitoring endpoints.** Consumer lag and slow-consumer drops alerted.

## Example

```go
nc, _ := nats.Connect(os.Getenv("NATS_URL"))
sub, _ := nc.QueueSubscribe("jobs.process", "workers", func(m *nats.Msg) {
    process(m.Data)
})
defer sub.Unsubscribe()
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Core NATS used where durability is required.
- Wildcard subjects granting accidental access.
- No ack policy, so failures vanish.
- Giant payloads through the broker.
- Credentials shared across every service.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
