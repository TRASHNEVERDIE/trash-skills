---
name: skeleton-screen-loading-design
description: Design skeleton screens and loading states that reduce perceived wait and prevent layout shift.
---

# Skeleton Screen Loading Design

Design skeleton screens and loading states that reduce perceived wait and prevent layout shift.

## When to use

- Spinners make waits feel long and content jumps on load
- Perceived performance complaints despite fast backends
- Loading states differ per screen

## Workflow

1. **Match skeleton to layout** — grey blocks mirroring final structure, sizes, and text lines so content lands without shifting.
2. **Decide when skeletons help** — waits over ~300ms with predictable layout; instant loads and unknown layouts use other patterns.
3. **Sequence the reveal** — above-the-fold first, progressive rendering over all-or-nothing; avoid skeleton flash for fast loads (delay ~200ms).
4. **Animate subtly** — gentle shimmer or pulse, disabled under reduced-motion; never distracting waves.
5. **Plan timeout and error** — skeleton gives way to error state with retry after a defined threshold, not infinite shimmer.
6. **Keep interactivity honest** — skeleton elements are not focusable or announced as content to assistive tech (aria-busy).
7. **Measure perceived performance** — compare task completion and satisfaction, not just load milliseconds.

## Quality checks

- [ ] Skeleton geometry matches final layout (no CLS)
- [ ] Short loads do not flash skeletons
- [ ] Timeout leads to error + retry, not infinite loading
- [ ] Assistive tech gets busy status, not fake content
- [ ] Reduced-motion respected

## Pitfalls

- **Skeleton of a layout that never arrives:**
- **Shimmer so strong it becomes the interface:**
- **Blocking the whole page for one slow widget:**
- **Skeleton buttons users try to tap:**

## Deliverable

Skeleton patterns per layout type with timing, timeout, and accessibility rules.


## Notes

- Prefer the smallest test that could change your mind over a comprehensive study.
- Pilot on a small scale before rolling the method out to the whole team.
- Record assumptions explicitly and revisit them when new data arrives.
