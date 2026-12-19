---
name: unreal-gas-ability-system
description: Implement Unreal Gameplay Ability System: abilities, effects, attributes, and tags.
---

# Unreal GAS Ability System

Implement Unreal Gameplay Ability System: abilities, effects, attributes, and tags.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Abilities, buffs, and cooldowns are hand-rolled per character
- Multiplayer prediction for abilities is needed
- Status effects interact unpredictably

## Workflow
1. **Attribute sets first** — Health, mana, stamina with clamping in PreAttributeChange, replicated properly.
   Verify this step in a playable build or simulation before moving on.
2. **Gameplay effects as data** — Instant, duration, and infinite effects with modifiers, stacking rules, and cues.
   Verify this step in a playable build or simulation before moving on.
3. **Abilities as classes** — Activation requirements, costs, cooldowns via tags, and cancel/block tag rules.
   Verify this step in a playable build or simulation before moving on.
4. **Gameplay tags taxonomy** — State, ability, cooldown, and immunity tags in a documented hierarchy.
   Verify this step in a playable build or simulation before moving on.
5. **Prediction basics** — Client predicts activation, server validates; montage prediction keys understood.
   Verify this step in a playable build or simulation before moving on.
6. **Cues for presentation** — GameplayCues drive particles and sound, keeping logic separate from visuals.
   Verify this step in a playable build or simulation before moving on.
7. **Ability tasks** — Async waits for input, target data, and montage events inside abilities.
   Verify this step in a playable build or simulation before moving on.
8. **Test in multiplayer PIE** — Two clients, latency simulation, and late joiners verify replication.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Cooldowns and costs enforced by tags/effects
- [ ] Effects stack per documented rules
- [ ] Abilities predict without rubber-banding
- [ ] Presentation separated via cues

## Pitfalls
- Hand-rolled timers beside GAS cooldowns
- Tags invented ad hoc per ability
- Attributes modified directly from Blueprints everywhere
- Testing only single-player

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
