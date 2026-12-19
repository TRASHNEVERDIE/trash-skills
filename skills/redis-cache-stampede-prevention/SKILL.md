---
name: redis-cache-stampede-prevention
description: Prevent Redis cache stampedes with request coalescing, early refresh, and jittered TTLs on hot keys.
---

# Redis Cache Stampede Prevention

Prevent Redis cache stampedes with request coalescing, early refresh, and jittered TTLs on hot keys.

## When to use

- A hot key expires and thousands of requests hit the database at once.
- Cache hit ratio collapses periodically.

## Workflow

1. Identify hot keys and their TTL alignment; synchronized expiry of related keys is the usual trigger.
2. Add TTL jitter (e.g. base +/- 10-20%) so keys do not expire in the same second.
3. Implement single-flight: only one worker recomputes a missing key (lock with token + expiry) while others wait briefly or serve stale.
4. Serve stale-while-revalidate for tolerant data: return expired value and refresh asynchronously.
5. Pre-warm critical keys before deploys or traffic spikes and set a minimum TTL floor.
6. Load test expiry moment and watch origin QPS, not just cache hit ratio.

## Example

```text
ttl = base_ttl + random.randint(0, base_ttl//5)
```

## Quality checks

- [ ] Jitter on all hot-key TTLs.
- [ ] Single-flight lock has expiry and owner token.
- [ ] Stale serving window bounded.
- [ ] Origin QPS at expiry measured.

## Pitfalls

- Lock without expiry that deadlocks after a crash.
- Same TTL for every key in a batch.
- Caching error responses as valid data.
- No timeout waiting for the recompute leader.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
