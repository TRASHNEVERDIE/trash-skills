---
name: godot-scene-composition-patterns
description: Compose Godot games from small reusable scenes with instancing, inherited scenes, and clean node responsibilities.
---

# Godot Scene Composition Patterns

Compose Godot games from small reusable scenes with instancing, inherited scenes, and clean node responsibilities.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- One giant scene holds the whole game and nobody dares edit it.
- Enemies and pickups are rebuilt by hand in every level.
- Changes to a character must be repeated in ten places.

## Inputs to gather

- Entity list: player, enemies, pickups, doors, hazards
- Shared behaviors vs. per-instance variation
- Level structure and streaming needs

## Workflow

1. **One scene per entity.** Player, each enemy type, and each pickup is its own scene with its own script root.
2. **Compose with child scenes.** Health bar, hitbox, and audio player are child scenes reused across entities.
3. **Instance, don't copy.** Levels instance entity scenes; per-instance exports set patrol points, loot, or dialogue.
4. **Use inherited scenes carefully.** Inherit only when structure truly extends; prefer composition with variant exports.
5. **Keep the root script thin.** Root coordinates child components; movement, health, and AI live in focused child nodes/scripts.
6. **Name nodes by role.** Sprite, Collision, Hurtbox, AnimationPlayer — consistent names make code portable.
7. **Test scenes standalone.** Each entity scene runs alone in a test room without level dependencies.

## Quality checks

- [ ] Editing an entity scene updates every level instance.
- [ ] No duplicated node subtrees maintained by hand.
- [ ] Scene tree depth stays readable; no 12-level nesting.
- [ ] Instancing at runtime works identically to editor placement.

## Pitfalls

- Making the level scene own gameplay logic that belongs to entities.
- Inherited scenes where a parent change silently breaks children.
- Exporting node references that break when scenes are reparented.
- One 'Main' scene with thousands of nodes and merge conflicts.

**Deliverable:** A scene library of composable entities plus level scenes that only instance them.
