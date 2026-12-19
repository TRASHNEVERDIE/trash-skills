---
name: godot-2d-game
description: Make a polished Godot 2D game with TileMapLayer levels, sprites, physics, and camera work.
---

# Godot 2D Game

A 2D Godot game lives or dies on movement feel, collision layers, and readable sprites. Greybox with a CharacterBody2D, then layer art, particles, and sound.

## When to use

- Building a 2D platformer, top-down, or twin-stick game in Godot.
- Setting up TileMapLayer terrain, collisions, and parallax backgrounds.
- Animating sprites with AnimatedSprite2D or AnimationPlayer.
- Tuning Camera2D limits, smoothing, and screen shake.

## Workflow

1. **Pick movement model** — Platformer: gravity + move_and_slide. Top-down: velocity from input vector, normalised for diagonals.
   - Write speeds in pixels per second and tune in a test room.

2. **Set physics layers** — Name layers (World, Player, Enemy, Pickup, Hazard) and set collision layer/mask per body deliberately.
   - Draw a small matrix of who collides with whom.

3. **Paint levels** — Use TileMapLayer with a TileSet that has physics polygons on solid tiles only; add a background layer without collision.
   - Check tile seams by running along long floors.

4. **Animate the character** — Use AnimatedSprite2D SpriteFrames or AnimationPlayer; flip via flip_h, keeping collision unchanged.
   - Match run cycle speed to movement speed to avoid foot sliding.

5. **Add camera behaviour** — Camera2D with position smoothing, drag margins, and limits matching the level; add lookahead toward movement.
   - Test at level corners and during fast falls.

6. **Implement interactions** — Area2D pickups and hazards emit body_entered; check groups (player) instead of node names.
   - Disable monitoring briefly after pickup to avoid double collection.

7. **Add feedback** — Particles on landing/pickup, hit flash via modulate, brief hit-stop, and sound on every key action.
   - Keep effects short so control stays readable.

8. **Test resolution scaling** — Set stretch mode for pixel art (viewport, integer scaling where suitable) and test window resizing.
   - Blurry or shimmering pixels usually mean wrong stretch/filter settings.

## Quality checks

- [ ] Movement, jumping or dashing, and collisions feel consistent at 60 fps.
- [ ] Player never falls through floors or sticks on tile corners.
- [ ] Camera shows the next hazard before the player must react.
- [ ] Sprites stay crisp (or intentionally filtered) at common resolutions.
- [ ] Pickups, hazards, and checkpoints trigger exactly once.

## Pitfalls

- **Position teleporting**: Setting position on a CharacterBody2D skips collision; use velocity and move_and_slide.
- **Layer chaos**: Default layer 1 for everything makes triggers collide physically; assign layers early.
- **Camera with no limits**: Shows void outside levels; set limits and smoothing.
- **Huge sprite sheets**: Untrimmed frames waste memory; trim and share atlases.
- **Effects hiding gameplay**: Particles and shake that obscure hazards frustrate players; keep them brief.
