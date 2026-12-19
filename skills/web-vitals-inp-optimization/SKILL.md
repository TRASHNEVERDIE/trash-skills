---
name: web-vitals-inp-optimization
description: Diagnose and improve Interaction to Next Paint by breaking long tasks and optimizing event handlers.
---

# Web Vitals Inp Optimization

Diagnose and improve Interaction to Next Paint by breaking long tasks and optimizing event handlers.

## When to use

- INP above 200ms in field data (CrUX/RUM)
- Clicks/taps feel delayed despite fast load
- Heavy framework rendering on interaction

## Workflow

1. Measure field INP breakdown: input delay, processing time, presentation delay via web-vitals attribution build
2. Find long tasks >50ms in Performance panel during interaction; identify handler/render culprits
3. Yield to main thread: split work with scheduler.yield()/setTimeout chunks, show immediate visual feedback first (pressed state) before heavy work
4. Reduce DOM size and CSS selector complexity affecting style/layout after interaction
5. Debounce/throttle expensive handlers; move computation to Web Worker where pure
6. Re-measure with real device throttling and field data over 28 days, not just lab

### Example: Yield pattern

```
button.onclick=async()=>{showPressedState();await scheduler.yield();doHeavyWork();};
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] INP p75 under 200ms in field data
- [ ] Immediate visual feedback on tap before heavy work
- [ ] No long tasks >200ms during key interactions

## Pitfalls

- Optimizing lab TBT while field INP driven by specific slow interaction
- Synchronous localStorage/JSON parsing in click handler
- Huge DOM making every style recalc expensive

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
