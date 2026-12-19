---
name: color-blind-safe-visualization
description: Design charts and status systems distinguishable under color vision deficiency using redundant encoding.
---

# Color Blind Safe Visualization

Design charts and status systems distinguishable under color vision deficiency using redundant encoding.

## When to use

- Dashboards, charts, or status colors carry meaning
- Red/green used for success/error or gains/losses
- Data visualization accessibility review

## Workflow

1. **Simulate deficiency types** — deuteranopia, protanopia, tritanopia, and monochrome views of every chart and status set.
2. **Add redundant encoding** — labels, icons, patterns, line styles, and position so color is never the only channel.
3. **Choose safe palettes** — colorblind-safe categorical palettes (e.g. Okabe-Ito) tested at actual chart sizes.
4. **Direct-label series** — labels at line/bar ends beat legends requiring color matching.
5. **Fix status semantics** — success/error/warning get icons and text; red-green pairs replaced or reinforced.
6. **Check contrast in simulation** — distinguishability and contrast both verified, not assumed from palette claims.
7. **Test with users** — color-blind users validate real dashboards; simulation is a filter, not proof.

## Quality checks

- [ ] Simulated under major deficiency types
- [ ] No meaning carried by color alone
- [ ] Direct labels replace color-matching legends
- [ ] Status includes icon/text redundancy
- [ ] Palette verified at real sizes

## Pitfalls

- **Red vs green as the only distinction:**
- **Rainbow palette with 12 similar hues:**
- **Legend-only identification:**
- **Simulation screenshots never reviewed by users:**

## Deliverable

Accessible chart/status patterns with safe palettes and redundant encoding.


## Notes

- Version artifacts with dates so teams know which guidance is current.
- Keep raw evidence linked from every claim so a skeptic can audit the reasoning.
- Prefer the smallest test that could change your mind over a comprehensive study.
