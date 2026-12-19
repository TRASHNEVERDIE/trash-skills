---
name: fps-weapon-recoil-spread-tuning
description: Tune FPS weapon recoil, spread, and damage falloff so each gun has a range and skill ceiling.
---

# Fps Weapon Recoil Spread Tuning

Gun feel is patterns players learn. Recoil should be controllable, spread should reward stance and range, and falloff should enforce roles.

## When to use

- All rifles feel identical in playtests
- Spraying beats aimed fire at every range
- Shotguns or SMGs dominate outside their intended range

## Workflow

1. **Define each weapon's range band**
   SMG close, rifle mid, marksman long; damage falloff curves enforce the band more than raw damage.

2. **Make recoil a learnable pattern**
   Consistent vertical climb with slight horizontal drift players can pull against; random recoil feels unfair.

3. **Tie spread to movement state**
   Standing and crouching tighten spread, sprinting and jumping bloom it, rewarding positioning.

4. **Set time-to-kill targets**
   Pick TTK per class first, then derive damage and fire rate; check against health and armor values.

5. **Add handling trade-offs**
   Aim-down-sights time, reload length, and movement speed differentiate guns as much as damage.

6. **Test at three ranges**
   Duel bots or targets at 5, 20, and 50 metres and confirm the intended winner at each range.

## Quality checks

- Each weapon wins inside its band and loses outside it
- Skilled players visibly control recoil better than beginners
- Hip-fire is viable close, aimed fire wins at range
- No weapon is best at every distance

## Pitfalls

- Random recoil that cannot be learned or countered
- Damage falloff so weak snipers lose to SMGs at range
- Identical handling stats across the whole arsenal
- Balancing by damage alone while ignoring reload and mobility
