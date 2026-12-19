---
name: combat-impact-feedback
description: Design hitstop, screenshake, knockback, and sound so combat impacts feel powerful and readable.
---

# Combat Impact Feedback

Design hitstop, screenshake, knockback, and sound so combat impacts feel powerful and readable.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Hits feel weak despite good damage numbers
- Effects obscure gameplay
- Every hit uses the same feedback

## Workflow
1. **Hitstop scaled by weight** — Brief freeze frames on heavy hits, none on light jabs; freeze attacker and victim together.
   Verify this step in a playable build or simulation before moving on.
2. **Screenshake with direction** — Small directional shake on impact, larger on player damage, with accessibility toggle.
   Verify this step in a playable build or simulation before moving on.
3. **Knockback and hitstun** — Enemies react proportionally; player hitstun is short and always escapable by design.
   Verify this step in a playable build or simulation before moving on.
4. **Sound layers** — Impact transient, body thud, and weapon whoosh pitched by hit strength.
   Verify this step in a playable build or simulation before moving on.
5. **Particles and decals** — Directional sparks or splashes confirm hit location without covering the enemy.
   Verify this step in a playable build or simulation before moving on.
6. **Damage numbers optional** — Style, size by crit, and toggle; numbers never replace animation feedback.
   Verify this step in a playable build or simulation before moving on.
7. **Kill confirmation** — Distinct sound, slow-motion beat, or effect so players know to move on.
   Verify this step in a playable build or simulation before moving on.
8. **Performance cap** — Pool particles and limit simultaneous shakes so big fights stay readable.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Heavy and light hits feel different
- [ ] Player always knows when they are hit
- [ ] Effects never hide enemy telegraphs
- [ ] Shake and flash can be reduced in settings

## Pitfalls
- Maximum shake on every hit
- Hitstop that breaks combo timing
- Feedback identical for crits and grazes
- Particles covering the whole screen

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
