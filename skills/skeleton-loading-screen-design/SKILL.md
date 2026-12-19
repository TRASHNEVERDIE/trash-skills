---
name: skeleton-loading-screen-design
description: Design skeleton loading screens and progress feedback that reduce perceived waiting.
---

# Skeleton Loading Screen Design

Design skeleton loading screens and progress feedback that reduce perceived waiting.

## When to use
- Content loads slowly and layout jumps when it arrives.
- Spinners give no sense of progress or structure.
- Loading states differ across screens.

## Inputs to gather first
- Real layout dimensions for cards, lists, and media.
- Typical load times and data dependencies.
- Motion and reduced-motion preferences.

## Workflow
1. Mirror the real layout so content lands without jumping.
2. Show skeletons only after a short delay to avoid flicker.
3. Prioritize above-the-fold content loading first.
4. Add progress text for long or multi-step loads.
5. Respect reduced-motion settings for shimmer effects.
6. Handle load failure by swapping skeleton for error state.

## Quality checks
- [ ] Layout shift is minimal when content arrives.
- [ ] Skeleton shapes match real content proportions.
- [ ] Fast loads do not flash skeletons.
- [ ] Failure replaces skeleton with a recoverable error.

## Pitfalls
- Skeletons that look nothing like the final page.
- Endless shimmer with no timeout or error.
- Blocking the whole screen for minor data.

## Deliverable
Skeleton components, timing rules, and failure handoff spec.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.
