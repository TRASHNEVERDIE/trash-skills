---
name: background-job-queue-design
description: Design background job queues with visibility timeouts, dead letters, and per-queue concurrency.
---

# Background Job Queue Design

Design background job queues with visibility timeouts, dead letters, and per-queue concurrency.

## When to use

- Slow work must leave the request path reliably.
- Jobs get lost, duplicated, or starve each other.

## Workflow

1. Separate queues by latency class: user-facing (emails, webhooks) vs bulk (exports, backfills).
2. Make handlers idempotent; visibility timeout longer than p99 job duration, with heartbeat for long jobs.
3. Set max attempts with backoff, then dead-letter queue with alerting and replay tooling.
4. Limit concurrency per queue and per tenant so one customer cannot monopolize workers.
5. Store job payload version; old payloads in queue must survive deploys.
6. Dashboard queue depth, oldest job age, failure rate; alert on age, not just depth.

## Example

```text
queue=email concurrency=10 max_attempts=5 dlq=email-dlq
```

## Quality checks

- [ ] Handlers idempotent.
- [ ] DLQ with replay and alerts.
- [ ] Per-tenant fairness considered.
- [ ] Oldest-age alert configured.

## Pitfalls

- One queue for everything.
- Non-idempotent handler with retries.
- Payload referencing deleted rows without handling.
- No visibility into stuck jobs.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
