---
name: astro-content-sites
description: Build fast Astro content sites with islands, content collections, and zero-JS by default.
---

# Astro Content Sites

Build fast Astro content sites with islands, content collections, and zero-JS by default.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A blog or docs site must load instantly.
- Interactive widgets are few and isolated.
- Markdown content needs type safety.
- SEO and feeds matter.

## Workflow

1. **Define content collections.** Schema-validated frontmatter catches typos at build.
2. **Ship zero JS by default.** Hydrate islands only where interaction exists.
3. **Choose client directives deliberately.** Load, idle, visible, or media per island.
4. **Generate feeds and sitemap.** RSS and canonical URLs from one site config.
5. **Optimize images at build.** Responsive sizes and modern formats automatically.
6. **Keep layouts semantic.** Headings, landmarks, and skip links in the base layout.
7. **Check build output size.** Page weight budget enforced in CI.

## Example

```astro
---
import { getCollection } from "astro:content";
const posts = await getCollection("blog");
---
{posts.map((p) => <a href={`/blog/${p.slug}`}>{p.data.title}</a>)}
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Hydrating whole pages for one widget.
- Unvalidated frontmatter breaking builds late.
- Client-side routing added without need.
- Images shipped at camera resolution.
- Forgetting canonical URLs and RSS.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
