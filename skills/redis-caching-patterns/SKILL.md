---
name: redis-caching-patterns
description: Apply Redis caching patterns: cache-aside, TTL strategy, stampede protection, and eviction policy.
---

# Redis Caching Patterns

Apply Redis caching patterns: cache-aside, TTL strategy, stampede protection, and eviction policy.

## When to use

- The task involves redis caching patterns and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Start with cache-aside: read cache, on miss load from source, populate with a TTL, return.
2. Choose TTLs from data freshness needs, add jitter so keys do not expire in a thundering herd.
3. Protect hot keys with request coalescing or a short lock so one worker rebuilds while others wait or serve stale.
4. Namespace keys by entity and version so schema changes can invalidate by prefix bump.
5. Decide eviction policy by workload: allkeys-lru for pure cache, noeviction only with capacity planning.
6. Cache negative results briefly to shield the database from repeated misses.
7. Measure hit rate, memory, and evictions; a cache with a low hit rate is just extra latency.
8. Plan for Redis being down: the app must degrade to the database, not crash.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Caching without TTL and serving stale data forever.
- Cache stampede on a hot key expiring under load.
- Storing huge values that block Redis while transferring.
- Treating Redis as the only copy of data it was meant to cache.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
