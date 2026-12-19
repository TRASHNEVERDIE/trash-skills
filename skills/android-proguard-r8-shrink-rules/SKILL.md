---
name: android-proguard-r8-shrink-rules
description: Shrink and obfuscate Android release builds with R8 while keeping reflection, serialization, and JNI entry points intact.
---

# Android Proguard R8 Shrink Rules

R8 removes unused code and renames the rest. Anything reached only by reflection, JSON field names, or native code needs explicit keep rules.

## When to use

- Reducing APK or bundle size before a store release
- Fixing release-only crashes that debug builds never show
- Adding a library that ships consumer ProGuard rules

## Key concepts

- minifyEnabled and shrinkResources in the release build type
- proguard-rules.pro keep, keepclassmembers, and dontwarn directives
- Mapping file for deobfuscating stack traces
- R8 full mode and missing-rules output

## Workflow

1. Enable minify and shrinkResources on a release candidate, not on release day
2. Build and run the minified variant through the full manual test pass
3. Add keep rules for serialization models, reflection targets, and JNI methods with a comment explaining each
4. Prefer library consumer rules and annotations such as @Keep over broad package keeps
5. Check the missing-rules and usage reports to see what was removed
6. Upload the mapping file to your crash reporter for every release
7. Compare size and startup time before and after to confirm the win

## Quality checks

- Release build passes the same flows as debug, especially login and parsing
- Crash reports deobfuscate to readable class and method names
- No broad -keep class ** rules defeating shrinking
- Bundle size reduction is measured, not assumed

## Pitfalls

- Testing only debug builds and discovering R8 breakage from user reviews
- Keeping entire packages to silence one warning
- Forgetting mapping files, making production crashes unreadable
- Obfuscating enum or JSON field names that the server depends on
