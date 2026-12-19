---
name: roblox-camera-shake-fov
description: Add camera shake, FOV kicks, and landing dips that feel strong without making players sick.
---

# Roblox Camera Shake FOV

Add camera shake, FOV kicks, and landing dips that feel strong without making players sick.

## When to use

Use camera effects for impacts, explosions, sprinting, and damage feedback in your own game.

- Explosion and boss-slam shockwaves.
- Sprint and dash speed sensation.
- Damage flinch and low-health pulse.

## Workflow

1. Build a camera effects module with trauma-based shake: add trauma, decay over time.
2. Offset the camera with smooth noise, scaled by trauma squared.
3. Scale shake by distance to the source for explosions.
4. Add FOV kicks for sprint and dash, lerped back to baseline.
5. Respect a settings toggle for shake intensity and motion sickness.
6. Never shake during menus, cutscenes, or aiming-down-sights precision moments.
7. Cap total offset so the crosshair stays usable.
8. Test on mobile where small screens amplify discomfort.

## Quality checks

- Effects read clearly but never hide gameplay information.
- Shake decays smoothly with no residual offset.
- Settings toggle fully disables shake.
- FOV returns exactly to the player's chosen baseline.

## Pitfalls

- Random per-frame offsets look like vibration, not impact.
- Stacking shakes from many sources causes nausea.
- Camera scripts fighting the default camera cause jitter.
- Effects tied to client FPS feel different per device; use delta time.

## Server authority

Camera effects are client presentation triggered by server-confirmed events.
