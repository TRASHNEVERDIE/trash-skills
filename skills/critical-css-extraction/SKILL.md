---
name: critical-css-extraction
description: Extract and inline above-the-fold critical CSS while deferring the rest to speed first paint.
---

# Critical Css Extraction

Extract and inline above-the-fold critical CSS while deferring the rest to speed first paint.

## When to use

- Large CSS file blocks rendering
- First paint delayed on mobile despite small HTML
- Framework CSS includes unused styles

## Workflow

1. Identify above-fold content per template (home, article, product) — critical CSS differs per route
2. Generate critical CSS with tool (Critters/Penthouse) at build; inline in <style> in head, keep under ~14KB compressed ideally
3. Load full stylesheet async via preload+onload or media=print swap with noscript fallback
4. Ensure inlined critical + deferred full CSS duplication does not cause FOUC/flash of unstyled below-fold
5. Automate in build pipeline; regenerate when templates change, do not hand-maintain
6. Measure FCP/LCP before/after on throttled mobile; watch CLS from late CSS

### Example: Async CSS

```
<style>/* critical above-fold */</style>
<link rel='preload' href='/app.css' as='style' onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel='stylesheet' href='/app.css'></noscript>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] FCP improves on throttled mobile
- [ ] No FOUC or layout shift when full CSS loads
- [ ] Critical CSS regenerated automatically in build

## Pitfalls

- Inlining entire stylesheet bloating HTML and blocking cache
- Critical CSS stale after redesign
- Async CSS without noscript fallback breaking no-JS

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
