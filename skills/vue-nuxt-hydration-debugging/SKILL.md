---
name: vue-nuxt-hydration-debugging
description: Diagnose and fix Nuxt/Vue hydration mismatches from dates, random values, browser APIs, and invalid HTML.
---

# Vue Nuxt Hydration Debugging

Diagnose and fix Nuxt/Vue hydration mismatches from dates, random values, browser APIs, and invalid HTML.

## When to use

- Console shows hydration mismatch warnings in production
- Content flickers or shifts after page load
- SSR markup differs from client render

## Workflow

1. Reproduce with production build; read mismatch diff to find first differing node — fix root cause, not suppress warning
2. Move browser-only values (Date.now, Math.random, window, localStorage) to onMounted or useState with server-consistent initial value
3. Wrap truly client-only widgets in <ClientOnly> with fallback matching layout size
4. Fix invalid HTML nesting (div inside p, nested buttons/links) that browsers reparent before hydration
5. Ensure ids from useId are stable; avoid generating ids with counters differing server/client
6. Check plugins/middleware that mutate state differently on server vs client

### Example: Client-only date

```
const now=ref(''); onMounted(()=>{now.value=new Date().toLocaleString();});
// or <ClientOnly><LocalClock/><template #fallback>—</template></ClientOnly>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Zero hydration warnings in production console
- [ ] No content flicker/shift on load
- [ ] ClientOnly fallbacks reserve correct space

## Pitfalls

- Suppressing warnings while DOM still patches incorrectly
- Using v-if with window check during setup
- Date formatting differing by server timezone vs user timezone

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
