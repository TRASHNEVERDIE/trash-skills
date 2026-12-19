---
name: vue-composition-api-patterns
description: Structure Vue 3 apps with the Composition API, composables, and typed props and emits.
---

# Vue Composition API Patterns

Structure Vue 3 apps with the Composition API, composables, and typed props and emits.

## When to use

- The task involves vue composition api patterns and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Group logic by feature inside setup instead of scattering it across options like data, methods, and watch.
2. Extract reusable stateful logic into composables named useX that return refs and actions with clear contracts.
3. Type props and emits with defineProps and defineEmits generics so templates get compile-time checking.
4. Use ref for primitives and reactive for objects, and avoid destructuring reactive state without toRefs.
5. Prefer computed for derived values and watch only for side effects such as fetching or syncing storage.
6. Provide and inject typed keys for deep dependencies instead of long prop chains.
7. Keep components presentational where possible and let composables own fetching and mutation logic.
8. Test composables in isolation with a small harness rather than mounting full component trees.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Destructuring props and losing reactivity without realizing it.
- Watchers that mirror computed values and create update loops.
- Composables that secretly depend on component lifecycle without documenting it.
- Mutating props directly instead of emitting events to the parent.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
