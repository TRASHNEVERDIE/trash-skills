---
name: dark-mode-color-adaptation
description: Adapt color systems for dark mode with elevation, contrast, and brand integrity instead of simple color inversion.
---

# Dark Mode Color Adaptation

Adapt color systems for dark mode with elevation, contrast, and brand integrity instead of simple color inversion.

## When to use

- Shipping dark mode or fixing a muddy inverted theme
- Brand colors vibrate or vanish on dark surfaces
- Images, shadows, and charts break in dark mode

## Workflow

1. **Rebuild surfaces, not invert** — dark greys with slight hue, elevation shown by lightness steps instead of shadows.
2. **Desaturate accents** — bright brand colors get muted variants to avoid vibration and halation on dark backgrounds.
3. **Re-check every pairing** — contrast ratios recalculated for dark surfaces; text opacity tiers retested.
4. **Handle imagery** — dim or scrim photos, provide dark variants for illustrations and logos, avoid pure white blocks.
5. **Adapt charts and feedback** — data colors retested for distinction on dark; error/success remain identifiable.
6. **Respect system setting** — follow OS preference with manual override; persist choice and avoid flash of wrong theme.
7. **Test in real darkness** — low-light viewing reveals glare, contrast, and pure-black smearing on OLED.

## Quality checks

- [ ] Surfaces use elevation lightness, not shadows alone
- [ ] Accents desaturated and contrast-verified
- [ ] Images/illustrations have dark treatment
- [ ] Theme follows system with override, no flash
- [ ] Tested in low-light conditions

## Pitfalls

- **Pure black backgrounds with pure white text glare:**
- **Inverting colors including photos:**
- **Brand color unchanged and vibrating:**
- **Dark mode as an afterthought palette swap:**

## Deliverable

A dark theme token set with surface elevation scale and verified pairings.


## Notes

- Keep raw evidence linked from every claim so a skeptic can audit the reasoning.
- Prefer the smallest test that could change your mind over a comprehensive study.
- Pilot on a small scale before rolling the method out to the whole team.
