---
name: roblox-first-person-viewmodels
description: Build first-person viewmodels with arms, weapons, sway, and bob that do not clip the world.
---

# Roblox First Person Viewmodels

Build first-person viewmodels with arms, weapons, sway, and bob that do not clip the world.

## When to use

Use viewmodels when first-person tools need polished presentation separate from the world model.

- FPS or first-person adventure tools.
- Inspect animations and reload sequences.
- Skins and charms shown only to the owner.

## Workflow

1. Clone a viewmodel rig into the camera or a dedicated viewport setup.
2. Strip collision and shadows from viewmodel parts.
3. Drive sway from camera rotation delta with spring smoothing.
4. Add walk bob tied to movement speed, subtle at sprint.
5. Play equip, reload, and inspect animations on the viewmodel rig.
6. Hide the real character's arms and tool locally to avoid doubles.
7. Keep world model visible to other players via the normal tool.
8. Handle FOV changes so the viewmodel does not distort at sprint.

## Quality checks

- Viewmodel never clips through walls visibly.
- Sway settles without oscillation or lag.
- Other players see the standard third-person tool.
- Switching tools swaps viewmodels with no leftover parts.

## Pitfalls

- Parenting to camera without cleanup leaks models on respawn.
- Viewmodel parts with CanCollide push the character.
- Excessive bob makes aiming feel swimmy.
- Animations authored for world rigs may not fit viewmodel proportions.

## Server authority

The viewmodel is cosmetic; firing logic and ammo are validated on the server.
