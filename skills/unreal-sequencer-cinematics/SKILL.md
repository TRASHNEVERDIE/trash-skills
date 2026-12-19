---
name: unreal-sequencer-cinematics
description: Direct Unreal Sequencer cutscenes with cameras, animation tracks, events, and gameplay handoff.
---

# Unreal Sequencer Cinematics

Direct Unreal Sequencer cutscenes with cameras, animation tracks, events, and gameplay handoff.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Cutscenes need camera moves, character acting, and timed events.
- Gameplay must hand off to and from cinematics cleanly.
- Skipping, subtitles, and localization must work.

## Inputs to gather

- Shot list and dialogue script
- Characters, props, and level state involved
- Skip, subtitle, and camera-blend requirements

## Workflow

1. **Storyboard the shots.** Define camera angles and durations before placing tracks; keep shots purposeful.
2. **Use possessables vs. spawnables.** Possess level actors for continuity; spawn temporary actors for one-off scenes.
3. **Animate cameras on rails.** CineCamera with focal length and focus tracks; avoid handheld noise unless intended.
4. **Trigger events from tracks.** Event tracks fire dialogue, sounds, and gameplay flags at exact frames.
5. **Handle player handoff.** Disable input, blend camera in/out, and restore exact gameplay state on finish or skip.
6. **Add subtitles as data.** Subtitle cues with localization keys, timed to dialogue audio.
7. **Test skip at every shot.** Skipping mid-animation must not leave doors closed or flags unset.

## Quality checks

- [ ] Skipping produces identical world state to watching fully.
- [ ] Camera blends in and out without pops or FOV jumps.
- [ ] Subtitles match audio timing in every language.
- [ ] Cutscene works when replayed or loaded from a checkpoint.

## Pitfalls

- Hard-coding gameplay state changes inside animation notifies only.
- Characters sliding because root motion and sequencer transforms fight.
- No skip path until QA asks for it.
- Cameras clipping through set geometry on wide shots.

**Deliverable:** A sequencer scene with shot list, event tracks, and tested skip/handoff.
