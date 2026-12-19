---
name: accessibility-color-contrast-audit
description: Audit and fix color contrast for text, UI components, and states to WCAG AA/AAA ratios.
---

# Accessibility Color Contrast Audit

Audit and fix color contrast for text, UI components, and states to WCAG AA/AAA ratios.

## When to use

- Text fails contrast on brand backgrounds/gradients/images
- Placeholder/disabled/hover states unreadable
- Design system colors need accessible pairings

## Workflow

1. Inventory text/background pairings including hover, focus, disabled, placeholder, text over images/gradients (test worst-case area)
2. Measure ratios: 4.5:1 normal text AA, 3:1 large text (≥24px or 19px bold) and UI components/graphical objects
3. Fix by adjusting lightness of foreground/background token, not opacity hacks over unknown backgrounds
4. Do not rely on color alone: add icon/text/underline for links, errors, required fields, chart series
5. Encode approved pairings as design tokens; add automated checks (axe/pa11y) in CI for regressions
6. Verify in dark mode and forced-colors mode (Windows High Contrast)

### Example: Contrast tokens

```
/* --text on --bg = 12.6:1; --accent-text on --accent-bg = 4.8:1 (AA) */
:root{--text:#1a1a1a;--bg:#ffffff;--accent-bg:#0b5cad;--accent-text:#ffffff;}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] All text pairings meet AA ratios
- [ ] Information not conveyed by color alone
- [ ] Automated contrast checks run in CI

## Pitfalls

- Light gray placeholder text failing ratio
- Text over photo without overlay/scrim guaranteeing contrast
- Checking only default state, missing hover/disabled

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
