---
name: kotlin-multiplatform-shared-code
description: Share business logic across Android and iOS with Kotlin Multiplatform expect/actual and clean module boundaries.
---

# Kotlin Multiplatform Shared Code

Share business logic across Android and iOS with Kotlin Multiplatform expect/actual and clean module boundaries.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Android and iOS duplicate domain logic.
- Networking and storage should be written once.
- Platform APIs differ behind one interface.
- Teams fear a lowest-common-denominator UI.

## Workflow

1. **Share logic, not UI.** Domain, data, and state in common code, screens native.
2. **Define expect/actual seams.** Clock, storage, and platform info behind interfaces.
3. **Pick multiplatform libraries.** Ktor, SQLDelight, kotlinx.serialization, coroutines.
4. **Model state as flows.** One StateFlow per screen consumed by both platforms.
5. **Test common code once.** CommonTest runs everywhere, platform tests stay thin.
6. **Version the shared module.** Apps pin versions so releases decouple.
7. **Watch binary size.** Strip unused code and measure the iOS framework.

## Example

```kotlin
expect class PlatformInfo() { val name: String }

class ItemRepository(private val api: ItemApi) {
  suspend fun items(): List<Item> = api.fetchItems()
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

- Sharing UI before logic proves value.
- Platform types leaking into common signatures.
- Blocking the main thread from shared code.
- One giant module every feature depends on.
- Ignoring iOS memory model and threading rules.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
