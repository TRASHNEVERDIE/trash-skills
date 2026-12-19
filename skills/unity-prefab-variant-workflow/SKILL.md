---
name: unity-prefab-variant-workflow
description: Build maintainable Unity prefab families with base prefabs, variants, and nested prefabs without override drift.
---

# Unity Prefab Variant Workflow

Build maintainable Unity prefab families with base prefabs, variants, and nested prefabs without override drift.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Several enemy, prop, or UI objects share structure but differ in stats, art, or behavior.
- A scene is full of copy-pasted objects that must be updated one by one.
- You need team-safe prefabs that designers can tweak without breaking logic.

## Inputs to gather

- List of object families and what varies between members
- Shared components, scripts, and child hierarchy
- Which values designers may override vs. must stay locked

## Workflow

1. **Define the base.** Put shared hierarchy, colliders, scripts, and default values in one base prefab; keep it playable on its own.
2. **Create variants per archetype.** Use Prefab Variants for each enemy/prop type instead of duplicating scenes objects.
3. **Override only differences.** Change meshes, materials, stats, and added children in the variant; leave shared fields untouched.
4. **Nest reusable parts.** Nest health bars, hitboxes, or effects as their own prefabs so one fix propagates everywhere.
5. **Name overrides clearly.** Rename variant roots and added children so the Overrides dropdown reads like a changelog.
6. **Audit overrides weekly.** Open each variant's override list, revert accidental transform/material overrides, and apply intended ones to base.
7. **Test in an empty scene.** Drop base and every variant into a test scene and verify behavior with no scene-specific wiring.

## Quality checks

- [ ] Changing the base updates all variants except deliberate overrides.
- [ ] No variant carries unexplained position, scale, or material overrides.
- [ ] Nested prefabs can be swapped without breaking references.
- [ ] Prefabs work when instantiated at runtime, not only placed in scenes.

## Pitfalls

- Editing scene instances instead of the prefab asset, creating silent drift.
- Overriding a script reference in one variant and forgetting the others.
- Deep variant chains (variant of variant of variant) nobody can reason about.
- Applying all overrides blindly and overwriting the shared base.

**Deliverable:** A prefab family map plus cleaned base/variant assets with audited overrides.
