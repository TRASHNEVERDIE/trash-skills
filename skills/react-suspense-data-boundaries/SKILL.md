---
name: react-suspense-data-boundaries
description: Design Suspense boundaries and data-fetching patterns so loading states are granular, not full-page spinners.
---

# React Suspense Data Boundaries

Design Suspense boundaries and data-fetching patterns so loading states are granular, not full-page spinners.

## When to use

- Whole page blanks while one widget loads
- Waterfalls: components fetch sequentially after mount
- You use a framework/router with Suspense data APIs

## Workflow

1. Place boundaries around independently-loading regions (sidebar, comments, recommendations), not only at route root
2. Start data fetching early (route loader / preload) and pass promises/resources down so rendering does not waterfall
3. Design fallback skeletons matching final layout dimensions to prevent CLS
4. Pair each boundary with an Error Boundary so failed fetch shows retry UI in that region only
5. Use `use()` / framework primitives per docs; avoid hand-rolled promise caches in components
6. Test slow-network throttling: shell and static content appear instantly, regions fill in

### Example: Granular boundary

```
<Layout><Suspense fallback={<FeedSkeleton/>}><Feed/></Suspense>
<Suspense fallback={<SideSkeleton/>}><Sidebar/></Suspense></Layout>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Static shell renders before data resolves
- [ ] Skeleton dimensions match loaded content (no shift)
- [ ] One region error does not crash page

## Pitfalls

- Single root boundary causing all-or-nothing loading
- Fetching inside component after mount creating waterfalls
- Fallback spinner with different height causing layout shift

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
