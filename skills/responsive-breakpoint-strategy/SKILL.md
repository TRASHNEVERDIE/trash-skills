---
name: responsive-breakpoint-strategy
description: Set responsive breakpoints from content needs, with layout, navigation, and component behavior defined per range.
---

# Responsive Breakpoint Strategy

Set responsive breakpoints from content needs, with layout, navigation, and component behavior defined per range.

## When to use

- Layouts break at in-between widths
- Breakpoints copied from device lists, not content
- Components need different behavior, not just scaling

## Workflow

1. **Break where content breaks** — resize until layout fails; that width, not a device name, earns a breakpoint.
2. **Limit breakpoint count** — 3-5 major breakpoints; minor adjustments via fluid sizing and container queries.
3. **Define per-range behavior** — navigation pattern, column count, component density, and what hides or moves.
4. **Use container queries** — components respond to their container, enabling reuse in sidebars and modals.
5. **Design the in-between** — test just above and below each breakpoint, plus split-screen and zoomed views.
6. **Handle orientation and foldables** — landscape phones and folding postures as first-class layouts where audience warrants.
7. **Document in tokens** — breakpoint values as shared tokens; design and code reference the same numbers.

## Quality checks

- [ ] Breakpoints derive from content failure points
- [ ] Each range defines nav, columns, and density
- [ ] Components adapt via container where reused
- [ ] Edge widths around breakpoints are tested
- [ ] Breakpoint tokens shared by design and code

## Pitfalls

- **Designing for three device widths only:**
- **Hiding critical content on mobile instead of reflowing:**
- **Breakpoints in design differing from code:**
- **Text lines stretching unreadably wide on desktop:**

## Deliverable

A breakpoint system with per-range layout rules and component behavior matrix.


## Notes

- Close the loop: note what changed because of this work, or why nothing did.
- Involve the people who must act on the outcome from the start, not at the readout.
- Separate observation, interpretation, and recommendation in every artifact.
