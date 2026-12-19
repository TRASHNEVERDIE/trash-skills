---
name: vue-basics
description: Build Vue 3 applications with the Composition API, reactivity, components, and routing.
---

# Vue Basics

## When to use

- Starting a Vue 3 project or adding features to an existing one.
- Choosing between `ref`, `reactive`, `computed`, and `watch`.
- Passing props, emitting events, and using slots between components.
- Adding Vue Router pages or Pinia stores for shared state.
- Debugging reactivity that does not update the template.

## Workflow

1. Scaffold with `npm create vue@latest`; select Router or Pinia only if the app actually needs them.
2. Use `<script setup>` single-file components: template, script, and scoped style together, one component per file.
3. Use `ref` for primitives and replaceable values, `reactive` for objects mutated in place, and `computed` for anything derived.
4. Declare props with `defineProps` (types and defaults) and events with `defineEmits`; never mutate a prop directly.
5. Use `v-model` for two-way form binding and named models (`v-model:title`) when a component has several editable fields.
6. Render lists with `v-for` plus a stable `:key`; keep `v-if` and `v-for` off the same element — use a computed filter instead.
7. Fetch in `onMounted` or a composable, track loading/error refs, and ignore stale responses when inputs change fast.
8. Extract reusable logic into composables (`useFetch`, `useLocalStorage`) returning refs, following the `useX` naming convention.
9. Move state to Pinia only when multiple unrelated components share it; keep local state local otherwise.
10. Test with Vitest and Vue Test Utils: mount with props, assert rendered text and emitted events.

```vue
<script setup>
import { computed, ref } from "vue";

const props = defineProps({ items: { type: Array, default: () => [] } });
const emit = defineEmits(["select"]);
const query = ref("");
const filtered = computed(() =>
  props.items.filter((i) =>
    i.name.toLowerCase().includes(query.value.toLowerCase()),
  ),
);
</script>

<template>
  <input v-model="query" placeholder="Search" />
  <ul>
    <li v-for="item in filtered" :key="item.id">
      <button @click="emit('select', item)">{{ item.name }}</button>
    </li>
  </ul>
</template>
```

## Quality checks

- [ ] No Vue console warnings about props, keys, or undefined properties.
- [ ] Derived values are `computed`, not manually synced copies in refs.
- [ ] Forms show validation errors and cannot double-submit.
- [ ] Routes lazy-load heavy pages and handle unknown paths with a catch-all.
- [ ] Scoped styles do not leak; global CSS is intentional and minimal.
- [ ] Production build passes and errors surface instead of failing silently.

## Pitfalls

- Destructuring a `reactive` object and losing reactivity — use `toRefs` or keep the object.
- Forgetting `.value` on refs in script, while templates unwrap them automatically.
- Mutating props instead of emitting an event to the parent.
- Using `watch` to copy one ref into another when `computed` would do.
- Index keys in `v-for` causing stale input values after list changes.
- Putting every piece of state in Pinia, making simple flows hard to trace.
