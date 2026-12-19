---
name: godot-autoload-singleton-patterns
description: Use Godot autoloads for global state and services without turning them into a tangled god object.
---

# Godot Autoload Singleton Patterns

Autoloads are Godot's answer to managers, but every autoload is a dependency every scene can reach. Keep them few, small, and event-driven.

## When to use

- Save data, settings, or scene transitions are needed everywhere
- Scenes need to communicate without fragile node paths
- Global state keeps getting duplicated across scenes

## Workflow

1. **List candidate globals**
   Write down what truly must survive scene changes: settings, save, audio, scene loader; everything else stays in scenes.

2. **Split by responsibility**
   One autoload per concern (GameState, AudioManager, SaveSystem) instead of a single Globals dumping ground.

3. **Communicate with signals**
   Autoloads emit signals like health_changed or scene_loaded; scenes connect and react instead of polling every frame.

4. **Keep autoloads scene-independent**
   An autoload must not assume a specific level node exists; pass references in or look them up defensively.

5. **Order initialization**
   Autoloads load top-to-bottom; put dependencies (settings) above consumers (audio) and test cold start.

6. **Provide a reset path**
   Add a reset function for new game and tests so run state never leaks between playthroughs.

## Quality checks

- Removing any single level scene does not break autoloads
- New game after game over starts with clean state
- No circular signal loops between autoloads
- Project runs from any scene with F6 for quick testing

## Pitfalls

- Storing per-level enemy lists in a global that never gets cleared
- Autoloads reaching into the current scene by hard-coded paths
- Using autoloads for things a Resource or group call would solve
- Order-dependent bugs that only appear on exported builds
