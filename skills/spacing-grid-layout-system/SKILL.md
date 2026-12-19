---
name: spacing-grid-layout-system
description: Define spacing, grid, and layout rules that produce consistent alignment and rhythm across screens and breakpoints.
---

# Spacing Grid Layout System

Define spacing, grid, and layout rules that produce consistent alignment and rhythm across screens and breakpoints.

## When to use

- Screens feel 'off' despite good components
- Spacing values are invented per screen
- Responsive layouts break between breakpoints

## Workflow

1. **Adopt a spacing scale** — 4pt or 8pt base scale with named steps; ban off-scale values in design and code.
2. **Distinguish inset, stack, inline** — padding inside components, vertical rhythm between blocks, horizontal gaps — named separately.
3. **Define the column grid** — columns, gutters, margins per breakpoint with max content width for readability.
4. **Set alignment rules** — baseline alignment for text+icon pairs, optical adjustments documented where math looks wrong.
5. **Specify density modes** — comfortable vs compact spacing tokens for data-heavy vs consumer surfaces.
6. **Handle safe areas and chrome** — notches, browser bars, and sticky elements included in layout specs.
7. **Audit with overlays** — grid and spacing overlays in design QA catch drift before release.

## Quality checks

- [ ] All spacing values come from the named scale
- [ ] Grid, gutters, and margins defined per breakpoint
- [ ] Density modes use tokens, not one-off tweaks
- [ ] Safe areas and sticky chrome accounted for
- [ ] QA overlay check is part of review

## Pitfalls

- **Eyeballing spacing screen by screen:**
- **Margins collapsing unpredictably between components:**
- **Designing only at one perfect viewport width:**
- **Optical misalignment dismissed as pixel-perfectionism:**

## Deliverable

A spacing scale, grid spec per breakpoint, density rules, and QA overlay guidance.


## Notes

- Time-box the work and share interim findings early; late perfection helps no decision.
- Write findings in the audience's language, with jargon defined or removed.
- Close the loop: note what changed because of this work, or why nothing did.
