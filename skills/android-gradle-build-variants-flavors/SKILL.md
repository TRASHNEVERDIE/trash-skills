---
name: android-gradle-build-variants-flavors
description: Configure Android Gradle product flavors and build types for free/paid, staging/production, and white-label variants.
---

# Android Gradle Build Variants Flavors

Flavors multiply your test matrix, so keep them few and purposeful. Each variant should differ in configuration, not in duplicated code.

## When to use

- Free and paid editions with different application IDs
- Staging and production backends in one codebase
- White-label builds with different branding and endpoints

## Key concepts

- productFlavors with flavorDimensions
- BuildConfig fields and resValue per flavor
- Source sets: src/main, src/free, src/paid, src/staging
- applicationIdSuffix and versionNameSuffix for side-by-side installs

## Workflow

1. List what actually varies: endpoint, branding, features, or store listing
2. Define one flavor dimension at a time and name flavors by purpose
3. Put shared code in main and only overrides in flavor source sets
4. Inject endpoints and keys via BuildConfig from gradle properties, never hardcode secrets
5. Give debug and staging builds an applicationId suffix so they install beside production
6. Build every variant in CI so a broken paid flavor is caught before release day
7. Document which variant ships where and who signs each one

## Quality checks

- All variants assemble and pass unit tests in CI
- Staging builds cannot accidentally point at the production backend
- Free and paid builds install side by side without data clashes
- No secret keys are committed in flavor configuration

## Pitfalls

- Copy-pasting whole screens per flavor instead of using interfaces or flags
- Creating so many flavor combinations that nobody tests them all
- Hardcoding production URLs in main and overriding them in only some flavors
- Forgetting that each flavor needs its own Play listing and signing review
