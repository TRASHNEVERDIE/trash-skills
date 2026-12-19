---
name: android-instrumented-ui-testing-espresso
description: Write Android instrumented UI tests with Espresso, idling resources, and hermetic test data.
---

# Android Instrumented Ui Testing Espresso

Espresso synchronises with the UI thread automatically, but background work needs idling resources or tests flake under load.

## When to use

- Verifying critical Android flows on emulators and devices
- Regression tests for navigation, forms, and lists
- Accessibility checks inside UI tests

## Key concepts

- Espresso onView, withId, withText, and ViewActions
- IdlingResource for network, database, and animations
- ActivityScenario and fragment testing
- Test data seeding through repositories or fakes

## Workflow

1. Replace production dependencies with fakes through dependency injection in tests
2. Seed deterministic data before launching the screen under test
3. Register idling resources for async work Espresso cannot see
4. Match views by ID and content description, not fragile text positions
5. Assert navigation outcomes and visible state, not implementation details
6. Disable animations on test devices for stability
7. Run tests on a device matrix covering API levels you support

## Quality checks

- Tests pass on repeat runs and in CI without retries
- Failures show the view hierarchy for diagnosis
- No test depends on live network or real accounts
- Critical flows run in minutes, not tens of minutes

## Pitfalls

- Thread.sleep calls scattered through tests
- Matching by text that localisation will change
- Testing implementation details that break on harmless refactors
- One giant test covering every flow, failing without localisation
