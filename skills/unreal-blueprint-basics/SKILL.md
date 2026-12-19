---
name: unreal-blueprint-basics
description: Prototype Unreal Engine gameplay with Blueprints, components, events, and clean graph organisation.
---

# Unreal Blueprint Basics

Blueprints are real programming: variables, functions, events, and interfaces still need structure. Build small, testable Blueprints and keep graphs readable enough to debug later.

## When to use

- Prototyping mechanics in Unreal without writing C++.
- Creating interactive doors, pickups, triggers, and simple enemies.
- Organising Blueprint variables, functions, macros, and event dispatchers.
- Debugging Blueprint execution flow, casting, and references.

## Workflow

1. **Choose Blueprint classes** — Actor for world objects, Character/Pawn for movers, ActorComponent for reusable behaviour, Widget for UI.
   - Inherit from a project base class when several Blueprints share logic.

2. **Plan variables** — Expose designer values (speed, health, damage) as editable variables with categories and sensible defaults.
   - Mark replication only if the game is networked.

3. **Use components** — Add StaticMesh, Collision, Audio, and movement components; attach and name them clearly.
   - Components keep one Blueprint from becoming a monolith.

4. **Wire events, not Tick** — Prefer BeginPlay, overlap, input action, and timer events; use Event Tick only for truly continuous work.
   - Gate Tick with a bool or disable it when idle.

5. **Communicate via interfaces** — Use Blueprint Interfaces (Interact, Damageable) instead of casting to specific classes everywhere.
   - Casting creates hard references and load-order bloat.

6. **Extract functions** — Turn repeated graph chunks into functions with clear inputs/outputs; use local variables inside them.
   - A function should fit on one screen.

7. **Comment and reroute** — Add comment boxes around graph sections, align wires with reroute nodes, and name custom events as verbs.
   - Future you is a stranger; leave a map.

8. **Test in isolation** — Place the Blueprint in a test map, trigger every branch, and check the Output Log for Accessed None warnings.
   - Validate references with Is Valid before use.

## Quality checks

- [ ] No Accessed None or infinite-loop errors in the Output Log.
- [ ] Graphs are commented, aligned, and split into functions.
- [ ] Designers can tweak exposed variables without opening graphs.
- [ ] Interaction works through interfaces on multiple object types.
- [ ] Performance stays smooth with many instances (no heavy Tick).

## Pitfalls

- **Cast everything**: Casting to the player class in every object creates fragile references; use interfaces.
- **Tick abuse**: Per-frame line traces in dozens of actors tank performance; use timers and events.
- **Spaghetti graphs**: Uncommented 200-node graphs cannot be debugged; extract functions early.
- **Hard references**: Direct Blueprint references load whole chains into memory; consider soft references for large assets.
- **Ignoring collision channels**: Overlap events failing is usually channel/response settings, not graph logic.
