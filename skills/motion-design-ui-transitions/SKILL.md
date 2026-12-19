---
name: motion-design-ui-transitions
description: Design UI motion and transitions that communicate spatial relationships, state change, and feedback without slowing users down.
---

# Motion Design Ui Transitions

Design UI motion and transitions that communicate spatial relationships, state change, and feedback without slowing users down.

## When to use

- Transitions feel random, sluggish, or nauseating
- Users lose context when screens change
- Motion specs are missing in handoff

## Workflow

1. **Give motion a job** — orientation (where did it go), feedback (it registered), or continuity (same object) — decorative motion is cut.
2. **Define duration scale** — 100-150ms micro-feedback, 200-300ms transitions, longer only for large spatial moves; ease-out for entrances.
3. **Choose easing tokens** — standard, decelerate, accelerate curves as named tokens shared by design and code.
4. **Maintain spatial continuity** — shared-element or directional transitions that match the navigation model (forward/back).
5. **Choreograph groups** — stagger lists subtly, avoid everything moving at once; hierarchy of motion matches visual hierarchy.
6. **Specify interruption** — animations cancel or reverse cleanly when users act mid-transition; never block input.
7. **Honor reduced motion** — prefers-reduced-motion alternatives: fades or instant changes replacing movement and parallax.

## Quality checks

- [ ] Every animation has a stated communicative job
- [ ] Durations and easings come from named tokens
- [ ] Transitions match navigation direction and hierarchy
- [ ] Input is never blocked by animation
- [ ] Reduced-motion alternative specified

## Pitfalls

- **Bouncy easing on serious or frequent actions:**
- **300ms+ delays on every tap:**
- **Motion that moves layout and causes mis-taps:**
- **Ignoring vestibular sensitivity:**

## Deliverable

A motion spec with duration/easing tokens, transition patterns, and reduced-motion rules.


## Notes

- Version artifacts with dates so teams know which guidance is current.
- Keep raw evidence linked from every claim so a skeptic can audit the reasoning.
- Prefer the smallest test that could change your mind over a comprehensive study.
