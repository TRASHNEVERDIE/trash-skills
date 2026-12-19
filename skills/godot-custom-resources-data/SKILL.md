---
name: godot-custom-resources-data
description: Model game data in Godot with custom Resource classes for items, enemies, dialogue, and tuning tables.
---

# Godot Custom Resources Data

Model game data in Godot with custom Resource classes for items, enemies, dialogue, and tuning tables.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Stats are hard-coded in scripts or scattered in dictionaries.
- Designers need inspector-editable data assets.
- Save files and content need stable IDs.

## Inputs to gather

- Data types and fields per type
- Authoring workflow: who creates and edits assets
- Runtime mutation rules: shared vs. duplicated resources

## Workflow

1. **Define Resource classes.** One script per data type with @export fields and a stable string ID.
2. **Save .tres assets per entry.** Each item/enemy is a resource file designers can duplicate and edit.
3. **Validate in _init or editor.** Check required fields and ranges; print clear errors naming the asset.
4. **Build a catalog.** An autoload or registry resource lists all entries for lookup by ID at runtime.
5. **Duplicate before mutating.** Call duplicate() when runtime state must differ per instance; never edit shared assets in play.
6. **Use resource references for links.** Loot tables reference item resources directly instead of string paths.
7. **Snapshot before balance passes.** Export resources to CSV for diffing large tuning changes.

## Quality checks

- [ ] Adding content needs no code changes.
- [ ] Shared resources are never mutated during gameplay.
- [ ] IDs survive renaming files and moving folders.
- [ ] Inspector shows grouped, ranged fields designers cannot break easily.

## Pitfalls

- Storing current HP inside a shared enemy resource.
- String paths to resources that break on rename.
- One resource class trying to describe every system.
- Forgetting resources are shared by default across instances.

**Deliverable:** Typed resource classes, per-entry .tres assets, and an ID registry.
