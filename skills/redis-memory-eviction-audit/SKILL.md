---
name: redis-memory-eviction-audit
description: Audit Redis memory use, eviction policy, and big keys before hitting maxmemory in production.
---

# Redis Memory Eviction Audit

Audit Redis memory use, eviction policy, and big keys before hitting maxmemory in production.

## When to use

- Redis memory grows, evictions spike, or latency rises.
- Choosing maxmemory and eviction policy for a new deployment.

## Workflow

1. Check INFO memory: used_memory, maxmemory, fragmentation ratio, and evicted_keys trend.
2. Scan for big keys with --bigkeys or MEMORY USAGE sampling; a few huge hashes/sets often dominate.
3. Match policy to use case: allkeys-lru/lfu for cache, noeviction for queues where data loss is worse than errors.
4. Set per-key TTL discipline and review keys without expiry; unbounded growth usually means missing TTLs.
5. Consider encoding: hashes of small fields, or splitting giant keys; verify with MEMORY DOCTOR hints.
6. Alert at 80% maxmemory and on eviction rate; test behavior when full in staging.

## Example

```text
redis-cli --bigkeys   # and INFO memory / MEMORY DOCTOR
```

## Quality checks

- [ ] Big keys identified and owned.
- [ ] Eviction policy matches data criticality.
- [ ] Keys without TTL reviewed.
- [ ] Full-memory behavior tested.

## Pitfalls

- Using Redis as primary store with allkeys-lru.
- Running KEYS * on production to find big keys.
- No maxmemory set until OOM kill.
- Ignoring fragmentation ratio >1.5.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
