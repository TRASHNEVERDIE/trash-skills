---
name: figma-variables-theming
description: "Use Figma variables and modes to theme components across brands, modes, and breakpoints."
---

# Figma Variables and Theming

Use Figma variables and modes to theme components across brands, modes, and breakpoints.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- One file must serve light, dark, and brand themes.
- Hard-coded colors slow every redesign.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Audit repeated values and promote them to variables.
2. Organize collections: primitives, semantic color, spacing, type.
3. Create modes for light, dark, and each brand variant.
4. Bind component fills, strokes, and text to semantic variables.
5. Use variable scopes so pickers show only relevant choices.
6. Test theme switching on real screens, not just swatches.
7. Document naming so designers and developers share vocabulary.

## Quality checks

- [ ] Theme switch updates whole screens cleanly.
- [ ] No hard-coded colors remain in components.
- [ ] Variable names match code tokens.
- [ ] Modes cover brand and appearance axes.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- Variables named by appearance only.
- Modes multiplied without a plan.
- Binding primitives directly in components.
- Testing themes on one artboard only.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.
