---
name: nextjs-app-router-caching
description: Control Next.js App Router caching layers — data cache, full route cache, router cache — and revalidation precisely.
---

# Nextjs App Router Caching

Control Next.js App Router caching layers — data cache, full route cache, router cache — and revalidation precisely.

## When to use

- Stale data shows after update, or pages never cache
- revalidatePath/Tag behavior is confusing team
- Dynamic vs static rendering surprises in production

## Workflow

1. Classify each route: static, ISR (revalidate seconds), or dynamic (cookies/headers/searchParams force dynamic)
2. Set fetch cache options explicitly: cache:'force-cache' | 'no-store' | next:{revalidate,tags} per data source
3. Tag fetches by entity (product-123) and revalidateTag on mutation in Server Action/route handler
4. Remember client router cache: use router.refresh() after mutations when UI must refetch RSC payload
5. Inspect build output route table (○ static, ƒ dynamic) and fix accidental dynamic from cookies() in layout
6. Test in production build — dev mode caching differs and hides bugs

### Example: Tagged fetch

```
const res=await fetch(url,{next:{tags:['product-123'],revalidate:3600}});
// in action: revalidateTag('product-123');
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Mutations reflect immediately via tag/path revalidation
- [ ] Static routes stay static in build output
- [ ] No stale personalized data served to other users

## Pitfalls

- Caching personalized/authenticated responses in shared data cache
- Calling cookies() in root layout making every route dynamic
- Expecting dev-mode behavior to match production caching

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
