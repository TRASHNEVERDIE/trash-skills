---
name: jetpack-compose-android-ui
description: Build Android UIs with Jetpack Compose state hoisting, navigation, and recomposition discipline.
---

# Jetpack Compose Android UI

Build Android UIs with Jetpack Compose state hoisting, navigation, and recomposition discipline.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- XML layouts slow iteration.
- State lives in the wrong composables.
- Recomposition jank appears in lists.
- Previews should cover every state.

## Workflow

1. **Hoist state up.** Stateless composables receive values and event lambdas.
2. **Model screen state as one object.** Loading, content, and error in a sealed type.
3. **Use remember and derivedStateOf.** Expensive calculations cached across recompositions.
4. **Key lazy lists.** Stable keys so item state survives reordering.
5. **Preview every state.** Light, dark, large font, and empty content.
6. **Navigate with typed routes.** Arguments validated, deep links tested.
7. **Test semantics.** Compose test rules query by content description and text.

## Example

```kotlin
@Composable
fun ItemRow(item: Item, onClick: () -> Unit) {
    Row(Modifier.clickable { onClick() }) { Text(item.title) }
}
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- State created inside leaf composables.
- Unstable parameters causing recomposition storms.
- Side effects directly in composition.
- Lazy lists without keys.
- Previews only for the happy state.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
