---
name: game-accessibility-remapping
description: Implement full control remapping, difficulty assists, and accessibility options in games.
---

# Game Accessibility Remapping

Implement full control remapping, difficulty assists, and accessibility options in games.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Players cannot rebind keys or buttons
- Color, flashing, or timing block some players
- Accessibility options are scattered or hidden

## Workflow
1. **Remap everything** — Keyboard, mouse, and gamepad, including menus; detect conflicts and allow unbinding.
   Verify this step in a playable build or simulation before moving on.
2. **Presets plus custom** — Left-handed, one-handed, and controller presets as starting points.
   Verify this step in a playable build or simulation before moving on.
3. **Text and UI scaling** — Font size options, high-contrast UI, and subtitles with speaker names and size control.
   Verify this step in a playable build or simulation before moving on.
4. **Colorblind-safe design** — Shape, icon, and pattern coding alongside color for every gameplay signal.
   Verify this step in a playable build or simulation before moving on.
5. **Timing assists** — Hold-versus-mash toggles, aim assist levels, auto-sprint, and generous input windows.
   Verify this step in a playable build or simulation before moving on.
6. **Motion comfort** — Camera shake, FOV, motion blur, and flashing toggles; respect photosensitivity limits.
   Verify this step in a playable build or simulation before moving on.
7. **Difficulty assists without stigma** — Damage taken/dealt sliders and checkpoints, framed as options not cheats.
   Verify this step in a playable build or simulation before moving on.
8. **Test with real settings** — Play a full level using only remapped controls and largest text.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Every action is remappable without conflicts
- [ ] No gameplay signal relies on color alone
- [ ] Subtitles identify speakers and sounds
- [ ] Assists are available without penalty labels

## Pitfalls
- Hardcoded keys in menus or QTEs
- Accessibility buried three menus deep
- Flashing effects with no toggle
- Remapping that resets after updates

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
