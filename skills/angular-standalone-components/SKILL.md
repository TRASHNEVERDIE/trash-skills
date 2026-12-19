---
name: angular-standalone-components
description: Structure Angular apps with standalone components, lazy routes, and functional providers instead of NgModules.
---

# Angular Standalone Components

Structure Angular apps with standalone components, lazy routes, and functional providers instead of NgModules.

## When to use

- New Angular app or migrating from NgModule architecture
- Lazy loading boundaries are unclear
- Shared component library needs tree-shakable imports

## Workflow

1. Bootstrap with bootstrapApplication and provideRouter/provideHttpClient functional providers
2. Mark components standalone:true and import only directives/pipes/components actually used in template
3. Lazy load routes with loadComponent/loadChildren returning standalone routes; preload strategy for likely-next routes
4. Provide route-scoped services via route providers array instead of root singletons when state must reset
5. Use shared UI library as standalone components imported per-feature; avoid SharedModule re-exporting everything
6. Verify bundle: lazy chunks split per route, no component pulled into main via accidental import

### Example: Standalone route

```
export const routes:Routes=[{path:'settings',loadComponent:()=>import('./settings').then(m=>m.Settings)}];
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Routes lazy-load as separate chunks
- [ ] No NgModules in new code
- [ ] Tree-shaking removes unused shared components

## Pitfalls

- Importing whole library barrel causing bundle bloat
- Providing stateful service in root when it should be route-scoped
- Circular imports between standalone components

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
