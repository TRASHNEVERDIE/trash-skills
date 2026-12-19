---
name: godot-physics-layers-collision
description: Organize Godot physics layers and masks so bodies, areas, and raycasts interact only as intended.
---

# Godot Physics Layers Collision

Layers and masks are a 32-bit contract for the whole project. Naming them and documenting the matrix prevents the classic invisible-wall bugs.

## When to use

- Projectiles hit their own shooter or pass through enemies
- Pickups trigger on enemies instead of only the player
- Raycasts for line-of-sight hit triggers and decoration

## Workflow

1. **Name every layer**
   In Project Settings, name layers like World, Player, Enemy, PlayerHitbox, EnemyHitbox, Pickup, Trigger.

2. **Design the matrix on paper**
   For each pair, decide collide, detect-only, or ignore; hitboxes usually detect, bodies collide.

3. **Separate body from hitbox**
   CharacterBody on its layer, hurtbox Area2D/3D on another, so movement and damage rules evolve independently.

4. **Set masks minimally**
   A mask should list only layers that object must sense; broad masks cause mystery collisions and cost.

5. **Filter raycasts explicitly**
   Give vision and weapon raycasts a mask of World plus targets, excluding triggers and pickups.

6. **Audit with debug draw**
   Enable collision shape visibility and test each interaction pair in a small test scene.

## Quality checks

- Player walks through pickups' areas but collects them via detection
- Enemy projectiles never collide with other enemies unless designed
- Line-of-sight ray is blocked by walls, not by grass triggers
- Layer names in settings match the design matrix exactly

## Pitfalls

- Everything on layer 1, making selective interaction impossible
- Mask set but layer forgotten, so objects sense but are never sensed
- Using collision layers to hide visuals instead of visibility flags
- Renumbering layers mid-project and breaking every scene silently
