---
name: compose-material3-theming-dynamic-color
description: Theme a Jetpack Compose app with Material 3 colour schemes, dynamic colour, typography, and dark-mode support.
---

# Compose Material3 Theming Dynamic Color

A theme is a system: colour roles, type scale, and shapes applied consistently. Dynamic colour personalises, but brand colours still need a fallback.

## When to use

- Building or refreshing an Android app's visual identity
- Supporting light, dark, and Android 12+ dynamic colour
- Migrating from Material 2 to Material 3 components

## Key concepts

- MaterialTheme with lightColorScheme and darkColorScheme
- dynamicLightColorScheme and dynamicDarkColorScheme on Android 12+
- Typography and Shapes tokens
- Surface tonal elevation and colour role usage

## Workflow

1. Define brand colours as Material colour roles, not one-off hex values in screens
2. Provide full light and dark schemes and test both from the start
3. Enable dynamic colour with a brand fallback for older Android versions
4. Set a type scale and use text styles instead of hardcoded font sizes
5. Use colour roles semantically: primary for key actions, error for destructive states
6. Check contrast for text on every surface role in both themes
7. Preview key screens in light, dark, and dynamic colour before release

## Quality checks

- No hardcoded colours remain in composables outside the theme
- Dark mode is designed, not an inverted afterthought
- Dynamic colour looks intentional and brand fallback matches closely
- Contrast passes for body text and essential icons

## Pitfalls

- Sprinkling Color(0xFF...) literals through screens
- Using primary colour for everything until hierarchy disappears
- Forgetting status and navigation bar colours in dark mode
- Testing only the developer's wallpaper for dynamic colour
