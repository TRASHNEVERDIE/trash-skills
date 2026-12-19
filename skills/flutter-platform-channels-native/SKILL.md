---
name: flutter-platform-channels-native
description: Call Android and iOS native APIs from Flutter through MethodChannel and EventChannel with typed, tested contracts.
---

# Flutter Platform Channels Native

Platform channels are the escape hatch when no plugin exists. Treat the channel contract like an API: versioned, typed, and error-aware.

## When to use

- Accessing device sensors, intents, or SDKs without a Flutter plugin
- Streaming native events such as connectivity or location into Dart
- Wrapping a company native library for Flutter use

## Key concepts

- MethodChannel with invokeMethod and PlatformException
- EventChannel with stream handlers on both platforms
- StandardMessageCodec types: maps, lists, strings, numbers, byte arrays
- Pigeon for generated type-safe channel code

## Workflow

1. Define the contract first: method names, argument maps, return types, and error codes
2. Implement the Dart side behind a repository interface so it can be mocked in tests
3. Write Kotlin and Swift handlers that validate arguments and reply exactly once
4. Map native errors to PlatformException codes the Dart side switches on
5. Use EventChannel for streams and cancel native listeners in onCancel
6. Consider Pigeon once the surface grows beyond a few methods
7. Test on real Android and iOS devices, including error and null cases

## Quality checks

- Every method returns or throws on both platforms, never hangs
- Invalid arguments produce a typed error, not a native crash
- Streams stop emitting after the Dart subscription cancels
- Unit tests cover the Dart wrapper with a mock channel

## Pitfalls

- Passing untyped maps everywhere until a typo becomes a runtime crash
- Replying twice or never from a native handler
- Doing heavy native work on the platform main thread
- Forgetting to register the handler after an engine or activity restart
