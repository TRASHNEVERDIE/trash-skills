---
name: flutter-app-size-optimization
description: Measure and reduce Flutter app download size with deferred components, asset hygiene, and build analysis.
---

# Flutter App Size Optimization

Size work starts with measurement: the analyze-size output tells you whether code, assets, or native libraries dominate.

## When to use

- Store listing size warnings or high uninstall rates on low-storage devices
- Adding large media, fonts, or ML models to a Flutter app
- Preparing an Android App Bundle or iOS build for release

## Key concepts

- flutter build appbundle --analyze-size and DevTools size tool
- Deferred components and deferred Dart imports
- Asset variants, WebP images, and font subsetting
- Split debug info and obfuscation flags

## Workflow

1. Build a release bundle and open the size analysis before changing anything
2. Identify the top contributors: Dart code, native libraries, assets, or fonts
3. Compress and resize images to display size, preferring WebP over PNG for photos
4. Subset fonts to used glyphs and drop unused font weights
5. Move rarely used features behind deferred imports or on-demand resources
6. Remove unused packages and check transitive native libraries they drag in
7. Re-measure after each change and record size in the release notes

## Quality checks

- Download size per device configuration is known, not just universal APK size
- No unused assets or fonts ship in the bundle
- Deferred features load correctly online and fail gracefully offline
- Size regressions are caught by a CI threshold or release checklist

## Pitfalls

- Optimising Dart code when 80 percent of size is uncompressed images
- Shipping every font weight and style for two text styles
- Removing debug symbols needed to symbolicate crash reports
- Guessing instead of running the size analysis tool
