---
name: npc-schedule-simulation
description: Give NPCs daily schedules, needs, and reactions so towns feel alive.
---

# NPC Schedule Simulation

Give NPCs daily schedules, needs, and reactions so towns feel alive.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- NPCs stand in one spot forever
- Towns feel empty at night or during events
- Quests break when NPCs move

## Workflow
1. **Schedule tables by hour** — Work, meals, leisure, sleep, with weekday and festival variants.
   Verify this step in a playable build or simulation before moving on.
2. **Pathing between anchors** — NPCs walk to locations; teleport only when far off-screen and unobserved.
   Verify this step in a playable build or simulation before moving on.
3. **Needs as modifiers** — Hunger, energy, and social values shift dialogue and shop availability.
   Verify this step in a playable build or simulation before moving on.
4. **Reactions to world state** — Rain sends NPCs indoors, danger makes them flee, player reputation changes greetings.
   Verify this step in a playable build or simulation before moving on.
5. **Quest safety** — Quest-critical NPCs have fallback locations and markers that track them.
   Verify this step in a playable build or simulation before moving on.
6. **Performance tiers** — Full simulation near player, schedule-only updates far away, frozen when unloaded.
   Verify this step in a playable build or simulation before moving on.
7. **Ambient barks** — Context lines by time, weather, and recent events, with cooldowns against repetition.
   Verify this step in a playable build or simulation before moving on.
8. **Save the clock state** — Schedules resume correctly after save/load and time skips.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] NPCs follow believable daily routines
- [ ] Quest givers are always findable
- [ ] Far NPCs cost almost no performance
- [ ] Weather and events change behavior

## Pitfalls
- Simulating every NPC every frame
- Schedules that walk NPCs through walls
- Shops open while owner sleeps elsewhere
- Barks repeating every ten seconds

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
