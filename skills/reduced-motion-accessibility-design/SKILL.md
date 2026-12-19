---
name: reduced-motion-accessibility-design
description: Design reduced-motion alternatives that remove vestibular triggers while preserving comprehension and feedback.
---

# Reduced Motion Accessibility Design

Design reduced-motion alternatives that remove vestibular triggers while preserving comprehension and feedback.

## When to use

- Animations cause discomfort or complaints
- Implementing prefers-reduced-motion support
- Parallax, zoom, or auto-playing motion in the product

## Workflow

1. **Inventory motion** — every animation, transition, parallax, auto-play, and scroll-jacking effect catalogued.
2. **Classify by risk** — large movement, scaling, rotation, and parallax are high-risk; opacity fades are safer substitutes.
3. **Design the alternative** — replace movement with fades/instant changes; keep state feedback, remove travel.
4. **Respect the OS setting** — prefers-reduced-motion media query honored by default, plus in-app toggle where feasible.
5. **Stop auto-motion** — carousels and videos pause or require play; moving content has pause/stop/hide controls.
6. **Preserve meaning** — ensure information conveyed by motion (direction, progress) has a static equivalent.
7. **Test both modes** — full flows in reduced mode; nothing essential may disappear with animation.

## Quality checks

- [ ] All motion inventoried and risk-classified
- [ ] Reduced alternatives preserve feedback and meaning
- [ ] OS preference honored automatically
- [ ] Auto-playing motion is pausable
- [ ] Flows fully usable with motion off

## Pitfalls

- **Reduced motion meaning no feedback at all:**
- **Parallax exempted because marketing loves it:**
- **Toggle buried where affected users cannot reach it:**
- **Scroll-jacking with no escape:**

## Deliverable

A motion inventory with reduced-motion alternatives per pattern.


## Notes

- Adapt depth to risk: high-stakes, irreversible decisions deserve the full method.
- Version artifacts with dates so teams know which guidance is current.
- Keep raw evidence linked from every claim so a skeptic can audit the reasoning.
