---
name: godot-signals-architecture
description: Architect Godot games with signals, groups, and autoloads without spaghetti dependencies.
---

# Godot Signals Architecture

Architect Godot games with signals, groups, and autoloads without spaghetti dependencies.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Nodes reach across the tree with fragile paths
- UI and gameplay are tightly coupled
- Autoloads became a dumping ground

## Workflow
1. **Signal up, call down** — Children emit signals; parents connect and coordinate; avoid child-to-parent calls.
   Verify this step in a playable build or simulation before moving on.
2. **Typed signals with parameters** — Declare argument types so connections fail loudly, not silently.
   Verify this step in a playable build or simulation before moving on.
3. **Groups for queries** — Enemies, pickups, and interactables found by group, not stored node lists.
   Verify this step in a playable build or simulation before moving on.
4. **Autoloads with single jobs** — Game state, audio, save, and scene manager each own one concern.
   Verify this step in a playable build or simulation before moving on.
5. **Event bus sparingly** — Global signals only for truly global events like player death or level complete.
   Verify this step in a playable build or simulation before moving on.
6. **Disconnect hygiene** — Connect in ready, rely on automatic disconnect on free, avoid duplicate connections.
   Verify this step in a playable build or simulation before moving on.
7. **Scene composition** — Small reusable scenes with exported properties instead of one giant level script.
   Verify this step in a playable build or simulation before moving on.
8. **Test in isolation** — Each scene runs standalone with dummy data for quick iteration.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Scenes run standalone for testing
- [ ] No fragile absolute node paths
- [ ] Autoloads each own one system
- [ ] Signal connections are typed and documented

## Pitfalls
- get_node paths across unrelated scenes
- One autoload holding all game state
- Signals emitted every frame for polling jobs
- UI directly modifying gameplay variables

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
