---
name: solidjs-fine-grained-reactivity
description: Write SolidJS components with signals, memos, and effects understanding run-once component semantics.
---

# Solidjs Fine Grained Reactivity

Write SolidJS components with signals, memos, and effects understanding run-once component semantics.

## When to use

- React re-render model causes performance issues in data-heavy UI
- Team evaluating Solid for dashboard/widgets
- Props destructuring breaks reactivity mysteriously

## Workflow

1. Create signals with createSignal; read by calling getter in JSX so only that node updates
2. Derive with createMemo for expensive computations; keep memos pure
3. Never destructure props — access props.x directly or use splitProps/mergeProps to preserve reactivity
4. Use <Show>, <For> (keyed by reference) instead of map/ternaries for efficient list updates
5. Effects (createEffect) for side effects only; onMount/onCleanup for lifecycle
6. Remember component function runs once: no hooks rules, but early returns/conditionals around signal reads need care

### Example: Solid signal

```
const [count,setCount]=createSignal(0);
return <button onClick={()=>setCount(c=>c+1)}>{count()}</button>;
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Updating signal updates only bound DOM nodes
- [ ] Lists update by item identity without full re-render
- [ ] Props stay reactive through component tree

## Pitfalls

- Destructuring props/signals losing reactivity
- Using .map for dynamic lists instead of <For>
- Expecting component re-run like React

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
