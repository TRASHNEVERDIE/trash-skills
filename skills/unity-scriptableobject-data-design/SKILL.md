---
name: unity-scriptableobject-data-design
description: Use ScriptableObjects in Unity for shared game data, tuning tables, and event channels separate from scene objects.
---

# Unity ScriptableObject Data Design

Use ScriptableObjects in Unity for shared game data, tuning tables, and event channels separate from scene objects.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Item, enemy, or ability stats are hard-coded in MonoBehaviours.
- Designers need to tune values without touching code or scenes.
- Systems need decoupled communication without singletons everywhere.

## Inputs to gather

- Data categories: items, enemies, abilities, waves, dialogue
- Which fields are authored vs. computed at runtime
- Who edits the data and how often

## Workflow

1. **Model one asset per definition.** Create a ScriptableObject class per concept (ItemData, EnemyData) with serialized fields and validation.
2. **Separate definition from instance.** Runtime state (current HP, cooldown) lives on components; the asset holds only shared definition.
3. **Add editor validation.** Use OnValidate to clamp ranges, flag missing sprites, and enforce unique IDs.
4. **Build a registry.** Keep a catalog asset or Addressables label listing all definitions for lookup by ID.
5. **Use event channels sparingly.** ScriptableObject events decouple UI from gameplay; document who raises and who listens.
6. **Version the data.** Export a CSV/JSON snapshot before big balance passes so changes can be diffed and reverted.
7. **Guard against runtime mutation.** Never write to shared assets during play unless using a runtime copy.

## Quality checks

- [ ] Two enemies sharing one asset cannot corrupt each other's stats.
- [ ] Missing references are caught in the editor, not at runtime.
- [ ] Designers can add a new item by duplicating an asset, no code change.
- [ ] IDs are unique and stable across saves.

## Pitfalls

- Mutating shared assets at runtime and wondering why values persist in editor.
- One mega-asset holding every system, causing merge conflicts.
- Using ScriptableObjects as a global state dump instead of definitions.
- Forgetting that asset changes in a build are not saved back.

**Deliverable:** Typed data assets with validation, a registry, and a tuning snapshot process.
