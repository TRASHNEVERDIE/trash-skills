---
name: java-jvm-performance-tuning
description: Diagnose JVM performance with GC logs, heap dumps, thread dumps, and profiling before tuning flags.
---

# Java Jvm Performance Tuning

Diagnose JVM performance with GC logs, heap dumps, thread dumps, and profiling before tuning flags.

## When to use

- The task involves java jvm performance tuning and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Reproduce with production-like load and record baseline latency, throughput, and GC pause times.
2. Enable GC logging and read pause causes before changing heap size or collector choice.
3. Take thread dumps during slowness to find blocked threads, lock contention, and deadlocks.
4. Capture a heap dump on out-of-memory and analyze dominators to find the retaining structure.
5. Profile CPU with async-profiler or JFR to see hot methods instead of guessing from code reading.
6. Tune heap and collector only after fixing leaks and excessive allocation in hot paths.
7. Change one flag at a time and re-measure; keep a log of experiments and outcomes.
8. Set container-aware memory limits so the JVM respects cgroup quotas instead of host memory.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Copying GC flags from a blog without measuring the actual workload.
- Oversizing the heap so pauses grow and the container gets OOM-killed.
- Ignoring allocation rate, the real driver of GC frequency.
- Tuning in production without a rollback plan or baseline.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
