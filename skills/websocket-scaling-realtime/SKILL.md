---
name: websocket-scaling-realtime
description: Scale WebSocket systems with pub/sub fan-out, heartbeats, and backpressure handling.
---

# Websocket Scaling Realtime

Scale WebSocket systems with pub/sub fan-out, heartbeats, and backpressure handling.

## When to use

- The task involves websocket scaling realtime and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Keep connection state in memory per node and fan out events through Redis or a message broker.
2. Authenticate at upgrade time and re-check authorization when subscriptions change.
3. Send heartbeats and set read deadlines so dead connections are reaped instead of leaking.
4. Apply backpressure: cap per-connection send buffers and drop or disconnect slow consumers.
5. Make clients reconnect with exponential backoff and jitter to avoid reconnect storms.
6. Version the message protocol so old clients degrade instead of crashing on new events.
7. Shard rooms or channels so one hot room does not saturate a single node.
8. Load test with realistic connection counts and message rates before launch day.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Sticky sessions assumed but load balancer configured round-robin without pub/sub.
- Unbounded send queues letting one slow client exhaust server memory.
- No heartbeat, so half-open connections accumulate forever.
- Broadcasting every event to every client and filtering in the browser.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
