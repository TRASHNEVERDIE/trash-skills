---
name: vue-pinia-store-design
description: Design Pinia stores with clear state/getters/actions boundaries, persistence, and testing strategy.
---

# Vue Pinia Store Design

Design Pinia stores with clear state/getters/actions boundaries, persistence, and testing strategy.

## When to use

- Vuex-style boilerplate or prop drilling across views
- Multiple components share cart/session/filter state
- Store logic needs unit tests without mounting app

## Workflow

1. Create one store per domain (auth, cart, ui) with setup-store syntax: ref state, computed getters, plain functions as actions
2. Keep server data in query cache where possible; Pinia holds client/session state, not every API response
3. Use storeToRefs when destructuring to preserve reactivity
4. Persist only needed slices (token prefs, cart) with plugin; version persisted shape and migrate on change
5. Reset stores on logout via $reset or explicit clear actions to avoid leaking previous user data
6. Test actions by creating fresh Pinia per test (createPinia/setActivePinia) and mocking API layer

### Example: Setup store

```
export const useCart=defineStore('cart',()=>{const items=ref([]);
 const total=computed(()=>items.value.reduce((s,i)=>s+i.price*i.qty,0));
 function add(i){items.value.push(i);} return{items,total,add};});
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Destructured state stays reactive
- [ ] Logout clears user-scoped stores
- [ ] Persisted state survives reload and migrates safely

## Pitfalls

- One giant store for whole app
- Mutating state directly from components bypassing actions/logic
- Persisting sensitive tokens in localStorage without considering XSS risk

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
