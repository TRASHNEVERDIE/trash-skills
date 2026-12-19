---
name: focus-state-accessibility-design
description: "Design visible, consistent keyboard focus indicators for every interactive element in a product."
---

# Focus State Accessibility Design

Design visible, consistent keyboard focus indicators for every interactive element in a product.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- Keyboard users cannot see where they are.
- Focus outlines were removed for aesthetics.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Inventory interactive elements: links, buttons, inputs, cards, menus.
2. Design one focus style with strong contrast against every background.
3. Use outline plus offset so focus never merges with borders.
4. Keep focus order matching visual reading order.
5. Make focus visible on modals, drawers, and sticky headers.
6. Never rely on hover styles to double as focus styles.
7. Test full journeys with keyboard only and record traps.

## Quality checks

- [ ] Focus is visible on light and dark surfaces.
- [ ] Tab order matches the visual layout.
- [ ] No keyboard traps in overlays.
- [ ] Focus style is consistent product-wide.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- Removing outlines with no replacement.
- Focus color identical to brand links.
- Focus hidden under sticky headers.
- Custom widgets with no focus handling.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.
