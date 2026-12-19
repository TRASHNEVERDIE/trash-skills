---
name: minecraft-mod-basics
description: Create a Minecraft mod for your own game or server with items, blocks, and recipes using a mod loader.
---

# Minecraft Mod Basics

Modding means adding content through a loader API (Fabric, NeoForge, or similar) for versions you own and servers you control. Start with one item and one block, fully working, before designing a content pack.

## When to use

- Adding custom items, blocks, entities, or recipes to Minecraft Java Edition.
- Choosing between Fabric and NeoForge/Forge for a target Minecraft version.
- Setting up a mod development environment with Gradle and mappings.
- Packaging a mod jar and testing it in a clean instance.

## Workflow

1. **Pick version and loader** — Choose one Minecraft version and loader (e.g. Fabric for lightweight, NeoForge for large content) and use its official template.
   - Do not mix tutorials from different versions; APIs change every release.

2. **Set up the workspace** — Install the required JDK, import the Gradle project, and run the client from the IDE once before writing code.
   - Confirm the example mod loads in the log.

3. **Register content correctly** — Register items/blocks in the proper registry events with your mod id namespace (modid:item_name).
   - Registration order and side (client/common) matter.

4. **Add assets** — Provide models, textures, language entries, and loot tables in assets/modid and data/modid folders.
   - Missing lang keys show as raw translation strings in game.

5. **Define behaviour** — Give items use actions, blocks hardness/tool requirements, and recipes via data JSON where possible.
   - Prefer data-driven recipes/loot over hard-coding.

6. **Respect sides** — Keep rendering and client-only code in client entrypoints; never reference client classes from common code.
   - Dedicated server crashes usually come from side violations.

7. **Test in a clean instance** — Build the jar, install it alone in a fresh profile, create a world, craft and use every addition.
   - Check the log for missing models or registry errors.

8. **Document and version** — Write a README with supported versions, dependencies, and install steps; version your releases (1.0.0).
   - State clearly which Minecraft version each jar targets.

## Quality checks

- [ ] Mod loads on both client and a local dedicated server without errors.
- [ ] All items/blocks have names, textures, models, and recipes or loot as intended.
- [ ] No missing-texture checkerboards or raw translation keys.
- [ ] Removing the mod does not corrupt test worlds beyond missing content warnings.
- [ ] Jar is built from a clean Gradle build, not IDE leftovers.

## Pitfalls

- **Version mixing**: Code from an older tutorial in a newer project fails mysteriously; match versions exactly.
- **Client code on server**: Referencing client classes in common code crashes dedicated servers.
- **Editing vanilla files**: Never modify the game jar; use the loader API and data files.
- **Giant first mod**: Fifty half-finished items teach less than one polished item with recipe, model, and lang.
- **Ignoring licences**: Only use textures/code you made or have permission to redistribute.
