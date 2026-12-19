---
name: procedural-quest-generation
description: Generate quests from templates, world state, and NPC needs without repetitive fetch filler.
---

# Procedural Quest Generation

Generate quests from templates, world state, and NPC needs without repetitive fetch filler.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Side quests repeat the same fetch task
- Generated quests contradict world state
- Rewards do not match effort

## Workflow
1. **Template families with slots** — Escort, clear, deliver, investigate, defend; slots fill from world entities.
   Verify this step in a playable build or simulation before moving on.
2. **Ground in world state** — Quest targets exist, are reachable, and are not already dead or quest-locked.
   Verify this step in a playable build or simulation before moving on.
3. **Motivation lines** — NPC need, faction goal, or event consequence explains why this quest exists now.
   Verify this step in a playable build or simulation before moving on.
4. **Reward by effort** — Distance, danger, and steps price the reward in currency, items, or reputation.
   Verify this step in a playable build or simulation before moving on.
5. **Twists with probability** — Ambush, betrayal, or shortcut variants keep templates fresh.
   Verify this step in a playable build or simulation before moving on.
6. **Chain generation** — Completing a quest can spawn a follow-up from its outcome.
   Verify this step in a playable build or simulation before moving on.
7. **Cooldowns per template and giver** — Prevent the same quest from the same NPC twice in a row.
   Verify this step in a playable build or simulation before moving on.
8. **Failure states** — Timed or escort quests can fail gracefully with reputation effects, not soft-locks.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Quests reference real, reachable world state
- [ ] Rewards scale with distance and danger
- [ ] Templates rotate without immediate repeats
- [ ] Failure never soft-locks progress

## Pitfalls
- Fetch ten identical items forever
- Quest target already dead
- Rewards unrelated to effort
- Generated text with broken grammar slots

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
