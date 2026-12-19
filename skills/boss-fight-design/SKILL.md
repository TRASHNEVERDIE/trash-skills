---
name: boss-fight-design
description: Design memorable boss fights with phases, telegraphs, arenas, and fair difficulty curves.
---

# Boss Fight Design

A boss is an exam on skills the game already taught, with one new twist. Design attacks as readable patterns with safe responses, then escalate by combining them.

## When to use

- Creating a boss encounter for an action, platformer, or RPG game.
- Fixing a boss that feels unfair, spongy, or repetitive.
- Planning phases, arena hazards, adds, and enrage timers.
- Tuning boss health, damage, and retry flow.

## Workflow

1. **State the exam** — List skills tested (dodging, positioning, resource management) and the one new twist this boss adds.
   - Do not introduce brand-new mechanics only in the boss.

2. **Design the arena** — Size, cover, hazards, and camera framing that support every attack; mark boundaries clearly.
   - Test the largest attack for guaranteed safe space.

3. **Build an attack roster** — 4-6 attacks with range, telegraph, active frames, recovery, and the intended player response for each.
   - Recovery windows are the player's damage opportunities.

4. **Sequence phases** — Phase changes at health thresholds add or combine attacks, change arena, or alter tempo; signal transitions clearly.
   - Avoid long invulnerable cutscenes mid-fight.

5. **Pace intensity** — Alternate pressure and breathing room; avoid back-to-back undodgeable combinations.
   - Graph intensity over expected fight duration.

6. **Tune numbers** — Set health from expected player DPS and target duration (often 3-6 minutes), damage so mistakes are survivable early.
   - One-shot attacks need exceptional telegraphing.

7. **Make retry fast** — Checkpoint before the arena, skippable intro, restored resources, and no long runback.
   - Frustration should come from the fight, not the commute.

8. **Playtest for fairness** — Watch deaths: each should be attributable to a readable mistake; adjust telegraphs before nerfing damage.
   - Test with the weakest intended build, not only optimal.

## Quality checks

- [ ] Every attack has a visible/audible telegraph and a safe response.
- [ ] Fight duration matches target with a typical player build.
- [ ] Phase transitions are clear and do not waste player resources unfairly.
- [ ] Retry loop is under about 30 seconds from death to fighting.
- [ ] Players improve visibly across attempts.

## Pitfalls

- **Health sponge**: Huge HP with few attacks is endurance, not challenge.
- **Undodgeable combos**: Overlapping attacks with no safe space feel rigged; sequence deliberately.
- **Camera betrayal**: Boss leaving frame or camera clipping walls causes unfair hits.
- **Add overload**: Summoned minions should add decisions, not bury the boss fight.
- **Long runbacks**: Punishing retries teaches players to quit, not to learn.
