---
name: lottie-animation-workflow
description: "Create lightweight vector animations for apps and web with performance budgets and fallbacks."
---

# Lottie Animation Workflow

Create lightweight vector animations for apps and web with performance budgets and fallbacks.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- An app needs animated icons or loaders.
- GIFs are too heavy for the interface.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Design in vector shapes that convert cleanly, avoiding raster effects.
2. Animate transform and opacity for smooth, cheap playback.
3. Keep layer count and path complexity within a size budget.
4. Set loop, speed, and trigger behavior per use case.
5. Test on low-end Android devices for frame drops.
6. Provide static poster frames for reduced motion and failures.
7. Hand off JSON with naming and version notes for developers.

## Quality checks

- [ ] File size stays within budget.
- [ ] Animation loops seamlessly where needed.
- [ ] Playback is smooth on low-end phones.
- [ ] Static fallback communicates the same state.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- After Effects effects that do not export.
- Huge files for tiny icons.
- No reduced-motion alternative.
- Animations that block user input.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.
