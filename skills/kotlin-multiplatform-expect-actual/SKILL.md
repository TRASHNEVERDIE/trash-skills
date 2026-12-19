---
name: kotlin-multiplatform-expect-actual
description: Share Kotlin code across Android and iOS with expect/actual declarations kept small and platform behaviour isolated.
---

# Kotlin Multiplatform Expect Actual

Kotlin Multiplatform shares logic well when platform seams are narrow. Every expect declaration is a promise each target must keep.

## When to use

- Sharing business logic, models, and networking between Android and iOS
- Accessing platform APIs such as storage, dates, or UUIDs from common code
- Evaluating KMP for an existing Android codebase

## Key concepts

- expect/actual classes, functions, and typealiases
- Common, androidMain, and iosMain source sets
- Ktor and kotlinx.serialization in common code
- SKIE or careful Swift interop for Flow and sealed types

## Workflow

1. Move pure logic, models, and validation into common code first
2. Define expect declarations only for true platform differences, with common-friendly signatures
3. Implement actuals using platform APIs, keeping behaviour identical including error cases
4. Keep UI native unless the team deliberately adopts Compose Multiplatform
5. Test common code once with commonTest, plus platform tests for each actual
6. Mind iOS interop: Flows, generics, and default arguments need deliberate exposure
7. Version the shared module and release it like a library, not a folder copy

## Quality checks

- Common tests pass on both Android and iOS targets
- Platform actuals behave identically for edge cases and errors
- Swift callers see a clean API without Kotlin-specific awkwardness
- No platform types leak into common signatures

## Pitfalls

- Declaring expect for everything and recreating two codebases with extra steps
- Letting Android-only libraries creep into common code
- Ignoring iOS threading rules when calling shared code from Swift
- Sharing UI prematurely before logic sharing proves value
