---
name: ui-design-fundamentals
description: Design clear app and web interfaces with strong hierarchy, spacing, and reusable components.
---

# UI Design Fundamentals

Good UI is invisible: people find the main action in seconds without reading instructions. This skill turns a rough screen idea into a tidy, buildable layout.

## When to use

- Designing a landing page, dashboard, game menu, or shop app screen
- Fixing a screen that feels crowded, messy, or confusing
- Handing a layout to a developer or building it in a no-code tool

## Key principles

- One primary action per screen; everything else is secondary
- Hierarchy comes from size, weight, color, and position — in that order
- Use an 8-point spacing scale: 4, 8, 16, 24, 32, 48
- Align everything to a grid; stray pixels read as mistakes
- Group related items close together, separate groups with space
- Consistency beats novelty: same button, same place, every screen

## Workflow

1. Write the screen's one job in a sentence, e.g. 'let buyers order via chat'.
2. List content in priority order before drawing anything.
3. Sketch 2-3 wireframes on paper or in Figma with grey boxes only.
4. Pick the layout where the main action is found fastest.
5. Apply spacing scale and align to a 4 or 8 column grid.
6. Style with one font family, 3 text sizes, and one accent color.
7. Build components (button, card, input) once and reuse them.
8. Add real content: longest names, real prices, empty states.
9. Test at phone width first; most Indonesian users are mobile-first.

## Quality checks

- [ ] Squint test: the main action and headline still stand out
- [ ] Every element aligns to the grid; no random gaps
- [ ] Tap targets are at least 44x44 px with space between them
- [ ] Text contrast passes WCAG AA (4.5:1 for body text)
- [ ] Screen still works with long text and missing images

## Pitfalls

- Too many accent colors competing for attention.
- Centering everything, which makes scanning slow.
- Tiny grey text on white that vanishes in sunlight.
- Designing only for desktop while users open it on phones.
- Decorating before the layout works in plain grey boxes.

## Example

A food stall ordering page: big photo, dish name, price, one green 'Order' button fixed at the bottom, everything else quieter.

## Quick tips

- Start simple, test at real size, then polish details.
- Keep source files organized so the next design is faster.
- Ask one honest viewer what they notice first; fix that first.
