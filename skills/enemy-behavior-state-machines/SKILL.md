---
name: enemy-behavior-state-machines
description: Implement enemy AI as clear state machines: patrol, alert, chase, attack, flee, and recover.
---

# Enemy Behavior State Machines

Implement enemy AI as clear state machines: patrol, alert, chase, attack, flee, and recover.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Enemy behavior is spaghetti if-statements
- Enemies get stuck between behaviors
- Designers cannot tune AI without code changes

## Workflow
1. **List states and transitions** — Patrol, investigate, chase, attack, stagger, flee, dead; draw the diagram first.
   Verify this step in a playable build or simulation before moving on.
2. **Transition conditions as data** — Sight range, lose-sight timer, health threshold, and cooldowns exposed for tuning.
   Verify this step in a playable build or simulation before moving on.
3. **Enter/exit actions** — Each state sets speed, animation, and senses on entry and cleans up on exit.
   Verify this step in a playable build or simulation before moving on.
4. **Perception separate from behavior** — Senses write facts (sees player, last known position); states decide actions.
   Verify this step in a playable build or simulation before moving on.
5. **Attack tokens** — Limit simultaneous attackers in group fights so players are not overwhelmed unfairly.
   Verify this step in a playable build or simulation before moving on.
6. **Stuck recovery** — If a state makes no progress for a timeout, fall back to patrol or repath.
   Verify this step in a playable build or simulation before moving on.
7. **Debug overlay** — Show current state, target, and perception values above enemies in dev builds.
   Verify this step in a playable build or simulation before moving on.
8. **Test transitions** — Force each transition (blind, deaf, low health) and verify no state is unreachable or inescapable.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] State diagram matches implemented behavior
- [ ] Designers tune ranges and timers without code
- [ ] No enemy stuck in a state forever
- [ ] Group attacks are capped fairly

## Pitfalls
- Behavior buried in nested conditionals
- Perception and decisions tangled together
- All enemies attacking at once
- No debug view for AI state

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
