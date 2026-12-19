---
name: typography-scale-system
description: Create a typography scale with hierarchy, line-height, and responsive rules that keep text readable across devices.
---

# Typography Scale System

Create a typography scale with hierarchy, line-height, and responsive rules that keep text readable across devices.

## When to use

- Type sizes proliferate across screens and teams
- Hierarchy is unclear; everything shouts or whispers
- Responsive text breaks layouts or readability

## Workflow

1. **Choose a modular ratio** — 1.2-1.333 scale from a 16px base; fewer steps, clearer hierarchy than arbitrary sizes.
2. **Assign semantic styles** — display, heading, body, caption, label mapped to scale steps with weight and line-height per style.
3. **Set line-height by size** — tighter for large headings (~1.1-1.2), generous for body (~1.5); test with real paragraphs.
4. **Control measure** — 45-75 characters per line for body text; constrain containers, not just font size.
5. **Define responsive behavior** — scale steps shift at breakpoints or use fluid clamp(); minimum body size never below 14-16px.
6. **Handle truncation and overflow** — ellipsis, wrapping, and hyphenation rules for labels, tables, and buttons.
7. **Test with real content** — long words, other languages, numbers, and user-generated text at 200% zoom.

## Quality checks

- [ ] Scale steps are limited and hierarchically distinct
- [ ] Body text meets size, line-height, and measure guidance
- [ ] Responsive/fluid rules are specified per breakpoint
- [ ] Truncation rules exist for constrained components
- [ ] Tested at 200% zoom and with long content

## Pitfalls

- **12 text styles differing by 1px:**
- **Light grey small text for 'elegance':**
- **Fixed pixel heights clipping scaled text:**
- **Hierarchy by color alone instead of size/weight:**

## Deliverable

A type scale with semantic styles, line-heights, responsive rules, and usage examples.


## Notes

- Write findings in the audience's language, with jargon defined or removed.
- Close the loop: note what changed because of this work, or why nothing did.
- Involve the people who must act on the outcome from the start, not at the readout.
