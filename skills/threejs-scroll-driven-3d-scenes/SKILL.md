---
name: threejs-scroll-driven-3d-scenes
description: Drive Three.js camera and object animation from page scroll with easing, pinning, and performance safeguards.
---

# Threejs Scroll Driven 3D Scenes

Scroll-driven 3D turns a landing page into a product tour. Map scroll progress to keyframed states,
lerp for smoothness, and never hijack native scrolling.

## When to use

- Product storytelling landing pages
- Portfolio case-study tours
- Exploded-view feature walkthroughs
- Brand hero sections

## Workflow

1. Define keyframe states (camera pos/target, object rotation, annotations) per section.
2. Compute progress from section positions; normalize 0-1 per segment.
3. Lerp current values toward scroll targets each frame for buttery smoothing.
4. Pin canvas with position sticky; content scrolls over/around it.
5. Fade HTML annotations in sync with 3D states; keep text readable over canvas.
6. Pause rendering when canvas off-screen via IntersectionObserver.
7. Respect prefers-reduced-motion: static states with instant transitions.
8. Preload model before enabling scroll choreography; show poster meanwhile.
9. Test fast flick scrolling: states must not break or lag behind badly.
10. Keep total scroll length proportional to content, not artificial padding.

## Quality checks

- Motion smooth at slow and fast scroll
- Annotations sync with 3D state
- No scroll hijacking or jank
- Rendering pauses off-screen
- Reduced-motion users get static version
- Mobile layout keeps text legible

## Pitfalls

- Directly setting camera from scrollTop: jitter
- Rendering full 3D while section off-screen
- Scroll length so long users abandon
- Text over busy 3D unreadable
- Model loading after choreography starts
- Ignoring reduced-motion preferences
