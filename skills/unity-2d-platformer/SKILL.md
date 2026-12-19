---
name: unity-2d-platformer
description: Create a responsive Unity 2D platformer with tight movement, tilemaps, enemies, and checkpoints.
---

# Unity 2D Platformer

Platformer feel comes from acceleration curves, jump buffering, coyote time, and readable collision, not raw speed. Build one excellent test room before designing many levels.

## When to use

- Making a side-scrolling character that runs, jumps, and lands reliably.
- Setting up Tilemap levels, one-way platforms, hazards, and moving platforms.
- Adding coyote time, jump buffering, variable jump height, and wall interactions.
- Tuning camera follow and animation states for a 2D platformer.

## Workflow

1. **Define movement numbers** — Choose run speed, acceleration, deceleration, jump height, time to apex, and fall gravity multiplier as serialized fields.
   - Tune in a test room with marked jump heights.

2. **Move with Rigidbody2D** — Set velocity in FixedUpdate, preserve vertical velocity when changing horizontal speed, and cap fall speed.
   - Use a capsule collider and freeze Z rotation.

3. **Detect ground robustly** — Use a small ground-check box or cast slightly below the feet on a Ground layer mask.
   - Test edges, slopes, and standing half-off a tile.

4. **Add forgiveness** — Implement 0.08-0.12s coyote time and jump buffering, plus jump cut when the button is released early.
   - These three features change feel more than new art.

5. **Build levels with Tilemaps** — Separate visual tilemap from collision tilemap; use composite colliders where appropriate.
   - Paint a route, then test every mandatory jump at minimum speed.

6. **Handle special platforms** — One-way platforms use PlatformEffector2D; moving platforms should carry the player via parenting or velocity transfer.
   - Test jumping up through and dropping down.

7. **Add hazards and checkpoints** — Spikes, pits, and enemies respawn the player at the last checkpoint with brief invulnerability.
   - Never respawn inside a hazard collider.

8. **Animate from state** — Drive Animator parameters (speed, grounded, vertical velocity) from movement state, not input alone.
   - Check land, fall, and turnaround transitions.

## Quality checks

- [ ] The character can clear every required gap with a small margin, not pixel-perfect input.
- [ ] No sticking on tile seams, walls, or platform edges.
- [ ] Jump feels responsive at low and high frame rates.
- [ ] Camera never shows outside the intended level bounds awkwardly.
- [ ] Death and checkpoint respawn are fast and unambiguous.

## Pitfalls

- **Transform movement**: Moving the transform through colliders causes tunnelling; use Rigidbody2D velocity.
- **Floaty jumps**: Equal rise/fall gravity feels moon-like; increase gravity while falling.
- **Single ground ray**: One centre ray misses edge landings; use a box cast near foot width.
- **Animation-driven physics**: Root motion fighting the Rigidbody causes sliding; keep 2D movement code-driven.
- **Levels before feel**: Ten levels built around bad movement all need rework; tune first.
