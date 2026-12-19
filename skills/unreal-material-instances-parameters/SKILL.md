---
name: unreal-material-instances-parameters
description: Build Unreal master materials and material instances with scalar/vector/texture parameters for fast art iteration.
---

# Unreal Material Instances Parameters

Build Unreal master materials and material instances with scalar/vector/texture parameters for fast art iteration.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Artists duplicate materials for every color or roughness tweak.
- Shader compile times explode from dozens of unique materials.
- Levels need per-instance variation without new materials.

## Inputs to gather

- Surface types: rock, metal, cloth, emissive, glass
- Parameters artists need per instance
- Texture budgets and channel packing rules

## Workflow

1. **Author few master materials.** One master per surface family with switches for optional features.
2. **Expose parameters with groups.** Scalar/vector/texture parameters named and grouped for the instance editor.
3. **Use static switches sparingly.** Each switch doubles shader permutations; prefer parameters where possible.
4. **Pack textures.** ORM channel packing (occlusion/roughness/metallic) cuts samples and memory.
5. **Create instance libraries.** Preset instances per biome/faction so levels pick, not invent, variations.
6. **Use material parameter collections.** Global values like wetness, snow, or time-of-day driven from one collection asset.
7. **Audit permutation count.** Check shader compile stats after adding features; prune unused switches.

## Quality checks

- [ ] Color/variant changes need no shader recompilation.
- [ ] Artists can create a variant in under a minute from a preset.
- [ ] Texture memory per material family is known and budgeted.
- [ ] Global weather/time parameters update all materials at once.

## Pitfalls

- A unique material per prop with baked-in constants.
- Static switches for things a scalar parameter could do.
- Unpacked textures tripling memory for no visual gain.
- Parameter names like Param1 that nobody understands later.

**Deliverable:** Master materials, grouped parameters, and a preset instance library.
