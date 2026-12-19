---
name: astro-islands-architecture
description: Build content sites with Astro islands: zero JS by default, hydrate only interactive components with the right directive.
---

# Astro Islands Architecture

Build content sites with Astro islands: zero JS by default, hydrate only interactive components with the right directive.

## When to use

- Marketing/docs/blog site ships framework JS for static content
- One interactive widget forces whole page hydration
- Core Web Vitals suffer from JS bundle

## Workflow

1. Build pages as .astro components rendering static HTML; extract only interactive parts (search, carousel, form) as framework islands
2. Choose hydration directive per island: client:load for above-fold critical, client:idle for low priority, client:visible for below-fold, client:media for breakpoint-only
3. Pass serializable props only; fetch data at build/server in Astro frontmatter, not in island on mount
4. Use content collections with schema validation for markdown/MDX content
5. Measure shipped JS per page; aim near-zero on content pages
6. Add view transitions selectively and test form/island state across navigation

### Example: Island usage

```
<Search client:idle /> <Gallery client:visible />
<!-- static .astro content ships no JS -->
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Content pages ship minimal/no JS
- [ ] Below-fold islands hydrate only when visible
- [ ] Props crossing island boundary are serializable

## Pitfalls

- client:load on every island negating architecture
- Fetching same data in island that Astro already had at build
- Non-serializable props (functions/classes) passed to islands

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
