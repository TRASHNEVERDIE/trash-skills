---
name: gamemaker-room-object-organization
description: Organize GameMaker rooms, layers, objects, and asset folders for levels that scale beyond a prototype.
---

# GameMaker Room and Object Organization

Organize GameMaker rooms, layers, objects, and asset folders for levels that scale beyond a prototype.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Rooms are cluttered and instance order breaks gameplay.
- Assets are impossible to find as the project grows.
- Level transitions and persistent objects misbehave.

## Inputs to gather

- Level list and room sizes/viewports
- Layer needs: background, tiles, instances, effects, UI
- Persistent systems: player, controller, audio

## Workflow

1. **Folder assets by system.** Sprites, objects, sounds, scripts grouped by feature, not by type alone.
2. **Standardize room layers.** Same layer names/order in every room: Background, Tiles, Instances, Effects, GUI.
3. **Use a controller object.** One persistent controller manages game state, transitions, and global systems.
4. **Define room transitions.** Fade/slide transition object with target room and spawn point variables.
5. **Set instance creation order.** Controller first, player spawn logic explicit; never rely on editor click order.
6. **Use tile layers for terrain.** Collision via tilemap checks or dedicated collision layer, consistent across rooms.
7. **Name rooms by chapter.** rm_forest_01 style names sort and search cleanly.

## Quality checks

- [ ] Every room follows the same layer template.
- [ ] Persistent objects exist exactly once across transitions.
- [ ] New level creation is copy-template, not from scratch.
- [ ] Asset search finds any sprite/object in seconds.

## Pitfalls

- Persistent player duplicated after returning to a room.
- GUI drawn in room coordinates instead of Draw GUI event.
- Collision objects hidden but still solid by accident.
- Rooms sized differently with no viewport plan.

**Deliverable:** A room template, layer standard, and asset folder structure.
