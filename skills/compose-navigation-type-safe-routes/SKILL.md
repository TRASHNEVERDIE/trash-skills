---
name: compose-navigation-type-safe-routes
description: Define type-safe Jetpack Compose navigation routes with serializable destinations and validated arguments.
---

# Compose Navigation Type Safe Routes

String routes with manual argument parsing break silently. Serializable destination objects make routes compile-checked.

## When to use

- Replacing string-based Compose navigation routes
- Passing IDs and options between Compose screens
- Handling deep links into Compose destinations

## Key concepts

- @Serializable destination objects and data classes
- NavHost with composable<T> and toRoute<T>()
- Type-safe navigate calls with destination instances
- Deep link patterns attached to typed destinations

## Workflow

1. Model each destination as a serializable object or data class with typed fields
2. Register destinations with composable<T> and read arguments via toRoute
3. Navigate by constructing the destination, letting the compiler check arguments
4. Pass IDs, not whole objects, and load data in the destination ViewModel
5. Attach deep link URI patterns to the typed destination definition
6. Keep a single source of truth for the graph, grouped by feature
7. Test navigation with a TestNavHostController for key flows

## Quality checks

- Renaming a route argument breaks compilation at call sites, not users
- Deep links land on typed destinations with parsed arguments
- Back stack behaviour matches the previous string-route version
- No manual bundle keys remain in navigation code

## Pitfalls

- Serializing large objects into routes instead of passing IDs
- Mixing string and typed routes until the graph is inconsistent
- Forgetting default values for optional arguments
- Trusting deep-link arguments without validating the referenced data
