---
name: color-system-contrast-palette
description: Build a color palette system with accessible contrast pairings, semantic roles, and tested state colors.
---

# Color System Contrast Palette

Build a color palette system with accessible contrast pairings, semantic roles, and tested state colors.

## When to use

- Creating or fixing a product color palette
- Brand colors fail accessibility on real backgrounds
- States (hover, error, success) are improvised per screen

## Workflow

1. **Start from semantic roles** — surface, text, border, action, feedback — assign brand hues to roles instead of using them raw.
2. **Build tonal scales** — 10-step scales per hue with perceptually even steps; test adjacent-step contrast for borders and dividers.
3. **Precompute pairings** — publish approved foreground/background combinations meeting 4.5:1 text and 3:1 large/UI contrast.
4. **Design feedback colors** — error, warning, success, info distinct from brand and from each other, never color-alone for meaning.
5. **Define state transformations** — hover/active/disabled derived by consistent lightness shifts, verified per role.
6. **Test in context** — real screens, photos, charts, and dark surfaces — swatch approval is not validation.
7. **Document usage ratios** — dominant, supporting, and accent proportions so screens stay balanced across teams.

## Quality checks

- [ ] Every text/background pairing in use meets WCAG contrast
- [ ] Feedback colors are distinguishable and not color-alone
- [ ] State colors follow a consistent derivation rule
- [ ] Palette tested on real screens, not only swatches
- [ ] Semantic roles documented with do/don't examples

## Pitfalls

- **Brand color used for text at 2.8:**1 because it 'looks fine'
- **Pure grey disabled text that vanishes:**
- **Success green identical to brand green causing confusion:**
- **Palette approved in light mode only:**

## Deliverable

A palette with tonal scales, semantic roles, approved pairings, and state rules.


## Notes

- Separate observation, interpretation, and recommendation in every artifact.
- Adapt depth to risk: high-stakes, irreversible decisions deserve the full method.
- Version artifacts with dates so teams know which guidance is current.
