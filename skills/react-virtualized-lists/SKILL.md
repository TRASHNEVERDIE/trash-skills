---
name: react-virtualized-lists
description: Render thousands of rows smoothly with list virtualization, dynamic heights, and keyboard accessibility.
---

# React Virtualized Lists

Render thousands of rows smoothly with list virtualization, dynamic heights, and keyboard accessibility.

## When to use

- List/table with 1,000+ rows scrolls jankily or mounts slowly
- DOM node count hurts memory on low-end devices
- Chat/feed needs reverse or variable-height items

## Workflow

1. Choose virtualizer (e.g. TanStack Virtual) and set estimateSize close to real row height
2. Render only visible window plus overscan 5-10; absolutely position rows inside total-height spacer
3. For dynamic heights use measureElement / ResizeObserver integration and cache measurements by item id
4. Preserve accessibility: role=list/listitem or grid semantics, aria-rowcount/aria-rowindex for tables, focus management when focused row unmounts
5. Handle scroll restoration and jump-to-item via scrollToIndex with alignment options
6. Profile: DOM rows stay ~30 regardless of dataset size

### Example: Virtual rows

```
const v=useVirtualizer({count:items.length,getScrollElement:()=>ref.current,estimateSize:()=>48,overscan:8});
// render v.getVirtualItems() inside height:v.getTotalSize() spacer
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Scroll FPS stable with 10k items
- [ ] DOM node count bounded
- [ ] Keyboard/screen reader can perceive total count and position

## Pitfalls

- Virtualizing short lists (<100) adding complexity for no gain
- Index-based keys breaking measurement cache on reorder/filter
- Focused element unmounting and focus dropping to body

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
