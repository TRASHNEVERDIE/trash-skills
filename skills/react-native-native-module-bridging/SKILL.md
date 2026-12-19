---
name: react-native-native-module-bridging
description: Expose native Android and iOS functionality to React Native as a typed module with events and error handling.
---

# React Native Native Module Bridging

A good native module hides platform detail behind a small typed JavaScript API. Design the JS surface first, then implement both platforms to match.

## When to use

- Wrapping a native SDK with no React Native package
- Accessing sensors, intents, or system services from JS
- Publishing a reusable library for other teams

## Key concepts

- TurboModule codegen specs or classic bridge modules
- Promise-based methods and event emitters
- TypeScript definitions as the public contract
- Android Kotlin and iOS Swift implementations with parity

## Workflow

1. Write the TypeScript API first: methods, types, events, and error codes
2. Generate or mirror the native spec so both platforms implement the same contract
3. Implement Android in Kotlin, validating arguments and rejecting promises with codes
4. Implement iOS in Swift with identical behaviour, including edge cases
5. Emit events through a typed emitter and remove listeners on unmount
6. Write an example app exercising every method for manual verification
7. Document installation, permissions, and platform differences in the README

## Quality checks

- Every method resolves or rejects on both platforms, never hangs
- Error codes match the documented contract
- Events stop after unsubscribe and do not leak listeners
- The example app builds from a clean install following only the README

## Pitfalls

- Letting Android and iOS APIs drift until JS needs platform checks everywhere
- Blocking the native main thread with heavy work
- Returning untyped dictionaries that break silently on change
- Forgetting ProGuard keep rules for bridged classes in release builds
