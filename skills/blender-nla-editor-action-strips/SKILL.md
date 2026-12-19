---
name: blender-nla-editor-action-strips
description: Layer and blend animation actions in the NLA editor to build cycles, idles, and layered performances.
---

# Blender Nla Editor Action Strips

The NLA editor turns actions into reusable clips: blend a walk with a wave, loop an idle under
dialogue, time-scale a cycle to match speed.

## When to use

- Game sets: idle, walk, run, gestures
- Layering upper-body actions over locomotion
- Retiming cycles without re-keying
- Crowd variation from shared clips

## Workflow

1. Author each action cleanly first with consistent bone names and rest pose.
2. Push actions into NLA strips on named tracks by body region or purpose.
3. Set extrapolation (Hold vs Nothing) deliberately; accidental Hold freezes poses.
4. Blend with influence keyframes or strip blend handles for smooth transitions.
5. Use additive blending for gestures over a base cycle, authored around neutral.
6. Time-scale strips to match ground speed and prevent foot sliding.
7. Mask strips to bone groups where the pipeline supports it.
8. Solo tracks to isolate which strip causes an artifact.
9. Bake the stack to one action for engines that ignore NLA.
10. Keep the un-baked master file for future edits.

## Quality checks

- Transitions blend without pops
- Cycles loop seamlessly at strip boundaries
- Foot speed matches ground, no skating
- Additive layers do not drift the root
- Baked export matches viewport playback
- Track names explain the stack at a glance

## Pitfalls

- Editing keys while a strip is muted
- Additive action authored posed adds permanent offset
- Hold extrapolation freezing between strips
- Root motion double-counted across tracks
- Exporting without baking loses layers
- Strips overlapping with full influence both ways
