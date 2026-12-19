---
name: photo-mode-feature-design
description: Design an in-game photo mode with camera controls, filters, poses, and safe pause behavior.
---

# Photo Mode Feature Design

Design an in-game photo mode with camera controls, filters, poses, and safe pause behavior.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Players want screenshots but gameplay HUD and camera fight them.
- Photo mode breaks quests, timers, or multiplayer fairness.
- Captures look flat without lighting and depth controls.

## Inputs to gather

- Single-player vs. multiplayer constraints
- Camera freedom limits and collision rules
- Sharing: local save, platform capture, in-game gallery

## Workflow

1. **Pause the world safely.** Freeze gameplay and timers; in multiplayer, photo mode is local-camera only or disabled in ranked play.
2. **Free camera with limits.** Orbit/fly camera with range limits and collision so players cannot scout unfairly or clip into secrets.
3. **Provide composition tools.** FOV, roll, depth of field, focus distance, and rule-of-thirds grid.
4. **Add expression controls.** Character poses, facial expressions, hide/show characters and HUD.
5. **Filters with restraint.** Exposure, contrast, saturation, and a few film looks; reset button always visible.
6. **Save clean captures.** High-resolution render option, PNG output, watermark optional and off by default.
7. **Restore state exactly.** Exiting returns camera, time, and enemy states untouched.

## Quality checks

- [ ] Entering/exiting photo mode never changes gameplay state.
- [ ] Captures have no HUD unless player enables it.
- [ ] Camera limits prevent exploit scouting in multiplayer.
- [ ] Photos save at promised resolution on all platforms.

## Pitfalls

- Photo mode pausing a shared multiplayer world.
- Free camera revealing unloaded or secret areas unintentionally.
- Filters that cannot be reset, ruining captures.
- Poses breaking character rigs or clipping through floors.

**Deliverable:** A photo mode spec with camera, controls, and state-safety rules.
