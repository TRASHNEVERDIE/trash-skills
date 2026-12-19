---
name: stealth-detection-systems
description: Design vision cones, hearing, suspicion meters, and alert states for stealth gameplay.
---

# Stealth Detection Systems

Design vision cones, hearing, suspicion meters, and alert states for stealth gameplay.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Guards spot players instantly or never
- Stealth feels binary instead of tense
- Lighting, noise, and disguises need one coherent model

## Workflow
1. **Model senses separately** — Vision (cone, range, light), hearing (noise radius by surface and speed), and proximity touch.
   Verify this step in a playable build or simulation before moving on.
2. **Suspicion builds over time** — Fill rate scales with distance, exposure, and whether the player is crouched or lit.
   Verify this step in a playable build or simulation before moving on.
3. **Alert states with memory** — Unaware, suspicious, searching, combat; each has entry, exit, and decay timers.
   Verify this step in a playable build or simulation before moving on.
4. **Last-known-position search** — Guards investigate where they saw or heard something, then patrol a search pattern.
   Verify this step in a playable build or simulation before moving on.
5. **Readable feedback** — Directional indicators, eye icons filling, and audio stingers communicate detection fairly.
   Verify this step in a playable build or simulation before moving on.
6. **Counterplay tools** — Distractions, darkness, disguises, and verticality each defeat a specific sense.
   Verify this step in a playable build or simulation before moving on.
7. **Group communication** — A guard who sees you alerts nearby allies after a shout delay, enabling interruption.
   Verify this step in a playable build or simulation before moving on.
8. **Tune for fairness** — Test detection at corridor corners and doorways, the classic unfair-spot locations.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Detection is gradual and communicated
- [ ] Breaking line of sight enables escape and search
- [ ] Each tool counters a named sense
- [ ] No instant full alert from a distant glimpse

## Pitfalls
- Binary spotted/not-spotted with no warning
- Guards with 360-degree vision through walls
- Search that beelines to the player's real position
- Noise systems that ignore surface and speed

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
