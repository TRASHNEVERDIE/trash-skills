---
name: touch-target-sizing-audit
description: Audit touch target size and spacing against WCAG and platform guidelines across dense interfaces.
---

# Touch Target Sizing Audit

Audit touch target size and spacing against WCAG and platform guidelines across dense interfaces.

## When to use

- Mobile/tablet interfaces with dense controls
- Mis-taps reported in analytics or support
- WCAG 2.5.8 target size compliance

## Workflow

1. **Measure rendered targets** — actual hit areas, not icon glyph size; include padding that is truly tappable.
2. **Apply the standard** — WCAG 2.5.8 AA minimum 24x24 CSS px with spacing exceptions; platform guidance 44pt/48dp preferred.
3. **Check spacing between targets** — adjacent small targets need separation so a finger cannot hit both.
4. **Prioritize by frequency and harm** — primary and destructive actions get generous targets first.
5. **Fix dense patterns** — table row actions, calendar cells, and icon toolbars get expanded hit areas or overflow menus.
6. **Test with real fingers** — diverse hand sizes, one-handed, in motion; record mis-tap rate per control.
7. **Bake into components** — minimum target size enforced in component specs and design linting.

## Quality checks

- [ ] Hit areas measured, not icon sizes
- [ ] Targets meet WCAG minimum, platform size where feasible
- [ ] Spacing prevents adjacent mis-taps
- [ ] Destructive actions protected from accidents
- [ ] Component specs enforce minimums

## Pitfalls

- **24px icons with 24px hit areas in primary flows:**
- **Delete next to Edit with no gap:**
- **Links in dense text with no padding:**
- **Assuming mouse precision on touch devices:**

## Deliverable

A target-size audit map with mis-tap risks and component-level fixes.


## Notes

- Write findings in the audience's language, with jargon defined or removed.
- Close the loop: note what changed because of this work, or why nothing did.
- Involve the people who must act on the outcome from the start, not at the readout.
