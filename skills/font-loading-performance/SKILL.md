---
name: font-loading-performance
description: Load web fonts fast without FOIT/FOUT layout shift using subsetting, preload, and metric-matched fallbacks.
---

# Font Loading Performance

Load web fonts fast without FOIT/FOUT layout shift using subsetting, preload, and metric-matched fallbacks.

## When to use

- Text invisible or shifts when webfont loads
- Multiple font weights/files bloat page
- Font files block LCP text

## Workflow

1. Subset fonts to needed scripts/characters; use variable font instead of many static weights where supported
2. Self-host woff2 with long cache; preload only critical above-fold font file
3. font-display:swap for body text; optional for non-critical where shift unacceptable
4. Define fallback @font-face with size-adjust, ascent/descent-override matching webfont metrics to minimize CLS
5. Limit weights/styles actually used; audit font usage in DevTools Coverage
6. Test slow 3G: text readable immediately in fallback, swaps with minimal shift

### Example: Metric fallback

```
@font-face{font-family:'Brand';src:url('/fonts/brand.woff2') format('woff2');font-display:swap;}
@font-face{font-family:'Brand-fallback';src:local('Arial');size-adjust:102%;ascent-override:90%;}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Text visible immediately, minimal shift on swap
- [ ] Only used weights/subsets downloaded
- [ ] Critical font preloaded, others not

## Pitfalls

- Preloading every weight competing with hero image
- Google Fonts CSS chain without preconnect/self-host consideration
- font-display:block causing invisible text

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
