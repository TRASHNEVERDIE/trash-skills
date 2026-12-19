---
name: design-handoff-to-developers
description: "Package designs for engineering with specs, states, assets, and edge cases that prevent guesswork."
---

# Design Handoff to Developers

Package designs for engineering with specs, states, assets, and edge cases that prevent guesswork.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- Developers keep asking what designs omit.
- Built UI drifts from approved mockups.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Annotate spacing, type, and color through tokens, not screenshots.
2. Specify every state: hover, focus, disabled, loading, error, empty.
3. Provide responsive behavior rules, not just three static frames.
4. Export assets at needed densities with clear naming.
5. Write content rules: truncation, wrapping, and character limits.
6. Walk through the design live and record decisions in the file.
7. Review the built version against design and log differences.

## Quality checks

- [ ] No state is left to developer invention.
- [ ] Assets arrive named and sized correctly.
- [ ] Edge cases have designed answers.
- [ ] Design QA pass happens before release.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- Handing over a Figma link with no notes.
- Designing only the happy path.
- Pixel specs with no responsive rules.
- Skipping review of the built product.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.
