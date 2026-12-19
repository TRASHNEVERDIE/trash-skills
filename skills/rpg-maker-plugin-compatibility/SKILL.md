---
name: rpg-maker-plugin-compatibility
description: Select, order, and test RPG Maker plugins to avoid conflicts, save corruption, and performance problems.
---

# RPG Maker Plugin Compatibility

Select, order, and test RPG Maker plugins to avoid conflicts, save corruption, and performance problems.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Adding a plugin broke menus, battles, or saves.
- Plugin order requirements are unclear.
- A project depends on plugins nobody maintains.

## Inputs to gather

- Feature gaps plugins must fill
- Engine version (MV/MZ) and plugin versions
- Save compatibility expectations for updates

## Workflow

1. **Audit before installing.** Add one plugin at a time; read its help text for order and parameter requirements.
2. **Order by system.** Core/engine plugins first, then battle, menu, map, and cosmetic last unless docs say otherwise.
3. **Test the golden path.** After each addition: new game, save, load, battle, menu, transfer.
4. **Check aliasing behavior.** Prefer plugins that alias methods over overwriting; overwrites cause silent conflicts.
5. **Record versions.** Keep a plugin manifest with version, source, license, and local modifications.
6. **Back up before updates.** Copy the project before updating plugins; test old saves after.
7. **Remove unused plugins.** Disabled-but-present plugins still cost load time and confusion; delete them.

## Quality checks

- [ ] Plugin list has versions, licenses, and order documented.
- [ ] Old saves load after plugin updates or migration is handled.
- [ ] No console errors in a full playthrough of core loops.
- [ ] Frame rate on target hardware holds with all plugins on.

## Pitfalls

- Installing ten plugins at once, then bisecting for a week.
- Editing plugin code without noting changes for updates.
- Using plugins for features the engine already has.
- Ignoring commercial-use license terms of plugins/assets.

**Deliverable:** A plugin manifest with tested load order and save-compatibility checks.
