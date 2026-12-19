---
name: semantic-html-landmark-structure
description: Structure pages with semantic landmarks and heading hierarchy for accessibility, SEO, and maintainability.
---

# Semantic Html Landmark Structure

Structure pages with semantic landmarks and heading hierarchy for accessibility, SEO, and maintainability.

## When to use

- Page is div soup; screen reader navigation impossible
- Multiple h1 / skipped heading levels confuse outline
- Header/nav/footer repeated without labels

## Workflow

1. Use one header, nav(s) with aria-label when multiple, main (one per page), aside, footer landmarks
2. Heading hierarchy reflects document outline: single h1 topic, h2 sections, no skipping for visual size (style with classes)
3. Use article/section with headings, figure/figcaption for media, address/time with datetime where relevant
4. Lists for nav/menus/groups, table with th scope for tabular data, button vs a by action vs navigation
5. Validate with accessibility tree / landmarks extension; navigate by landmarks in screen reader
6. Keep DOM order = reading/visual order; CSS grid/flex reordering must not break sequence

### Example: Landmarks

```
<header>...</header><nav aria-label='Primary'>...</nav>
<main id='main'><h1>Title</h1><section aria-labelledby='s1'><h2 id='s1'>...</h2></section></main><footer>...</footer>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Landmarks present and uniquely labeled
- [ ] Heading outline makes sense standalone
- [ ] Native elements used instead of div+role

## Pitfalls

- role=button on div instead of button
- Headings chosen by font size
- Multiple main landmarks or main nested in article

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
