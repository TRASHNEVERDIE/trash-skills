---
name: rpg-status-effects-design
description: Design poison, stun, buff, and debuff systems with clear rules for stacking, duration, and cleansing.
---

# RPG Status Effects Design

Design poison, stun, buff, and debuff systems with clear rules for stacking, duration, and cleansing.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Combat needs effects beyond direct damage
- Players cannot tell why an effect did or did not apply
- Bosses need resistance without total immunity

## Workflow
1. **Catalog effects by role** — Damage over time, control, stat modifiers, marks, shields, and cleanses each get one job.
   Verify this step in a playable build or simulation before moving on.
2. **Define stacking rules per effect** — Refresh, stack intensity, stack duration, or independent instances; document it in tooltips.
   Verify this step in a playable build or simulation before moving on.
3. **Separate application chance from resistance** — Show hit chance, then resistance as duration reduction for bosses.
   Verify this step in a playable build or simulation before moving on.
4. **Tick on a fixed clock** — Apply DoT ticks on server/turn ticks, not frame rate, and round displayed numbers consistently.
   Verify this step in a playable build or simulation before moving on.
5. **Design counterplay** — Every strong effect has a cleanse, immunity window, positioning answer, or diminishing returns.
   Verify this step in a playable build or simulation before moving on.
6. **Make state readable** — Icons with remaining duration, color plus shape coding, and a distinct sound per effect family.
   Verify this step in a playable build or simulation before moving on.
7. **Order resolution** — Decide whether shields absorb DoT, whether stun interrupts channels, and when expiry happens.
   Verify this step in a playable build or simulation before moving on.
8. **Test degenerate combos** — Perma-stun, infinite poison stacking, and buff loops must fail by design.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Tooltips state stacking, duration, and cleanse rules
- [ ] Bosses resist control but still feel effects
- [ ] No permanent lockout of a player or boss
- [ ] Effect icons readable without relying on color alone

## Pitfalls
- Total boss immunity that deletes a player's build
- Silent stacking rules discovered only by wiki
- DoT that scales with frame rate
- Too many similar debuffs with different names

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
