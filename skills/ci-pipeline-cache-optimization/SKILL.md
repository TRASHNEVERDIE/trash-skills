---
name: ci-pipeline-cache-optimization
description: Speed up CI pipelines with dependency caching, parallelism, and fail-fast job ordering.
---

# Ci Pipeline Cache Optimization

Speed up CI pipelines with dependency caching, parallelism, and fail-fast job ordering.

## When to use

- CI takes 30+ minutes and developers batch changes.
- CI costs growing with team size.

## Workflow

1. Profile pipeline: which jobs/steps dominate wall time vs queue time.
2. Cache dependencies keyed by lockfile hash with restore-keys fallback; cache download, not build outputs blindly.
3. Split tests across parallel runners by timing data; shard slowest suites first.
4. Order jobs fail-fast: lint/typecheck/unit before slow integration and e2e.
5. Use smaller/faster runner images and avoid reinstalling tools each run.
6. Track p50/p95 pipeline duration weekly; regressions get an owner.

## Example

```text
cache key: deps-${{ hashFiles('package-lock.json') }}
```

## Quality checks

- [ ] Cache key includes lockfile hash.
- [ ] Tests sharded by duration.
- [ ] Cheap checks run first.
- [ ] Duration trend tracked.

## Pitfalls

- Caching node_modules without lockfile key.
- One giant job that cannot parallelize.
- Running full e2e on every docs change.
- Cache so large restore is slower than install.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
