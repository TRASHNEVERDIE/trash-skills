---
name: android-navigation-component-graphs
description: Structure Android screen flow with the Navigation Component, safe arguments, nested graphs, and deep links.
---

# Android Navigation Component Graphs

A single activity with a navigation graph keeps back-stack behaviour predictable. Model destinations and actions explicitly instead of manual fragment transactions.

## When to use

- Multi-screen apps with bottom navigation, tabs, or onboarding flows
- Passing typed arguments between fragments without bundle key typos
- Handling deep links and notifications that land on inner screens

## Key concepts

- NavController, NavHostFragment, and nav_graph XML or Compose NavHost
- Safe Args generated Directions and Args classes
- Nested graphs for auth, onboarding, and main flows
- popUpTo, launchSingleTop, and saveState/restoreState for tabs

## Workflow

1. Map every screen and entry point on paper before creating destinations
2. Group related destinations into nested graphs with a clear start destination
3. Define actions with popUpTo for login-to-home so Back does not return to login
4. Pass only IDs as arguments and load objects from a repository in the destination
5. Wire bottom navigation with NavigationUI so tab state is saved and restored
6. Add deep link URI patterns and test them with adb shell am start -a android.intent.action.VIEW
7. Handle unknown or stale deep links by falling back to the start destination

## Quality checks

- Back behaviour is correct from every screen, including after process death
- Rotating or backgrounding the app restores the current destination and arguments
- Tab switching preserves scroll position and form input
- Deep links open the right screen with the right data or a graceful fallback

## Pitfalls

- Passing whole parcelable objects that go stale instead of stable IDs
- Stacking duplicate destinations because launchSingleTop was omitted
- Manual fragment transactions fighting the NavController back stack
- Forgetting to clear the auth graph from the back stack after login
