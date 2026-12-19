---
name: web-vitals-cls-prevention
description: Eliminate Cumulative Layout Shift from images, fonts, ads, embeds, and injected content.
---

# Web Vitals Cls Prevention

Eliminate Cumulative Layout Shift from images, fonts, ads, embeds, and injected content.

## When to use

- CLS above 0.1; content jumps while reading
- Banners/ads/embeds push content down
- Font swap shifts text

## Workflow

1. Reserve space: width/height or aspect-ratio on images/video/iframes; min-height containers for ads/embeds
2. Load fonts with font-display:swap plus size-adjust/ascent-override fallback metrics to match webfont
3. Insert dynamic content below fold or in reserved slots; never inject banner above existing content without reserved height
4. Use transform animations instead of top/left/width that trigger layout shift
5. Measure with Layout Instability API / web-vitals attribution to find shifting elements and sources
6. Test slow network: placeholders hold layout until content arrives

### Example: Reserve space

```
img,video{aspect-ratio:16/9;width:100%;height:auto;}
.ad-slot{min-height:250px;} html{scrollbar-gutter:stable;}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] CLS p75 under 0.1 field data
- [ ] No shifts from images/fonts/ads on slow network
- [ ] Animations use transform/opacity only

## Pitfalls

- aspect-ratio missing on responsive images
- Cookie banner injected at top pushing page down
- Scrollbar appearance shifting centered layout (use scrollbar-gutter:stable)

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
