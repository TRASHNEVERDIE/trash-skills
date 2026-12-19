---
name: react-concurrent-features-tuning
description: Keep React UIs responsive during heavy updates using transitions, deferred values, and Suspense-aware rendering.
---

# React Concurrent Features Tuning

Keep React UIs responsive during heavy updates using transitions, deferred values, and Suspense-aware rendering.

## When to use

- Typing in search/filter feels laggy while list re-renders
- Route/tab switch blocks input until new screen renders
- You need to mark updates as non-urgent

## Workflow

1. Identify urgent updates (input value, focus) vs transition updates (filtered results, tab content)
2. Wrap non-urgent setState in `startTransition` or use `useTransition` to get isPending for subtle loading UI
3. Use `useDeferredValue` for derived expensive rendering of a prop/value, and memoize the deferred subtree
4. Show stale content with reduced opacity during pending instead of blanking to spinner
5. Profile with React DevTools Profiler: confirm input commits are short and transition renders are interruptible
6. Avoid transitions for controlled input value itself — input must update synchronously

### Example: Transition filter

```
const [isPending,startTransition]=useTransition();
const onChange=e=>{setQuery(e.target.value);startTransition(()=>setFilter(e.target.value));};
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Input latency stays low while heavy list updates
- [ ] Pending UI indicates progress without layout shift
- [ ] No tearing or stale-closure bugs from deferred values

## Pitfalls

- Wrapping every setState in transition, making UI feel unresponsive
- Using deferred value but not memoizing child, so it re-renders anyway
- Hiding pending state so users think click did nothing

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
