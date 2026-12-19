---
name: figma-component-properties
description: Use Figma component properties (boolean, text, instance swap, variant) to make components flexible without variant explosion.
---

# Figma Component Properties

Use Figma component properties (boolean, text, instance swap, variant) to make components flexible without variant explosion.

## When to use

- A component library has dozens of near-duplicate variants
- Designers detach instances to change icons or labels
- Building or refactoring a design system in Figma

## Workflow

1. **Audit variant dimensions** — list what actually varies (state, size, icon presence, label) and separate true variants from property-able options.
2. **Convert toggles to booleans** — optional icon, badge, or helper text become boolean properties instead of doubling variants.
3. **Expose text properties** — labels and placeholders editable from the properties panel, named as designers think ('Label', not 'Text 1').
4. **Use instance swap for icons** — nested icon instances swappable within a constrained preferred-values list.
5. **Nest thoughtfully** — expose nested component properties only where consumers legitimately need control; hide the rest.
6. **Name properties consistently** — same property names across components (State, Size, Disabled) so multi-select editing works.
7. **Document property usage** — each component page shows property table, defaults, and do/don't examples.

## Quality checks

- [ ] Variant count dropped without losing needed states
- [ ] Property names are consistent across the library
- [ ] Defaults match the most common usage
- [ ] Preferred swap values constrain choices sensibly
- [ ] Consumers can configure without detaching

## Pitfalls

- Boolean for everything, creating untested combinations
- Exposing internal layers as properties
- Inconsistent naming breaking multi-edit
- Properties with no documentation or defaults audit

## Deliverable

Refactored components with a property matrix, naming convention, and usage docs.


## Notes

- Involve the people who must act on the outcome from the start, not at the readout.
- Separate observation, interpretation, and recommendation in every artifact.
- Adapt depth to risk: high-stakes, irreversible decisions deserve the full method.
