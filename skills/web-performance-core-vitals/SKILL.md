---
name: web-performance-core-vitals
description: Improve Core Web Vitals: LCP, CLS, and INP through asset, rendering, and interaction work.
---

# Web Performance Core Vitals

Improve Core Web Vitals: LCP, CLS, and INP through asset, rendering, and interaction work.

## When to use

- The task involves web performance core vitals and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Measure field data first and identify which vital fails, on which pages and devices.
2. For LCP, preload the hero image, compress it, and remove render-blocking resources above it.
3. For CLS, reserve space for images, ads, and embeds with aspect ratios and min-heights.
4. For INP, break long tasks, defer non-critical scripts, and keep event handlers lean.
5. Ship less JavaScript: code-split routes and audit third-party tags ruthlessly.
6. Use a CDN and cache headers so repeat views avoid the network entirely.
7. Set performance budgets in CI for bundle size and lab vitals per template.
8. Re-measure field data after release; lab gains do not always survive real devices.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Optimizing lab scores while field data stays red.
- Lazy-loading the hero image and delaying LCP.
- Fonts swapping late and shifting text everywhere.
- Third-party scripts added without measuring their cost.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
