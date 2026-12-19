---
name: roblox-raycast-collision-groups
description: Organize raycasts and physics with collision groups and RaycastParams filters.
---

# Roblox Raycast Collision Groups

Organize raycasts and physics with collision groups and RaycastParams filters.

## When to use

Use collision groups when projectiles, characters, and scenery need selective interaction.

- Bullets that pass through teammates but hit enemies.
- Vehicles that should not collide with small props.
- Invisible barriers players hit but projectiles ignore.

## Workflow

1. Register collision groups in a setup script: Characters, Projectiles, Scenery, Triggers.
2. Set group collision matrix deliberately; default-deny, then allow pairs.
3. Assign groups at spawn for characters and dynamically created parts.
4. Build RaycastParams with FilterType and a filter list per weapon or tool.
5. Use CollisionGroup on parts rather than CanCollide toggles where selectivity matters.
6. Keep a debug view listing each part's group in Studio.
7. Test edge cases: standing on a vehicle, shooting through glass, melee through fences.
8. Document the matrix in the project readme for level designers.

## Quality checks

- Projectiles interact exactly with intended groups.
- No character falls through floors after group changes.
- Raycasts ignore the shooter's own character and weapon.
- New props get a sensible default group.

## Pitfalls

- Forgetting to assign a group leaves parts in Default colliding with all.
- Group names are strings; typos silently create new groups.
- Physics groups do not replace server hit validation.
- Too many groups become unmaintainable; keep the matrix small.

## Server authority

Collision setup shapes physics locally, but damage and rewards remain server decisions.
