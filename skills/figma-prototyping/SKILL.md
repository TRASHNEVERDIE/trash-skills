---
name: figma-prototyping
description: Build clickable Figma prototypes with clear flows, transitions, overlays, and testable interactions.
---

# Figma Prototyping

## When to use
- Testing whether users can complete a task before development.
- Showing stakeholders how navigation, modals, or onboarding feel.
- Validating micro-interactions such as tabs, drawers, and carousels.
- Handing developers an interactive reference, not just static screens.

## Workflow
1. Write the prototype goal as a task: "Sign up and reach the dashboard"
   or "Find a product and add it to the cart."
2. Map the shortest happy path first, then add branches for errors,
   cancellation, back navigation, and empty states.
3. Duplicate production frames into a prototype page if experiments might
   disturb the source design; keep names aligned with flow steps.
4. Set a clear starting frame and name the flow, for example `01 Onboarding`.
5. Connect hotspots on real controls, not invisible rectangles floating
   over unrelated areas, unless the target must be enlarged for testing.
6. Choose transitions deliberately: instant for tabs, dissolve for fades,
   move-in for drawers, smart animate for shared elements.
7. Keep animation durations short: roughly 200-350 ms for UI movement.
   Longer motion should signal a major context change.
8. Use overlays for modals, menus, toasts, and bottom sheets. Set dimming,
   close-on-outside-click, and return behavior consistently.
9. Add component interactions for toggles, checkboxes, accordions, and
   input focus states so screens do not multiply unnecessarily.
10. Include realistic content lengths: long names, prices, dates, and
    error messages. Placeholder lorem ipsum hides layout problems.
11. Test in presentation mode at the intended device size. Click every
    path, press back, close every overlay, and restart the flow.
12. Share with a short brief: goal, starting point, tasks to try, and
    what feedback is wanted. Note anything intentionally not clickable.

## Quality checks
- Every primary button leads somewhere or is clearly marked inactive.
- Back, close, cancel, and escape paths return to a sensible screen.
- Overlays do not trap the user; focus and dismissal are obvious.
- Transitions do not jump, flash, or move unrelated elements.
- Text remains readable at the presentation size; no tiny 10 px body copy.
- The prototype can be completed without the designer narrating it.

## Pitfalls
- Prototyping every decorative element while the main task stays broken.
- Smart Animate matching wrong layers because names differ between frames.
- Using hover-only interactions for a mobile prototype.
- Hiding critical actions behind gestures with no visible affordance.
- Presenting a polished animation as proof the underlying flow is usable.
- Copying another product's exact screens or branding for a demo.
