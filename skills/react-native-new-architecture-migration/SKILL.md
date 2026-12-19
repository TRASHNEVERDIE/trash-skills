---
name: react-native-new-architecture-migration
description: Migrate a React Native app to the New Architecture with Fabric, TurboModules, and bridgeless mode checks.
---

# React Native New Architecture Migration

The New Architecture replaces the bridge with JSI-based synchronous communication. Migration success depends mostly on library compatibility.

## When to use

- Upgrading React Native versions that default to the New Architecture
- Fixing interop issues with legacy native modules
- Improving startup and list performance on large apps

## Key concepts

- Fabric renderer and codegen for component specs
- TurboModules with typed spec files
- Interop layer for legacy modules and views
- newArchEnabled flags in gradle.properties and Podfile

## Workflow

1. Inventory native dependencies and check each for New Architecture support
2. Upgrade React Native in small steps, reading each version's migration notes
3. Enable the new architecture on a branch and build both platforms early
4. Convert your own native modules to TurboModule specs with codegen
5. Replace or patch libraries that break under Fabric or bridgeless mode
6. Run the full test suite plus manual passes over navigation, lists, and gestures
7. Measure startup time and frame rates before and after to confirm the benefit

## Quality checks

- Both platforms build and run with the new architecture enabled
- No red-box interop warnings in core flows
- Third-party native views render and receive events correctly
- Performance is equal or better than the old architecture baseline

## Pitfalls

- Upgrading React Native, navigation, and state libraries in one giant change
- Ignoring codegen spec mismatches that only fail at runtime
- Assuming a library works because it compiles, without exercising it
- Shipping without testing on a low-end Android device
