---
name: soulslike-stamina-combat-tuning
description: Tune soulslike stamina, poise, and recovery frames so combat feels deliberate and fair.
---

# Soulslike Stamina Combat Tuning

Weighty combat comes from commitment: every swing costs stamina and time. Numbers must punish spam without making players afraid to act.

## When to use

- Players spam light attacks or roll endlessly
- Bosses feel unfair rather than challenging
- Heavy weapons feel worse than fast ones

## Workflow

1. **Price every action in stamina**
   Attacks, rolls, blocks, and sprints draw one pool; a full combo should nearly empty it.

2. **Set recovery frames honestly**
   Startup, active, and recovery frames per weapon class; heavy weapons trade speed for poise damage.

3. **Make poise readable**
   Enemies stagger after clear thresholds with visible flinches, not hidden counters that feel random.

4. **Reward stamina management**
   Faster regen when not blocking, slower while shield is up, teaching players to lower guard between exchanges.

5. **Tune boss windows**
   Boss combos end with a punish window long enough for one heavy or two light attacks, not a full combo.

6. **Playtest greedy play**
   If mashing wins, raise costs; if optimal play is waiting, shorten boss recovery or add openings.

## Quality checks

- Spam rolling empties stamina and gets punished
- Each weapon class has a distinct rhythm and role
- Boss deaths teach a lesson players can name
- Blocking is viable but never the only strategy

## Pitfalls

- Stamina costs so high players only ever poke once
- Enemy attacks tracking through rolls with no counterplay
- Poise values that make heavy weapons strictly worse
- Recovery frames hidden by animation blending that lies about timing
