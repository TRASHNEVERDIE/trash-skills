---
name: css-cascade-layers-architecture
description: Organize CSS specificity with cascade layers so utilities, components, and overrides win predictably without !important wars.
---

# Css Cascade Layers Architecture

Organize CSS specificity with cascade layers so utilities, components, and overrides win predictably without !important wars.

## When to use

- Third-party CSS, resets, components, and utilities fight over specificity
- Team keeps adding !important or longer selectors to win
- You are migrating a legacy stylesheet incrementally

## Workflow

1. Declare layer order once at the top of the entry file: `@layer reset, base, components, utilities, overrides;` — first declaration fixes order
2. Move reset/normalize into reset, element defaults into base, component classes into components
3. Put single-purpose utilities in utilities so they beat components regardless of selector specificity
4. Leave unlayered author CSS only for intentional top priority — unlayered styles beat all layered styles
5. Import vendor CSS with `@import url(...) layer(vendor);` placing vendor before components in order
6. Audit with DevTools Layers panel; remove !important where layer order now resolves conflict (note: !important reverses layer order)

### Example: Layer order

```
@layer reset, vendor, base, components, utilities;
@layer components { .btn { padding:.5rem 1rem; } }
@layer utilities { .p-0 { padding:0; } }
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] No !important needed for utility-over-component overrides
- [ ] Layer order declared in exactly one place
- [ ] Vendor styles do not override components unexpectedly

## Pitfalls

- Forgetting unlayered CSS wins over layered — a stray global rule silently beats everything
- Using !important inside layers without knowing order inverts
- Declaring layers in multiple files in different orders; first wins, rest ignored for ordering

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
