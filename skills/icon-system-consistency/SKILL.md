---
name: icon-system-consistency
description: Build an icon system with consistent grid, stroke, metaphor, and naming so icons are recognizable and maintainable.
---

# Icon System Consistency

Build an icon system with consistent grid, stroke, metaphor, and naming so icons are recognizable and maintainable.

## When to use

- Icons from mixed sources clash in style and weight
- Users misinterpret key action icons
- Icon library grows without governance

## Workflow

1. **Set the construction grid** — 24px grid, keylines, padding, and stroke width; corner radius and terminal style fixed.
2. **Choose metaphor standards** — one metaphor per concept across the product; test recognition for critical actions.
3. **Pair icons with labels** — icon-only allowed only for universally known actions with tooltips and accessible names.
4. **Name by meaning** — icon name describes function (delete) not drawing (trash-can) so metaphors can evolve.
5. **Design size variants** — optical adjustments at 16/20/24px; small sizes get simpler shapes, not just scaling.
6. **Specify color and state** — currentColor usage, disabled treatment, and selected/filled variants.
7. **Govern additions** — request process checks existing icons first; deprecate duplicates with aliases.

## Quality checks

- [ ] All icons share grid, stroke, and corner style
- [ ] Critical icons pass a recognition check with labels removed
- [ ] Icon-only actions have tooltips and accessible names
- [ ] Names describe function, not appearance
- [ ] Small sizes are optically adjusted

## Pitfalls

- **Mixing filled, outlined, and duotone randomly:**
- **Clever metaphors nobody recognizes:**
- **Icons as decoration replacing clear labels:**
- **Duplicate icons for the same concept:**

## Deliverable

An icon library with construction rules, naming, usage guidance, and governance.


## Notes

- Version artifacts with dates so teams know which guidance is current.
- Keep raw evidence linked from every claim so a skeptic can audit the reasoning.
- Prefer the smallest test that could change your mind over a comprehensive study.
