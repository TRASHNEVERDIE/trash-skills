---
name: react-native-detox-e2e-testing
description: Test React Native flows end to end with Detox on real simulators and emulators, synchronised without sleeps.
---

# React Native Detox E2E Testing

Detox waits for the app to idle instead of sleeping, which makes tests faster and less flaky when matchers are stable.

## When to use

- Critical flows: login, checkout, onboarding
- Regression protection before store releases
- CI end-to-end runs on iOS simulators and Android emulators

## Key concepts

- Detox configuration, device targets, and app builds
- testID matchers and by.text, by.label queries
- Synchronisation with network and animation idle states
- Artifacts: screenshots, videos, and logs on failure

## Workflow

1. Add stable testIDs to interactive elements in the app code
2. Build a dedicated test configuration pointing at a staging backend
3. Write tests as user flows with arrange, act, and assert steps
4. Rely on Detox synchronisation; ban fixed sleeps except documented cases
5. Seed or mock backend data so tests are deterministic
6. Capture screenshots and logs on failure for CI debugging
7. Keep the suite focused on critical paths; unit tests cover the rest

## Quality checks

- Suite passes repeatedly in CI without flaky retries
- Failures produce screenshots and logs that identify the step
- Tests run against staging data that resets between runs
- Runtime stays short enough to run on every release candidate

## Pitfalls

- Matching by visible text that changes with copy or language
- Sleeping for seconds instead of waiting for conditions
- Testing against production data or real user accounts
- Letting the E2E suite grow until nobody runs it
