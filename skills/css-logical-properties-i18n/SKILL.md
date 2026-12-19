---
name: css-logical-properties-i18n
description: Write direction-agnostic CSS with logical properties so layouts flip correctly for RTL languages.
---

# Css Logical Properties I18N

Write direction-agnostic CSS with logical properties so layouts flip correctly for RTL languages.

## When to use

- Site will ship Arabic, Hebrew, or other RTL locales
- Margins/paddings using left/right break mirrored layouts
- You want one stylesheet for LTR and RTL

## Workflow

1. Replace margin-left/right with margin-inline-start/end, padding similarly, left/right positioning with inset-inline-start/end
2. Use text-align: start/end instead of left/right, and border-inline-start for accent borders
3. Set `dir` attribute on html per locale and `lang` correctly; test with dir=rtl toggle
4. Audit icons that imply direction (arrows, progress) — flip with `[dir='rtl'] .icon { transform: scaleX(-1); }` only where meaning is directional
5. Keep physical properties where direction must not flip: media scrubbers, maps, code blocks (add dir=ltr there)
6. Check flex/grid: they follow direction automatically; verify order makes sense when mirrored

### Example: Logical spacing

```
.card{margin-inline-start:1rem;padding-inline:1rem 1.5rem;border-inline-start:3px solid var(--accent);text-align:start;}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Layout mirrors correctly with only dir=rtl change, no extra stylesheet
- [ ] No horizontal overflow in RTL
- [ ] Directional icons flip, non-directional do not

## Pitfalls

- Translating text but leaving dir=ltr, breaking bidi punctuation
- Using float:left / text-align:left remnants in components
- Flipping logos or clocks that should not mirror

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
