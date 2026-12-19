---
name: platformer-movement-tuning
description: Tune run, jump, fall, and landing so a 2D or 3D platformer character feels responsive and precise.
---

# Platformer Movement Tuning

Tune run, jump, fall, and landing so a 2D or 3D platformer character feels responsive and precise.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Jumps feel floaty, heavy, or unpredictable
- Players miss platforms they expected to reach
- You are setting jump height, air control, and gravity values

## Workflow
1. **Measure in tiles or meters** — Specify jump height, jump distance at full run, and time to apex before touching physics.
   Verify this step in a playable build or simulation before moving on.
2. **Use asymmetric gravity** — Rise gravity lower than fall gravity, with a fall-speed cap, for a snappy arc.
   Verify this step in a playable build or simulation before moving on.
3. **Add jump buffering and coyote time** — Accept jump input slightly before landing and briefly after leaving a ledge.
   Verify this step in a playable build or simulation before moving on.
4. **Variable jump height** — Releasing jump early cuts upward velocity, enabling short hops.
   Verify this step in a playable build or simulation before moving on.
5. **Tune acceleration separately** — Fast ground acceleration, slightly lower air acceleration, and strong turn-around friction.
   Verify this step in a playable build or simulation before moving on.
6. **Design around the moveset** — Gap widths and ledge heights derive from measured jump distance with a safety margin.
   Verify this step in a playable build or simulation before moving on.
7. **Add landing feedback** — Small squash, dust, and sound scaled by fall speed, without locking input.
   Verify this step in a playable build or simulation before moving on.
8. **Record reference runs** — Capture a skilled route and verify intended shortcuts are possible but not trivial.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Full-run jump clears designed gaps with margin
- [ ] Short hop and full jump are both reliable
- [ ] Buffered and coyote jumps trigger consistently
- [ ] Character stops and turns without ice-skating

## Pitfalls
- Tuning by feel alone with no measured jump metrics
- Levels built before movement is locked
- Input lock during landing animations
- Coyote time so long players jump from mid-air visibly

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
