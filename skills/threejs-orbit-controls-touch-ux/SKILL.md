---
name: threejs-orbit-controls-touch-ux
description: Tune OrbitControls for touch and mouse so 3D viewers feel deliberate, constrained, and accessible.
---

# Threejs Orbit Controls Touch Ux

Default OrbitControls allow going under the floor and zooming inside the model. Constraints and
damping turn a tech demo into a product.

## When to use

- Product viewers and configurators
- Architectural walkthroughs
- Data globes and maps in 3D
- Any embed where users can get lost

## Workflow

1. Set min/max distance from model size; maxPolarAngle just under horizon to prevent under-floor views.
2. Enable damping with a modest factor and call controls.update in the loop.
3. Map touches: one finger rotate, two finger dolly-pan; disable pan if users lose the model.
4. Set target to model center of interest, not origin, especially for tall objects.
5. Add auto-rotate that pauses on interaction and resumes after idle, respecting reduced-motion.
6. Clamp pan within a bounding box via target clamping each frame.
7. Provide reset-view button and keyboard alternatives for accessibility.
8. Prevent page scroll conflicts: touch-action none on canvas, but allow scroll past the embed.
9. Zoom to cursor for inspection tools; center zoom for product viewers.
10. Test with trackpad pinch, mouse wheel, and real phone gestures.

## Quality checks

- Users cannot get lost under floor or inside mesh
- Damping feels smooth, not floaty
- Auto-rotate yields instantly to input
- Reset view always recovers framing
- Page scroll still possible around embed
- Keyboard users can orbit and zoom

## Pitfalls

- Unbounded polar angle flips the world
- Pan enabled with no limits: model lost forever
- Damping without update call: jerky motion
- Auto-rotate fighting the user
- Canvas trapping mobile page scroll
- Target at origin for an off-center model
