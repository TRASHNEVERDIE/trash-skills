---
name: css-scroll-driven-animations
description: Create scroll-linked progress bars, reveals, and parallax with CSS scroll-timeline and view-timeline without JavaScript scroll handlers.
---

# Css Scroll Driven Animations

Create scroll-linked progress bars, reveals, and parallax with CSS scroll-timeline and view-timeline without JavaScript scroll handlers.

## When to use

- A reading progress bar or reveal-on-scroll effect is needed
- JavaScript scroll listeners cause jank on low-end devices
- Animation should scrub exactly with scroll position

## Workflow

1. Define a named timeline on scroller: `scroll-timeline-name: --page;` or use anonymous `animation-timeline: scroll(root block)`
2. Attach keyframes with `animation-timeline: --page; animation-range: entry 0% exit 100%;` tuning range to when element enters viewport
3. For element reveals use `view-timeline-name` on the element and `animation-range: entry 0% cover 40%`
4. Set `animation-fill-mode: both` and keep duration `auto` (timeline drives progress, not time)
5. Wrap in `@supports (animation-timeline: scroll())` and provide static visible end-state as default so unsupported browsers show content
6. Respect `prefers-reduced-motion`: disable scrubbed parallax, keep progress bar if informational

### Example: Progress bar

```
.bar{position:fixed;inset:0 auto auto 0;height:3px;transform-origin:0 50%;
 animation:grow linear;animation-timeline:scroll(root block);}
@keyframes grow{from{transform:scaleX(0)}to{transform:scaleX(1)}}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Content fully visible with animations unsupported or reduced-motion on
- [ ] No scroll jank; animation runs on compositor where possible
- [ ] Progress bar reaches 100% exactly at page bottom

## Pitfalls

- Setting a time duration that fights timeline progress
- Hiding content with opacity:0 in base styles so no-support browsers show blank
- Animating layout properties like width/top instead of transform/opacity

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
