---
name: bundle-splitting-code-splitting
description: Reduce initial JavaScript with route/component code splitting, dynamic imports, and bundle analysis.
---

# Bundle Splitting Code Splitting

Reduce initial JavaScript with route/component code splitting, dynamic imports, and bundle analysis.

## When to use

- Initial bundle >200KB gzip hurting mobile load
- Heavy editor/chart/map library loads on every page
- Unused dependencies shipped to all users

## Workflow

1. Analyze bundle (source-map-explorer / bundler analyzer) and rank modules by size × usage
2. Split by route first (lazy routes), then heavy components via dynamic import() with loading fallback
3. Lazy-load on interaction/visibility for below-fold or modal-only code (editor, charts)
4. Check tree-shaking: import named ESM, avoid barrel files pulling whole library, mark sideEffects false where safe
5. Set bundle budget in CI failing PRs that grow initial JS beyond threshold
6. Verify split chunks are cached with hashed filenames and prefetched for likely navigation

### Example: Lazy component

```
const Editor=lazy(()=>import('./Editor'));
<Suspense fallback={<Skeleton/>}><Editor/></Suspense>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Initial JS within budget on entry routes
- [ ] Heavy libs load only where used
- [ ] CI catches bundle regressions

## Pitfalls

- Splitting tiny modules creating request waterfall
- Dynamic import without loading/error UI
- Prefetching every chunk negating split benefit

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
