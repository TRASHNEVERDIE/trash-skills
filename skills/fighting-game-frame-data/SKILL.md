---
name: fighting-game-frame-data
description: Use startup, active, recovery, and advantage frames to design and balance fighting game moves.
---

# Fighting Game Frame Data

Use startup, active, recovery, and advantage frames to design and balance fighting game moves.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Moves feel unfair but you cannot say why
- Blockstrings and punishes need objective tuning
- You are documenting moves for players and testers

## Workflow
1. **Fix the frame rate basis** — State moves at 60fps; startup includes the first active frame convention and document it.
   Verify this step in a playable build or simulation before moving on.
2. **Classify moves by role** — Fast pokes, anti-airs, reversals, and heavy launchers get startup ranges per role.
   Verify this step in a playable build or simulation before moving on.
3. **Set advantage deliberately** — Plus on block for pressure tools, minus enough to punish for unsafe specials.
   Verify this step in a playable build or simulation before moving on.
4. **Design punish windows** — Recovery minus blockstun must leave a clear punish with a known move.
   Verify this step in a playable build or simulation before moving on.
5. **Hitstop and pushback** — Tune so combos connect at intended ranges and whiff punishes are readable.
   Verify this step in a playable build or simulation before moving on.
6. **Invulnerability windows** — Reversals get startup invuln with long recovery, so baiting them is rewarded.
   Verify this step in a playable build or simulation before moving on.
7. **Publish frame data in training mode** — Players testing advantage themselves builds trust and better feedback.
   Verify this step in a playable build or simulation before moving on.
8. **Regression-test changes** — A two-frame change can create infinites; retest combos after every tweak.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Every move has documented startup/active/recovery
- [ ] Unsafe moves have a known, executable punish
- [ ] No infinite combo from frame changes
- [ ] Training mode data matches real behavior

## Pitfalls
- Balancing by damage while ignoring advantage
- Inconsistent frame conventions between characters
- Reversals that are safe on block
- Hidden invulnerability players cannot learn

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
