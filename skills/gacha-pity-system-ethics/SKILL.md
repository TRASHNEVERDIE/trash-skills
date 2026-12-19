---
name: gacha-pity-system-ethics
description: Design gacha rates, pity, and banners transparently and ethically.
---

# Gacha Pity System Ethics

Design gacha rates, pity, and banners transparently and ethically.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Players feel tricked by rates or banners
- Spending pressure harms trust or breaks rules
- You must disclose odds and guarantees clearly

## Workflow
1. **Publish exact rates** — Per-rarity and per-featured-item odds shown in-game before any purchase.
   Verify this step in a playable build or simulation before moving on.
2. **Hard pity guarantee** — A featured item within a stated number of pulls, with counter visible to the player.
   Verify this step in a playable build or simulation before moving on.
3. **Soft pity disclosed** — If rates rise near pity, state where and by how much.
   Verify this step in a playable build or simulation before moving on.
4. **No paid-only power creep** — Free players can earn pulls at a pace that reaches pity on a chosen banner.
   Verify this step in a playable build or simulation before moving on.
5. **Duplicate handling** — Duplicates convert to meaningful currency or upgrades, never dead pulls.
   Verify this step in a playable build or simulation before moving on.
6. **Banner honesty** — No limited items marketed as exclusive then rerun immediately; announce rerun policy.
   Verify this step in a playable build or simulation before moving on.
7. **Spending safeguards** — Purchase confirmations, monthly spend summary, and respect for platform age rules.
   Verify this step in a playable build or simulation before moving on.
8. **Simulate worst case** — Cost to guarantee must be a number the team can defend publicly.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Rates and pity are visible before spending
- [ ] Worst-case cost is known and defensible
- [ ] Free players can reach pity by saving
- [ ] Duplicates always have value

## Pitfalls
- Hidden rate changes during a banner
- Pity that resets without warning
- Fear-of-missing-out timers on power items
- Targeting spending prompts at losing streaks

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
