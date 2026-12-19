---
name: variable-font-workflow
description: "Use variable font axes for responsive type, animation, and performance without shipping a dozen static files."
---

# Variable Font Workflow

Use variable font axes for responsive type, animation, and performance without shipping a dozen static files.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- A site needs many weights or widths.
- Type should adapt to viewport or animate smoothly.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Audit which axes the font actually offers: weight, width, optical size, grade.
2. Map each axis to a design decision, not to decoration.
3. Define named instances for the styles the system officially supports.
4. Set font-variation-settings through tokens so values stay consistent.
5. Use optical sizing for large display versus small text automatically.
6. Subset and check file size against the static files it replaces.
7. Provide static fallbacks and test browsers without variable support.

## Quality checks

- [ ] Total font payload drops or stays justified.
- [ ] Intermediate weights render without faux bolding.
- [ ] Optical sizes improve small-text legibility.
- [ ] No layout shift when the font swaps in.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- Animating axes on long body text.
- Exposing infinite values with no system limits.
- Forgetting fallback for older browsers.
- Assuming every axis exists in every family.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.
