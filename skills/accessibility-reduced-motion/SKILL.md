---
name: accessibility-reduced-motion
description: Honor prefers-reduced-motion by disabling parallax, autoplay animation, and large transitions while keeping meaning.
---

# Accessibility Reduced Motion

Honor prefers-reduced-motion by disabling parallax, autoplay animation, and large transitions while keeping meaning.

## When to use

- Motion causes discomfort/vestibular issues for users
- Parallax/autoplay carousel cannot be stopped
- Animations convey state change that must remain understandable

## Workflow

1. Wrap non-essential animation in @media (prefers-reduced-motion: no-preference) so reduced is default-safe
2. In reduce mode: disable parallax, scroll-jacking, autoplay video/carousel; replace slide/zoom with instant or gentle fade
3. Keep essential feedback (loading spinner slowed, progress) but reduce large movement/scaling
4. Provide pause/stop controls for auto-moving content lasting >5s regardless of preference
5. Check JS animations (GSAP, canvas) via matchMedia listener and react to preference changes live
6. Test with OS reduce-motion on: no large motion, all content reachable, state changes still clear

### Example: Reduced motion

```
@media (prefers-reduced-motion: reduce){*,*::before,*::after{animation-duration:.01ms!important;transition-duration:.01ms!important;scroll-behavior:auto!important;}}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Reduced-motion users get static/fade alternative
- [ ] Autoplay content pausable
- [ ] State changes understandable without motion

## Pitfalls

- Only slowing animation instead of removing large movement
- CSS media query handled but JS parallax still running
- Hiding content that was revealed by animation

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
