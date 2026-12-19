---
name: nuxt-vue-fullstack
description: Build Nuxt apps with file routing, server routes, SSR data fetching, and modules.
---

# Nuxt Vue Full-Stack Apps

Build Nuxt apps with file routing, server routes, SSR data fetching, and modules.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A Vue app needs SSR and an API layer.
- SEO pages and app pages coexist.
- Server secrets must stay server-side.
- Data fetching duplicates across pages.

## Workflow

1. **Fetch with useFetch or useAsyncData.** Keys stable so SSR payload is reused.
2. **Keep server routes thin.** Validate, call domain code, return typed responses.
3. **Split runtime config.** Public keys versus server-only secrets, never mixed.
4. **Use modules consciously.** Each module audited for bundle and maintenance cost.
5. **Handle SSR errors.** Error.vue plus per-page boundaries for recoverable failures.
6. **Prerender what is static.** Route rules per path, dynamic only where needed.
7. **Test server routes directly.** They are handlers with testable inputs.

## Example

```vue
<script setup lang="ts">
const { data: items } = await useFetch("/api/items");
</script>
<template><ul><li v-for="i in items" :key="i.id">{{ i.title }}</li></ul></template>
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Secrets placed in public runtime config.
- Double-fetching on server and client.
- Every page SSR when static would do.
- Modules added without checking updates.
- No loading or error states for fetches.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
