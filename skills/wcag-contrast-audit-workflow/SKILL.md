---
name: wcag-contrast-audit-workflow
description: Audit interfaces against WCAG contrast requirements systematically, including text, UI components, and states.
---

# Wcag Contrast Audit Workflow

Audit interfaces against WCAG contrast requirements systematically, including text, UI components, and states.

## When to use

- Preparing for WCAG 2.2 AA compliance
- Design reviews argue about whether text is 'readable enough'
- Fixing contrast without destroying brand identity

## Workflow

1. **Inventory text and UI pairs** — every foreground/background combination including hover, disabled, placeholder, and text on images.
2. **Measure correctly** — 4.5:1 normal text, 3:1 large text and UI components/graphics; use tools on rendered pixels, not token intentions.
3. **Check non-text contrast** — icons, borders, focus indicators, and chart elements at 3:1 against adjacent colors.
4. **Fix at token level** — adjust semantic tokens once rather than patching screens; re-verify all consumers.
5. **Handle text over media** — scrims, overlays, or solid backing guaranteeing ratio across image variations.
6. **Document exceptions honestly** — logotypes and incidental text exemptions noted; disabled states improved beyond minimum where feasible.
7. **Regression-test** — automated checks in CI/design linting catch new low-contrast pairings.

## Quality checks

- [ ] All states and placeholders included in inventory
- [ ] Ratios measured on rendered output
- [ ] Non-text elements checked at 3:1
- [ ] Fixes applied via tokens, verified globally
- [ ] Automated regression checks in place

## Pitfalls

- **Checking only default body text:**
- **Trusting token names instead of measuring:**
- **Light grey placeholder as the only label:**
- **Fixing one screen, breaking another sharing the token:**

## Deliverable

A contrast audit register with ratios, fixes at token level, and regression checks.


## Notes

- Write findings in the audience's language, with jargon defined or removed.
- Close the loop: note what changed because of this work, or why nothing did.
- Involve the people who must act on the outcome from the start, not at the readout.
