---
name: css-container-queries-layout
description: Build component layouts that respond to their container size instead of the viewport using CSS container queries.
---

# Css Container Queries Layout

Build component layouts that respond to their container size instead of the viewport using CSS container queries.

## When to use

- A card, sidebar widget, or dashboard panel is reused in narrow and wide slots
- Viewport media queries cause wrong layout when component is embedded
- You need intrinsic responsiveness without JavaScript ResizeObserver

## Workflow

1. Mark the parent as a containment context: `container-type: inline-size; container-name: card;` — note this creates layout containment, so the parent cannot size to its contents on that axis
2. Define the default (narrow) layout first as single-column, then add `@container card (min-width: 480px)` rules for two-column, larger type, and side-by-side media
3. Use container query units `cqw`/`cqi` for fluid padding and font-size that scale with the slot, clamped with `clamp()` to avoid extremes
4. Test the same component in a 280px sidebar, 600px main column, and full-width hero; fix overflow at each breakpoint
5. Add a `@supports not (container-type: inline-size)` fallback using a viewport media query so older browsers still get a usable layout
6. Document the named containers and breakpoints in the component README so consumers know the contract

### Example: Container query card

```
.slot { container-type: inline-size; container-name: card; }
.card { display:grid; gap:1rem; padding:clamp(.75rem,4cqi,1.5rem); }
@container card (min-width:480px){ .card{grid-template-columns:160px 1fr;} }
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Component looks correct at 3+ container widths with viewport held constant
- [ ] No horizontal overflow or clipped text at the narrowest slot
- [ ] Fallback layout is readable without container query support

## Pitfalls

- Putting container-type on the element you also want to query — queries apply to descendants, not self
- Circular sizing: child width in cqw feeding parent inline-size causes collapse
- Too many breakpoints mirroring every viewport size instead of 2-3 meaningful layout shifts

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
