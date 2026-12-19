---
name: css-view-transitions-spa
description: Animate route and state changes with the View Transitions API for smooth shared-element morphs in SPAs and MPAs.
---

# Css View Transitions Spa

Animate route and state changes with the View Transitions API for smooth shared-element morphs in SPAs and MPAs.

## When to use

- Page navigation or list-to-detail feels abrupt
- A thumbnail should morph into the hero image on detail page
- You want cross-fade without a heavy animation library

## Workflow

1. Give persistent/shared elements a unique `view-transition-name` (e.g. product image id) — duplicates abort the transition
2. Wrap DOM update in `document.startViewTransition(() => renderNewRoute())` after feature-checking support
3. For MPA, add `@view-transition { navigation: auto; }` in CSS on both pages
4. Customize `::view-transition-old(root)` / `::view-transition-new(root)` keyframes for fade/slide; keep under 300ms
5. Handle rapid navigation: skip transition if one is running or user prefers reduced motion
6. Test back/forward navigation and ensure names are removed from elements leaving the DOM

### Example: SPA transition

```
if (document.startViewTransition && !matchMedia('(prefers-reduced-motion: reduce)').matches) {
  document.startViewTransition(() => render(route));
} else { render(route); }
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Transition completes without console warnings about duplicate names
- [ ] Reduced-motion users get instant navigation
- [ ] Unsupported browsers navigate normally with no breakage

## Pitfalls

- Reusing same view-transition-name on multiple visible elements
- Long transitions delaying perceived navigation
- Forgetting the update callback must actually change DOM synchronously enough for snapshot

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
