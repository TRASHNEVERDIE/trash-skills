---
name: flutter-animations-implicit-explicit
description: Choose between Flutter implicit and explicit animations, with controllers, curves, and reduced-motion support.
---

# Flutter Animations Implicit Explicit

Implicit animations cover most UI polish with little code. Explicit controllers earn their complexity when you need sequencing, reversal, or gesture-driven motion.

## When to use

- Animating size, colour, opacity, or position on state change
- Hero transitions between list and detail screens
- Staggered list entrances or looping attention cues

## Key concepts

- AnimatedContainer, AnimatedOpacity, TweenAnimationBuilder
- AnimationController with Tween, CurvedAnimation, and Interval
- Hero widgets with matching tags
- MediaQuery.disableAnimations for reduced motion

## Workflow

1. Decide implicit versus explicit by whether the animation must be controlled mid-flight
2. Set durations between 150 and 400 milliseconds for UI feedback; longer feels sluggish
3. Pick curves that ease out for entrances and ease in for exits
4. Dispose every AnimationController in State.dispose
5. Use Interval curves for staggered sequences instead of chained delays
6. Respect disableAnimations by jumping to the end state
7. Test on a low-end device or with the performance overlay for jank

## Quality checks

- Animations run at a steady frame rate without rebuilding the whole tree
- Interrupting or reversing an animation does not jump or freeze
- Reduced-motion settings are honoured
- No controller leaks reported after navigating away and back

## Pitfalls

- Animating layout properties that force expensive relayout every frame
- Creating controllers in build instead of initState
- Overusing elastic or bounce curves in professional interfaces
- Forgetting Hero tag collisions when lists contain duplicate items
