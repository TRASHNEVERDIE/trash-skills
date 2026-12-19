---
name: image-responsive-srcset-pipeline
description: Generate and serve responsive images with srcset/sizes, modern formats, and CDN resizing pipeline.
---

# Image Responsive Srcset Pipeline

Generate and serve responsive images with srcset/sizes, modern formats, and CDN resizing pipeline.

## When to use

- Mobile downloads desktop-sized images
- Retina displays show blurry images
- Image weight dominates page size

## Workflow

1. Generate width variants (320/640/960/1280/1920) in AVIF/WebP with JPEG fallback via build tool or image CDN URL params
2. Write sizes attribute reflecting actual layout slot at each breakpoint — srcset without sizes defaults to 100vw
3. Use <picture> for art direction (different crop mobile vs desktop) vs resolution switching (img srcset)
4. Set width/height or aspect-ratio to prevent CLS; lazy-load below fold, fetchpriority high for hero
5. Automate: upload original once, pipeline/CDN derives variants; strip EXIF, set long cache headers with hashed URLs
6. Audit with Lighthouse/network: each viewport downloads near-display-size variant

### Example: Srcset

```
<img src='/img-960.webp' srcset='/img-320.webp 320w,/img-640.webp 640w,/img-1280.webp 1280w'
 sizes='(max-width:640px) 100vw, 640px' width='640' height='480' alt='...' loading='lazy'>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Mobile variant roughly matches display width × DPR
- [ ] Modern formats served with fallback
- [ ] No CLS from images

## Pitfalls

- sizes missing/wrong causing oversized downloads
- Generating variants but HTML referencing original
- Over-compressing product images hurting quality

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
