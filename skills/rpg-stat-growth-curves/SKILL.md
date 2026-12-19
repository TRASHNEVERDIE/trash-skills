---
name: rpg-stat-growth-curves
description: Design level, stat, and experience curves that keep RPG progression satisfying from level 1 to cap.
---

# RPG Stat Growth Curves

Design level, stat, and experience curves that keep RPG progression satisfying from level 1 to cap.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Characters feel weak, overpowered, or grindy at some levels
- You need XP, HP, damage, and enemy scaling that agree
- Multiple classes must stay viable across the whole game

## Workflow
1. **Pick the fantasy per level band** — Early levels grant frequent unlocks, mid levels grant build choices, late levels grant mastery.
   Verify this step in a playable build or simulation before moving on.
2. **Choose curve shapes** — Use linear for HP, gentle exponential for XP-to-next, and diminishing returns for crit and evasion.
   Verify this step in a playable build or simulation before moving on.
3. **Model time-to-level** — Estimate kills or quests per level and target minutes, not just raw XP numbers.
   Verify this step in a playable build or simulation before moving on.
4. **Scale enemies from player power** — Derive enemy HP from expected player DPS and desired time-to-kill, then add variance.
   Verify this step in a playable build or simulation before moving on.
5. **Simulate builds** — Spreadsheet a glass cannon, a tank, and a hybrid at levels 1, 10, 25, and cap; compare clear times.
   Verify this step in a playable build or simulation before moving on.
6. **Add catch-up and caps** — Soft-cap secondary stats, floor accuracy, and give under-leveled party members bonus XP.
   Verify this step in a playable build or simulation before moving on.
7. **Tune breakpoints** — Ensure a new weapon or spell visibly changes hits-to-kill on common enemies.
   Verify this step in a playable build or simulation before moving on.
8. **Playtest the troughs** — Check levels just before a major unlock, where motivation usually dips.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Time-to-level matches target minutes at each band
- [ ] No class is strictly worse at every checkpoint
- [ ] Hits-to-kill improves visibly after upgrades
- [ ] Grinding is optional, never required for story progress

## Pitfalls
- Exponential everything, making early gear instantly worthless
- Balancing only at max level
- Hidden stat caps players discover by wasting points
- Enemy scaling that exactly cancels player growth

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
