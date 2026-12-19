---
name: fps-weapon-feel-tuning
description: Tune FPS weapon handling: recoil, spread, ADS, time-to-kill, and feedback.
---

# FPS Weapon Feel Tuning

Tune FPS weapon handling: recoil, spread, ADS, time-to-kill, and feedback.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Guns feel like toys or laser pointers
- Time-to-kill makes fights feel instant or spongy
- Weapons lack distinct identities

## Workflow
1. **Define TTK bands** — Close, mid, and long range targets per weapon class, counting shots and fire rate.
   Verify this step in a playable build or simulation before moving on.
2. **Recoil as pattern plus randomness** — Learnable vertical climb with small horizontal noise; recovery speed matters.
   Verify this step in a playable build or simulation before moving on.
3. **Spread and bloom** — Hip-fire accuracy decays while firing and moving; ADS trades speed for precision.
   Verify this step in a playable build or simulation before moving on.
4. **Handling times** — ADS time, sprint-out time, reload, and swap speed differentiate aggressive from methodical guns.
   Verify this step in a playable build or simulation before moving on.
5. **Feedback stack** — Muzzle flash, tracer, hitmarker, hit sound, damage direction, and kill confirmation.
   Verify this step in a playable build or simulation before moving on.
6. **Movement interplay** — Accuracy penalties while jumping/sliding, and strafe speed while ADS, shape gunfights.
   Verify this step in a playable build or simulation before moving on.
7. **Range falloff** — Damage drop-off curves enforce each weapon's intended engagement distance.
   Verify this step in a playable build or simulation before moving on.
8. **Attachment trade-offs** — Every attachment improves one axis and costs another; no strict upgrades.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Each weapon wins at its intended range
- [ ] Recoil is learnable but not fully negated
- [ ] Hit feedback confirms every landed shot
- [ ] Attachments are trade-offs, not upgrades

## Pitfalls
- Random spread deciding duels at close range
- TTK so low first sight always wins
- Identical handling across weapon classes
- Screen shake that hides the target

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
