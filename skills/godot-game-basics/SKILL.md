---
name: godot-game-basics
description: Build a complete small game in Godot with scenes, nodes, signals, and exported builds.
---

# Godot Game Basics

Godot rewards composition: small scenes instanced into bigger ones, signals for communication, and resources for data. Learn those three ideas and most projects stay tidy.

## When to use

- Starting a first Godot 4 project in GDScript or C#.
- Deciding scene structure for player, enemies, levels, and UI.
- Connecting objects with signals, groups, and autoloads without spaghetti.
- Exporting a test build for desktop, web, or mobile.

## Workflow

1. **Configure the project** — Set window size/stretch mode, input actions (move_left, jump, interact), physics layers, and a main scene.
   - Name input actions by intent, not by key.

2. **Compose with scenes** — Make Player, Enemy, Coin, and HUD as separate .tscn scenes; instance them into Level scenes.
   - A scene should work when run on its own (F6).

3. **Use the right node types** — CharacterBody2D/3D for movers, Area2D/3D for triggers, StaticBody for level geometry, Control for UI.
   - Do not move physics bodies by setting position each frame.

4. **Communicate with signals** — Emit signals such as health_changed or coin_collected; let parents or a game state node listen.
   - Avoid get_parent().get_parent() chains.

5. **Use autoloads sparingly** — Reserve autoloads (singletons) for truly global services: save data, audio, scene switching.
   - Gameplay objects should not hide in autoloads.

6. **Store data in resources** — Use custom Resources or dictionaries for item stats, enemy types, and level lists.
   - Designers can edit resources without touching code.

7. **Add game flow** — Implement menu, play, pause (get_tree().paused with process modes), game over, and restart.
   - Test pause with animations and timers running.

8. **Export early** — Install export templates, create presets, and run the exported build outside the editor.
   - Check file paths are case-correct for exported platforms.

## Quality checks

- [ ] Main scene runs from a clean checkout with no missing resources.
- [ ] Scenes can be instanced twice without breaking (no hard-coded unique paths).
- [ ] Signals are connected in code or editor consistently, not both by accident.
- [ ] Pause, restart, and scene changes reset state correctly.
- [ ] Exported build launches and saves/loads if promised.

## Pitfalls

- **God scene**: One giant scene with every system becomes uneditable; split by responsibility.
- **Polling in _process**: Checking overlaps or input in every node wastes cycles; use signals and physics callbacks.
- **Hard-coded paths**: $"../UI/Label" breaks when reparented; use exported NodePaths or signals.
- **Autoload everything**: Global state that never resets causes bugs between runs; reset it explicitly.
- **Ignoring stretch settings**: UI and pixel art distort without stretch mode and aspect configured.
