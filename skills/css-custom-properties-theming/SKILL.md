---
name: css-custom-properties-theming
description: Build a themeable design system with CSS custom properties, color-scheme, and scoped overrides for dark mode and brands.
---

# Css Custom Properties Theming

Build a themeable design system with CSS custom properties, color-scheme, and scoped overrides for dark mode and brands.

## When to use

- App needs light/dark mode plus per-brand or per-section themes
- Colors are hard-coded across hundreds of rules
- Runtime theme switching without recompiling CSS is required

## Workflow

1. Define semantic tokens on :root: `--color-bg`, `--color-text`, `--color-accent` — name by purpose, not hue
2. Set `color-scheme: light dark` and define dark values under `@media (prefers-color-scheme: dark)` plus `[data-theme='dark']` for manual override
3. Scope overrides to subtrees: `.inverted { --color-bg: ...; }` so components re-theme without new classes
4. Register typed properties with `@property` when you need transitions/animations of custom values or guaranteed initial values
5. Use `var(--token, fallback)` only at consumption sites where token may be absent; avoid fallbacks masking missing definitions
6. Persist manual choice in localStorage and apply data-theme before first paint via inline script to avoid flash

### Example: Tokens

```
:root{color-scheme:light dark;--color-bg:#fff;--color-text:#111;}
[data-theme='dark']{--color-bg:#111;--color-text:#f5f5f5;}
body{background:var(--color-bg);color:var(--color-text);}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Theme switch causes no flash of wrong theme on reload
- [ ] Components contain zero hard-coded hex colors
- [ ] Contrast passes in both themes for text tokens

## Pitfalls

- Naming tokens by color (--blue-500 used as text) then dark mode breaks semantics
- Defining dark vars but forgetting color-scheme so scrollbars/form controls stay light
- Transitioning all properties on theme change causing jank

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
