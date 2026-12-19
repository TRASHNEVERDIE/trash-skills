---
name: unity-physics-collision-matrix
description: Design Unity physics layers, collision matrix, triggers, and rigidbody settings for predictable gameplay interactions.
---

# Unity Physics Collision Matrix

Design Unity physics layers, collision matrix, triggers, and rigidbody settings for predictable gameplay interactions.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Objects collide with things they should pass through, or miss hits.
- Physics cost is high because everything checks against everything.
- Projectiles, pickups, and characters need different interaction rules.

## Inputs to gather

- List of entity types: player, enemy, projectile, pickup, terrain, trigger
- Which pairs should collide, trigger, or ignore
- Target platforms and expected body counts

## Workflow

1. **Name layers by role.** Assign layers like Player, Enemy, PlayerProjectile, Pickup, World; reserve few layers, you only have 32.
2. **Draw the matrix on paper.** Mark collide/trigger/ignore for every pair before touching Project Settings.
3. **Separate hitboxes from bodies.** Use trigger child colliders for damage zones and solid colliders for movement.
4. **Choose body types deliberately.** Dynamic for simulated objects, kinematic for movers, static for level geometry.
5. **Tune solver settings.** Set fixed timestep, solver iterations, and sleep thresholds based on stacking and speed needs.
6. **Use continuous collision selectively.** Enable CCD only on fast projectiles to avoid tunneling without paying everywhere.
7. **Profile physics step.** Watch Physics.Processing in the Profiler with worst-case enemy counts.

## Quality checks

- [ ] Every layer pair has an intentional setting, none left default by accident.
- [ ] Fast projectiles never tunnel through thin walls at target framerate.
- [ ] Triggers fire once per intended event, not per frame spam.
- [ ] Physics step time stays within budget in the busiest scene.

## Pitfalls

- Putting everything on Default layer and filtering in code with tags.
- Scaling colliders non-uniformly and getting skewed physics.
- Moving kinematic bodies by transform instead of MovePosition.
- Ignoring layer limits until the project runs out mid-production.

**Deliverable:** A documented layer list, collision matrix, and per-entity body setup.
