---
name: svg-optimization-workflow
description: "Clean, compress, and systematize SVG icons and illustrations for crisp, fast web delivery."
---

# SVG Optimization Workflow

Clean, compress, and systematize SVG icons and illustrations for crisp, fast web delivery.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- Icon files are bloated or inconsistent.
- SVGs render differently across browsers.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Set a consistent viewBox grid and stroke or fill convention.
2. Remove editor metadata, hidden layers, and unused defs.
3. Simplify paths and round coordinates without visible damage.
4. Convert text to outlines only when font rendering is a risk.
5. Use currentColor so icons inherit theme colors.
6. Run an optimizer and compare before and after at large size.
7. Sprite or inline according to caching and theming needs.

## Quality checks

- [ ] Files shrink without visual change.
- [ ] Icons recolor through CSS.
- [ ] No embedded raster images sneaking in.
- [ ] Rendering matches across browsers.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- Optimizing until curves distort.
- Hard-coded fills blocking dark mode.
- Inconsistent grids across the icon set.
- Forgetting title or aria handling for meaning.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.
