---
name: frontend-design-system-tokens
description: Define design tokens (color, spacing, type, radius) as single source of truth generating CSS variables and platform outputs.
---

# Frontend Design System Tokens

Define design tokens (color, spacing, type, radius) as single source of truth generating CSS variables and platform outputs.

## When to use

- Design and code values drift; hard-coded values everywhere
- Multi-brand/platform theming needed
- Figma variables and CSS variables out of sync

## Workflow

1. Define primitive tokens (blue-600, space-4) and semantic tokens (color-action-primary) referencing primitives
2. Store tokens in versioned JSON (W3C DTCG format) and generate CSS custom properties, Tailwind theme, iOS/Android outputs via Style Dictionary or similar
3. Name by purpose for semantic layer; components consume semantic tokens only
4. Theme by swapping semantic token values per brand/mode, not component CSS
5. Add token change process: design review, contrast check for color pairs, deprecation alias period
6. Lint codebase for hard-coded hex/px in components to prevent drift

### Example: Token source

```
{ "color": { "action": { "primary": { "$value": "{color.blue.600}", "$type":"color" } } } }
/* generates: --color-action-primary: #0b5cad; */
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Components use semantic tokens exclusively
- [ ] One token change propagates to all platforms
- [ ] Contrast validated for semantic color pairs

## Pitfalls

- Components referencing primitive colors directly blocking re-theme
- Token file edited in generated output instead of source
- No deprecation path breaking consumers on rename

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
