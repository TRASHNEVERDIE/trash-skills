---
name: css-anchor-positioning-tooltips
description: Position tooltips, popovers, and menus relative to their trigger with CSS anchor positioning instead of JavaScript measurement.
---

# Css Anchor Positioning Tooltips

Position tooltips, popovers, and menus relative to their trigger with CSS anchor positioning instead of JavaScript measurement.

## When to use

- Tooltip/menu must track a trigger through scroll and resize
- JS positioning library is heavy for simple cases
- Popover should flip when near viewport edge

## Workflow

1. Name the trigger: `anchor-name: --btn;` and reference it: `position-anchor: --btn;` on the positioned element
2. Place with `position-area: top center` (or inset-area in older syntax) plus margin for gap
3. Define fallbacks: `position-try-fallbacks: flip-block, flip-inline;` so it flips near edges
4. Combine with Popover API: button popovertarget + [popover] gives top-layer, light-dismiss, Esc handling for free
5. Feature-detect `@supports (anchor-name: --a)` and fall back to fixed positioning or JS library where unsupported
6. Test scroll containers, zoom, and trigger near each viewport edge

### Example: Anchored tooltip

```
.trigger{anchor-name:--tip;}
.tooltip{position:fixed;position-anchor:--tip;position-area:top center;
 position-try-fallbacks:flip-block;margin-bottom:.5rem;}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Tooltip stays attached during scroll/resize without JS
- [ ] Flips instead of clipping at viewport edges
- [ ] Esc/light-dismiss work via Popover API

## Pitfalls

- Duplicate anchor-name on multiple triggers causing wrong attachment
- Forgetting positioned element needs position:fixed/absolute
- Relying on it in browsers without support and no fallback

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
