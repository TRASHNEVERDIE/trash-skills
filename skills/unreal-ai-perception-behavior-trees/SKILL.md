---
name: unreal-ai-perception-behavior-trees
description: Build Unreal enemy AI with AI Perception senses, behavior trees, blackboards, and EQS queries.
---

# Unreal AI Perception and Behavior Trees

Build Unreal enemy AI with AI Perception senses, behavior trees, blackboards, and EQS queries.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Enemies need to see, hear, investigate, and lose the player believably.
- Blueprint tick logic for AI became an unmaintainable web.
- Stealth needs sight cones, noise, and alert states.

## Inputs to gather

- Senses: sight range/angle, hearing radius, damage sense
- Alert states: idle, suspicious, combat, search, return
- Squad behavior and difficulty expectations

## Workflow

1. **Configure perception component.** Sight and hearing senses with affiliation filters so enemies ignore allies.
2. **Design blackboard keys.** Target actor, last known location, alert level, home point — typed and documented.
3. **Structure the tree by state.** Selectors for combat, investigate, patrol; services update blackboard at sane intervals.
4. **Use decorators as gates.** Cooldowns, line-of-sight checks, and distance conditions as decorators, not nested branches.
5. **Query positions with EQS.** Cover points, flank spots, and search locations via Environment Query System.
6. **Add stimulus memory.** Last known location decays; search pattern expands before returning to patrol.
7. **Debug with perception viewer.** Use AI debug tools to see senses, tree state, and blackboard live.

## Quality checks

- [ ] Enemies react to sight and noise within designed ranges only.
- [ ] Losing the player leads to search, then calm return to patrol.
- [ ] No AI ticking heavy logic every frame for distant enemies.
- [ ] Alert propagation between squad members is intentional, not telepathic.

## Pitfalls

- Checking distance to player in tick for every enemy.
- Behavior tree services running at 0 interval by default.
- Perception affiliation misconfigured so enemies attack each other.
- Blackboard keys renamed in one place, breaking the tree silently.

**Deliverable:** A perception setup, blackboard schema, and state-structured behavior tree.
