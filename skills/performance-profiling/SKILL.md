---
name: performance-profiling
description: Measure first, then optimise the real bottleneck in code, queries, or pages.
---

# Performance Profiling

Slow apps lose users, especially on budget phones and patchy connections. Profiling
replaces guessing with evidence about where time actually goes.

## When to use

- A page or script that feels sluggish
- Database queries timing out as data grows
- Game or app frame drops on low-end devices
- Deciding whether an optimisation is worth it

## Workflow

1. **Reproduce and measure baseline.**
   Time the slow path several runs; record device, data size, and numbers.
2. **Profile, do not guess.**
   Use built-in profilers, browser DevTools, or query EXPLAIN to find hotspots.
3. **Fix the biggest cost first.**
   One bottleneck usually dominates; small tweaks elsewhere waste effort.
4. **Check algorithmic shape.**
   Nested loops over growing lists and N+1 queries are classic culprits.
5. **Cache deliberately.**
   Cache expensive, rarely-changing results; define when entries expire.
6. **Shrink payloads.**
   Compress images, paginate lists, send only fields the client needs.
7. **Batch and debounce.**
   Group network calls, debounce search input, avoid work per keystroke.
8. **Re-measure after each change.**
   Same method as baseline; keep changes that prove themselves.
9. **Guard against regressions.**
   Note budgets, such as page under 3 seconds on 4G, and check before releases.

## Quality checks

- [ ] Before and after numbers recorded with the same method
- [ ] Optimisation did not break correctness; tests still pass
- [ ] Improvement visible on a low-end device, not just your PC
- [ ] No premature complexity added for unmeasured gains

## Pitfalls

- Optimising code that runs once while ignoring the hot loop
- Caching everything and serving stale data
- Micro-tweaks that hurt readability for tiny gains
- Measuring only on fast Wi-Fi and a flagship phone
