---
name: after-effects-expressions-automation
description: Automate After Effects animation with expressions for wiggle, loops, linking, and data-driven motion.
---

# After Effects Expressions Automation

Expressions replace hundreds of keyframes with rules: wiggle for organic jitter, loopOut for cycles,
pick-whip links for rigs. Write them defensively so comps never break.

## When to use

- Social templates with repeated elements
- Character rigs and UI motion systems
- Data-driven charts and counters
- Ambient motion: floating, pulsing, drifting

## Workflow

1. Alt-click the stopwatch to add expressions; start with wiggle(freq, amp) tuned per property.
2. loopOut('cycle') for seamless loops; loopOut('pingpong') for back-and-forth motion.
3. Link properties with pick whip; add multipliers/offsets instead of raw equality when needed.
4. Use valueAtTime with delay for follow-through chains (tails, staggered letters).
5. Drive many layers from one null/controller with index-based offsets: delay = index*0.1.
6. Seed random properly: seedRandom(index, true) so each layer differs but stays stable.
7. Guard divisions and missing layers so expressions fail soft, not red-error.
8. Convert expressions to keyframes before handing off or rendering on farm if required.
9. Comment expressions and name controllers clearly for the next editor.
10. Test at comp start/end frames; expressions often break at boundaries.

## Quality checks

- Motion organic, not identical across layers
- Loops seamless at wrap point
- Controller changes propagate everywhere
- No expression errors in render
- Handoff version works without plugins
- Performance acceptable in preview

## Pitfalls

- wiggle on position and rotation at same settings: chaos
- loopOut on non-looping keyframes: visible jump
- Unseeded random changing every render
- Expressions referencing renamed layers
- Converting to keyframes too early, losing editability
- Every layer wiggling: no focal stillness
