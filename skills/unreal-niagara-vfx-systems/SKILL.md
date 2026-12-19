---
name: unreal-niagara-vfx-systems
description: Create Unreal Niagara particle systems with emitters, modules, and performance budgets.
---

# Unreal Niagara Vfx Systems

Create Unreal Niagara particle systems with emitters, modules, and performance budgets.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Effects look generic or kill frame rate
- Particles need gameplay data like velocity or health
- VFX must scale across quality settings

## Workflow
1. **Emitter structure** — One system, emitters per element (core, sparks, smoke) with shared parameters.
   Verify this step in a playable build or simulation before moving on.
2. **Modules over custom code** — Spawn, update, and render modules; scratch pad only when needed.
   Verify this step in a playable build or simulation before moving on.
3. **GPU versus CPU sim** — GPU for thousands of simple particles, CPU when gameplay must read positions.
   Verify this step in a playable build or simulation before moving on.
4. **Parameter binding** — Expose color, size, and rate to Blueprint/material parameters for gameplay-driven effects.
   Verify this step in a playable build or simulation before moving on.
5. **Collision and depth fade** — Soft particles and scene-depth fade prevent hard clipping through floors.
   Verify this step in a playable build or simulation before moving on.
6. **Scalability settings** — Effect quality tiers reduce spawn counts on low settings automatically.
   Verify this step in a playable build or simulation before moving on.
7. **Budget per effect** — Particle count, overdraw, and texture size limits agreed before art pass.
   Verify this step in a playable build or simulation before moving on.
8. **Preview in context** — Test effects in real levels and lighting, not only the Niagara editor.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Effects hold budget at worst-case counts
- [ ] Quality tiers scale spawn rates
- [ ] Gameplay can drive exposed parameters
- [ ] No hard clipping through geometry

## Pitfalls
- CPU sim for ten thousand particles
- Transparent overdraw filling the screen
- Effects tuned only in editor preview
- One giant emitter doing everything

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
