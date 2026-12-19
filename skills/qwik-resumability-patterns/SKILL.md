---
name: qwik-resumability-patterns
description: Build Qwik apps that resume from server state without hydration, using lazy-loaded event handlers.
---

# Qwik Resumability Patterns

Build Qwik apps that resume from server state without hydration, using lazy-loaded event handlers.

## When to use

- Hydration cost dominates TTI on content/ecommerce pages
- Interactive elements are sparse but framework JS is heavy
- Edge/SSR performance is priority

## Workflow

1. Use component$ and $() boundaries so handlers/code split into lazy chunks loaded on interaction
2. Keep state serializable in useStore/useSignal — functions/classes in state break resumability serialization
3. Use useVisibleTask$ sparingly (runs on visibility, client) vs useTask$ (server+client reactive)
4. Prefetch likely chunks via service worker/prefetch strategy for instant first interaction
5. Avoid importing heavy libs in initial bundle; dynamic import inside handler $
6. Measure: initial JS near-zero, first click loads only needed chunk

### Example: Qwik component

```
export const Counter=component$(()=>{const c=useSignal(0);
 return <button onClick$={()=>c.value++}>{c.value}</button>;});
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Page interactive without hydrating whole tree
- [ ] State resumes from serialized snapshot
- [ ] First interaction chunk loads fast (prefetched)

## Pitfalls

- Non-serializable state breaking resume
- useVisibleTask$ everywhere reintroducing hydration cost
- Barrel imports pulling heavy code into initial chunk

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
