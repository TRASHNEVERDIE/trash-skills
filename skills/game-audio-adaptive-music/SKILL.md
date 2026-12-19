---
name: game-audio-adaptive-music
description: Compose and implement adaptive music that reacts to gameplay intensity and state.
---

# Game Audio Adaptive Music

Compose and implement adaptive music that reacts to gameplay intensity and state.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Music loops regardless of danger or calm
- Transitions between tracks are jarring
- Stingers and layers need a system, not files

## Workflow
1. **Intensity layers** — Base, rhythm, melody, and danger stems that fade in by gameplay state.
   Verify this step in a playable build or simulation before moving on.
2. **Vertical remixing** — Layers share tempo and key; horizontal resequencing moves between sections on bar boundaries.
   Verify this step in a playable build or simulation before moving on.
3. **State machine for music** — Explore, combat, boss, victory, defeat with transition rules and cooldowns.
   Verify this step in a playable build or simulation before moving on.
4. **Stingers quantized** — Short motifs triggered on the beat grid so they feel composed, not pasted.
   Verify this step in a playable build or simulation before moving on.
5. **Ducking and mixing** — Music ducks under dialogue and critical cues; loudness matched across stems.
   Verify this step in a playable build or simulation before moving on.
6. **Loop points sample-accurate** — Export with exact loop regions and test for clicks.
   Verify this step in a playable build or simulation before moving on.
7. **Implementation in middleware or engine** — FMOD/Wwise parameters or engine audio components driven by game state.
   Verify this step in a playable build or simulation before moving on.
8. **Silence as a tool** — Dropping music before a scare or reveal heightens impact.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Music intensity matches gameplay state
- [ ] Transitions land on musical boundaries
- [ ] Dialogue stays intelligible over music
- [ ] Loops are click-free

## Pitfalls
- Crossfading unrelated tracks mid-bar
- Combat music starting after fight ends
- Stems in different keys or tempos
- Music louder than critical sound cues

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
