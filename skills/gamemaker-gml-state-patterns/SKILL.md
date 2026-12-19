---
name: gamemaker-gml-state-patterns
description: Structure GameMaker GML with state machines, structs, methods, and script functions for clean gameplay code.
---

# GameMaker GML State Patterns

Structure GameMaker GML with state machines, structs, methods, and script functions for clean gameplay code.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Step events became giant if-else chains.
- Enemy and player logic share copy-pasted code.
- New GameMaker features (structs, methods) are unused.

## Inputs to gather

- Entity types and their states
- Shared systems: health, movement, animation
- GameMaker version and target platforms

## Workflow

1. **Model states as functions.** Each state is a method/function; a state variable holds the current one.
2. **Use enums for state IDs.** Readable transitions and switch statements instead of magic numbers.
3. **Encapsulate with structs.** Inventory, stats, and save data as structs with methods, not parallel arrays.
4. **Share via parent objects.** Parent enemy object holds health/damage; children override behavior events.
5. **Write script functions for systems.** Damage, spawning, and audio helpers as global functions with clear parameters.
6. **Separate step from draw.** Logic in Step, rendering in Draw; never change state while drawing.
7. **Add transition guards.** Enter/exit functions per state reset timers and animation cleanly.

## Quality checks

- [ ] Adding a state touches one function and one transition.
- [ ] No duplicated damage/health code across objects.
- [ ] Draw events contain no gameplay mutation.
- [ ] State transitions are listed and testable per entity.

## Pitfalls

- One Step event with nested conditions five levels deep.
- Global variables for everything because structs feel unfamiliar.
- Parent events overridden without calling event_inherited where needed.
- Animation end checks scattered instead of state-driven.

**Deliverable:** A state-machine template and struct-based data model for entities.
