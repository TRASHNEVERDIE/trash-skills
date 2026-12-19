---
name: roblox-ui-constraints-scaling
description: Build Roblox UI that scales across phone, tablet, PC, and console with constraints.
---

# Roblox UI Constraints Scaling

Build Roblox UI that scales across phone, tablet, PC, and console with constraints.

## When to use

Use constraints when GUI layouts break on different aspect ratios.

- HUDs with corner-anchored clusters.
- Menus that must fit small phone screens.
- Console-safe layouts with focus navigation.

## Workflow

1. Anchor elements to corners and edges with AnchorPoint set deliberately.
2. Use UIAspectRatioConstraint on buttons and icons.
3. Size with scale for layout, offset for fixed padding.
4. Cap sizes with UISizeConstraint min and max.
5. Test in Studio device emulator at phone, tablet, and TV sizes.
6. Keep touch targets at least roughly 44 pixels on phones.
7. Use AutomaticSize for text containers that grow with content.
8. Group related elements in frames that scale as one unit.

## Quality checks

- Layout holds at every tested resolution.
- Text never overflows its container.
- Touch targets are comfortably tappable on phones.
- Console focus order moves logically through menus.

## Pitfalls

- Pure offset sizing breaks on small screens.
- Pure scale sizing makes tiny text on phones.
- Forgetting AnchorPoint causes off-center scaling.
- Testing only at your monitor size hides every problem.

## Server authority

UI displays server state; button presses send requests the server validates.
