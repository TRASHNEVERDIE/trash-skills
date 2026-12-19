---
name: nextjs-image-optimization
description: Use next/image correctly with sizes, priority, placeholders, and remote patterns to cut LCP and bandwidth.
---

# Nextjs Image Optimization

Use next/image correctly with sizes, priority, placeholders, and remote patterns to cut LCP and bandwidth.

## When to use

- Hero image is LCP element and loads slowly
- Images shift layout or download oversized files on mobile
- Remote CMS images need optimization

## Workflow

1. Use next/image with width/height or fill+aspect container to reserve space (CLS)
2. Set sizes attribute matching layout breakpoints, e.g. sizes='(max-width:768px) 100vw, 50vw' so browser picks right srcset candidate
3. Mark only above-fold LCP image priority; lazy-load rest (default)
4. Configure images.remotePatterns narrowly for CMS host; use placeholder='blur' with blurDataURL for local/known images
5. Choose quality ~75 default; raise only for hero/product detail where artifacts visible
6. Verify network: mobile viewport downloads small variant, modern format (webp/avif) served

### Example: Responsive image

```
<Image src={hero} alt='...' sizes='(max-width:768px) 100vw, 1200px' priority placeholder='blur'/>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] LCP image preloaded, others lazy
- [ ] Mobile downloads appropriately sized variant
- [ ] Zero image-caused CLS

## Pitfalls

- priority on many images competing for bandwidth
- Missing sizes causing 100vw assumption and oversized downloads
- fill without positioned parent/aspect causing collapse

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
