---
name: svelte-runes-state
description: Model reactive state in Svelte 5 with $state, $derived, and $effect, including shared state in .svelte.ts modules.
---

# Svelte Runes State

Model reactive state in Svelte 5 with $state, $derived, and $effect, including shared state in .svelte.ts modules.

## When to use

- Migrating Svelte 4 stores/reactive declarations to runes
- Shared state across components without boilerplate
- Fine-grained updates needed for performance

## Workflow

1. Declare local state with let count=$state(0); objects/arrays become deeply reactive proxies
2. Derive with let doubled=$derived(count*2) or $derived.by for complex logic — keep derivations pure
3. Use $effect only for external side effects (fetch on param change, DOM, subscriptions) with cleanup return
4. Share state via .svelte.ts module exporting object with $state fields and functions mutating it; import singleton
5. Receive props with let {title, onClose}=$props(); mark bindable props explicitly with $bindable()
6. Avoid destructuring $state objects losing reactivity; access properties directly

### Example: Runes counter

```
let count=$state(0); let doubled=$derived(count*2);
<button onclick={()=>count++}>{count} / {doubled}</button>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Derived values update automatically, no manual sync
- [ ] Effects clean up subscriptions/listeners
- [ ] Shared state updates all consuming components

## Pitfalls

- Using $effect to sync derived state
- Destructuring reactive object into plain variables
- Mutating props that are not $bindable

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
