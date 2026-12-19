---
name: css-nesting-authoring
description: Author maintainable nested CSS natively, mirroring component structure while avoiding specificity traps.
---

# Css Nesting Authoring

Author maintainable nested CSS natively, mirroring component structure while avoiding specificity traps.

## When to use

- Team wants SCSS-like nesting without a preprocessor
- Component styles are scattered and hard to co-locate
- You are migrating from Sass and need native equivalents

## Workflow

1. Nest pseudo-classes with `&:hover`, `&::before`, and state classes `&.is-active` inside the component rule
2. Nest media/container queries inside the rule they modify so breakpoints live with component
3. Use descendant nesting sparingly: `.card { .title {} }` compiles to descendant — prefer BEM-ish `&__title` is NOT valid native nesting for concatenation; use full class names
4. Keep nesting depth ≤3; flatten anything deeper to avoid specificity and readability debt
5. Replace Sass variables with custom properties and mixins with utility classes or @layer components
6. Verify build tooling/minifier supports nesting or transpiles it for target browsers

### Example: Nested button

```
.btn{padding:.5rem 1rem;&:hover{filter:brightness(1.1);}&.is-loading{opacity:.6;pointer-events:none;}
 @media (min-width:768px){padding:.75rem 1.5rem;}}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Nesting depth shallow and selectors predictable in DevTools
- [ ] No Sass-only syntax left (no & concatenation, no @mixin)
- [ ] Media queries co-located with components

## Pitfalls

- Assuming & concatenates like Sass — native nesting requires valid selector after &
- Over-nesting mirroring DOM tree, recreating brittle selectors
- Specificity creep from nested state selectors

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
