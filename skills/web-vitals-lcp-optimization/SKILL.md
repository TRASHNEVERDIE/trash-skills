---
name: web-vitals-lcp-optimization
description: Optimize Largest Contentful Paint by prioritizing hero resource, reducing server time, and removing render blocking.
---

# Web Vitals Lcp Optimization

Optimize Largest Contentful Paint by prioritizing hero resource, reducing server time, and removing render blocking.

## When to use

- LCP above 2.5s in field data
- Hero image/text renders late
- TTFB or render-blocking CSS/JS delays paint

## Workflow

1. Identify LCP element via DevTools/web-vitals attribution — optimize that resource specifically
2. Preload hero image with fetchpriority=high and correct imagesrcset; never lazy-load LCP image
3. Reduce TTFB: CDN caching, edge rendering, avoid redirect chains and slow personalization blocking HTML
4. Inline critical CSS, defer non-critical JS, preload key font with font-display swap
5. Compress/resize hero to display size, modern format, avoid carousel hiding LCP slide
6. Verify subpart breakdown: TTFB, resource load delay/duration, render delay each minimized

### Example: Preload hero

```
<link rel='preload' as='image' href='/hero-1200.webp' fetchpriority='high'
 imagesrcset='/hero-600.webp 600w, /hero-1200.webp 1200w' imagesizes='100vw'>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] LCP p75 under 2.5s field data
- [ ] Hero image discovered in initial HTML, high priority
- [ ] No render-blocking resources delaying first paint

## Pitfalls

- Lazy-loading hero image
- Preloading wrong image size wasting bandwidth
- Client-side rendering hero after JS bundle loads

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
