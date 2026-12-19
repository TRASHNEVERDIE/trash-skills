---
name: minecraft-datapack-basics
description: Build a Minecraft data pack with recipes, loot tables, advancements, and functions using JSON and commands.
---

# Minecraft Datapack Basics

Data packs change game data without code: recipes, loot, advancements, worldgen, and command functions. They are ideal for customising your own world or server safely and reversibly.

## When to use

- Adding custom crafting recipes, loot tables, or advancements to a world.
- Writing .mcfunction files for shops, minigames, or admin tools on your server.
- Customising mob drops, chest loot, or block drops.
- Packaging and enabling a data pack in single-player or on a server.

## Workflow

1. **Create pack structure** — Make pack.mcmeta with the correct pack_format for your version, plus data/<namespace>/ folders.
   - Wrong pack_format shows as incompatible; check the format table for your version.

2. **Namespace everything** — Use your own namespace (e.g. mypack:) for functions, loot tables, and advancements to avoid clashing with vanilla.
   - Only override minecraft: files intentionally.

3. **Write one recipe** — Add a shaped/shapeless recipe JSON, reload with /reload, and test it in a crafting table.
   - Validate JSON syntax; one comma breaks the file and only shows in the log.

4. **Add loot tables** — Define block/mob/chest loot with pools, rolls, and conditions such as killed_by_player.
   - Test with /loot give to iterate quickly.

5. **Write functions** — Put repeatable command sequences in .mcfunction files; use tick/load function tags sparingly.
   - A tick function running heavy selectors every tick lags the server.

6. **Use scoreboards and tags** — Track points, timers, and states with scoreboard objectives and entity tags instead of name matching.
   - Clean up objectives when the pack is removed.

7. **Test enable/disable** — Run /datapack enable/disable, check /reload errors in chat/log, and confirm the world still loads without the pack.
   - Back up the world before testing worldgen changes.

8. **Package and document** — Zip the pack with pack.mcmeta at the zip root, include a README with version and install steps.
   - Test the zip itself, not just the folder.

## Quality checks

- [ ] /reload completes with no red errors in log or chat.
- [ ] Recipes, loot, and advancements work in survival, not only creative.
- [ ] Functions run at intended frequency and stop when disabled.
- [ ] Pack works on a fresh world and on the target server version.
- [ ] Removing the pack leaves the world playable.

## Pitfalls

- **Wrong pack_format**: Copying an old tutorial's format marks the pack incompatible on new versions.
- **JSON typos**: Trailing commas and unquoted keys fail silently; validate before testing.
- **Heavy tick functions**: @e selectors over all entities every tick cause lag; narrow selectors and intervals.
- **Overriding vanilla blindly**: Replacing a vanilla loot table removes all default drops; copy and extend carefully.
- **No backup**: Worldgen experiments can corrupt chunks; always test on a copy.
