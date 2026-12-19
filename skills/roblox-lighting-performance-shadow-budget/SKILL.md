---
name: roblox-lighting-performance-shadow-budget
description: Balance lighting quality and shadow cost across desktop and mobile devices.
---

# Roblox Lighting Performance Shadow Budget

Shadows and many dynamic lights are beautiful until a phone renders your game at 12 fps.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Night scenes, torches, or neon cities
- Mobile performance complaints
- Future lighting with many light sources
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Count dynamic lights per area.** Audit PointLights and SpotLights visible simultaneously from worst viewpoints.
   Test it with two Studio players so replication gaps show up immediately.
2. **Reserve shadows for key lights.** Most lights cast no shadow; hero lights do.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Bake ambience into materials.** Use ambient and environment settings instead of filler lights.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Scale by quality level.** Reduce shadow map and light count on low graphics settings via scripts.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Avoid overlapping light ranges.** Large-radius lights overlapping force expensive per-pixel work.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Profile at night, worst case.** Measure frame time in the darkest, most-lit scene on low-end emulation.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Night scene holds fps target on low-end emulation.
- Shadows exist where players look, absent where they do not.
- Light count per view stays under your budget.
- Day and night both remain readable.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Every torch and lamp casting real-time shadows.
- Huge light ranges overlapping across the whole map.
- Testing performance only in daylight.
- Neon materials plus bloom plus shadows with no budget.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
