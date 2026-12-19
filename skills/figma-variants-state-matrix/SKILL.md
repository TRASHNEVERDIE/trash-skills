---
name: figma-variants-state-matrix
description: Build complete variant state matrices in Figma covering interaction, validation, and responsive states without gaps.
---

# Figma Variants State Matrix

Build complete variant state matrices in Figma covering interaction, validation, and responsive states without gaps.

## When to use

- Components miss hover, focus, disabled, or error states in handoff
- Developers guess states designers never drew
- Auditing a library for state completeness

## Workflow

1. **List state dimensions** — interaction (default/hover/active/focus/disabled), validation (error/success), content (empty/loading), size.
2. **Build the matrix grid** — rows x columns for two main dimensions; park rare combinations as documented exceptions.
3. **Design focus visibly** — focus ring distinct from hover, meeting contrast requirements, never removed for aesthetics.
4. **Cover content extremes** — long labels, missing images, zero and overflow counts within the relevant variants.
5. **Check state transitions** — what changes between states (color only? layout shift?) and whether motion is specified.
6. **Name variants parseably** — Property=Value naming consistent so Dev Mode and code mapping stay clean.
7. **QA against the matrix** — toggle through every variant; look for alignment drift and inconsistent padding between states.

## Quality checks

- [ ] All interaction and validation states exist
- [ ] Focus state is visible and distinct
- [ ] Content extremes are represented
- [ ] Variant naming is consistent and parseable
- [ ] No layout shift between states unless intentional

## Pitfalls

- Hover designed, focus forgotten
- Error state shown only in a separate mockup
- Disabled state indistinguishable from default
- Matrix so large no one maintains it

## Deliverable

A state matrix per component with naming convention and a completeness checklist.


## Notes

- Separate observation, interpretation, and recommendation in every artifact.
- Adapt depth to risk: high-stakes, irreversible decisions deserve the full method.
- Version artifacts with dates so teams know which guidance is current.
