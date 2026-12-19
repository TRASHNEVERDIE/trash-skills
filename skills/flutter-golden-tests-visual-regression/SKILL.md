---
name: flutter-golden-tests-visual-regression
description: Catch Flutter UI regressions with golden tests across themes, sizes, and text scales.
---

# Flutter Golden Tests Visual Regression

Golden tests turn visual review into an automated check. They are brittle by nature, so control fonts, sizes, and platform rendering.

## When to use

- Protecting design-system components from accidental visual changes
- Reviewing theme, dark mode, or typography updates
- Verifying layouts at phone, tablet, and large-text sizes

## Key concepts

- matchesGoldenFile matcher in flutter_test
- Golden file naming per variant, theme, and size
- Font loading in tests via FontLoader
- CI comparison with --update-goldens only after human review

## Workflow

1. Pick stable, high-value surfaces: design-system widgets and key screens
2. Pump widgets inside a fixed-size MaterialApp with explicit theme and text scale
3. Load real fonts in test setup so text metrics match production
4. Generate goldens locally, review every image by eye, then commit them
5. Run goldens in CI on one platform to avoid rendering differences
6. When a test fails, inspect the diff image before deciding bug or intended change
7. Update goldens in the same pull request as the intentional visual change

## Quality checks

- Golden failures show a clear diff a reviewer can judge in seconds
- Dark mode, large text, and small-screen variants are covered
- Tests pass repeatedly in CI without flaky pixel differences
- No golden is updated blindly to make CI green

## Pitfalls

- Golden-testing entire screens with live data and timestamps
- Generating goldens on different operating systems and fighting pixel noise
- Skipping font loading so tests render with a fallback font
- Treating every failure as a reason to re-record instead of investigating
