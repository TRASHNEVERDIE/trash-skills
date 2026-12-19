---
name: color-vision-safe-palettes
description: "Choose palettes that stay distinguishable for color-blind users in charts, maps, and status systems."
---

# Color-Vision-Safe Palettes

Choose palettes that stay distinguishable for color-blind users in charts, maps, and status systems.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- Charts rely on red versus green.
- A status system must work for everyone.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Simulate deuteranopia, protanopia, and tritanopia on real screens.
2. Separate categories by lightness as well as hue.
3. Add labels, patterns, shapes, or icons so color is never the only code.
4. Limit categorical palettes and order them by safe contrast pairs.
5. Check status colors with text labels, not dots alone.
6. Test in grayscale to confirm the lightness structure holds.
7. Document the palette with simulation screenshots for the team.

## Quality checks

- [ ] Categories survive all three simulations.
- [ ] Grayscale version keeps its meaning.
- [ ] Status is readable without color.
- [ ] Palette order is documented and reused.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- Red-green as the only distinction.
- Rainbow palettes with equal lightness.
- Testing only the swatches, not the chart.
- Assuming simulation equals lived experience.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.
