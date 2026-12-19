---
name: dynamic-difficulty-scaling-design
description: Design adaptive difficulty that adjusts challenge based on player performance without feeling rigged.
---

# Dynamic Difficulty Scaling Design

Design adaptive difficulty that adjusts challenge based on player performance without feeling rigged.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Players hit walls or breeze through with no tension.
- Rubber-banding feels obvious and unfair.
- Difficulty options alone do not fit skill variance.

## Inputs to gather

- Performance signals: deaths, accuracy, time, resource use
- What may adapt: enemy count, damage, hints, resources
- What must never adapt: story outcomes, achievements fairness

## Workflow

1. **Pick honest signals.** Use deaths per encounter and resource depletion, not hidden aim manipulation.
2. **Adapt in small steps.** Adjust spawn counts or enemy aggression gradually between encounters, not mid-fight.
3. **Bound the range.** Adaptation stays within a band around chosen difficulty; expert players still feel mastery.
4. **Prefer assistance over weakening.** Extra hints, checkpoints, or resources before reducing enemy stats.
5. **Make it opt-out-able.** Settings toggle with plain-language explanation.
6. **Log adaptation events.** Telemetry shows when and why difficulty shifted for tuning.
7. **Playtest both extremes.** Struggling and expert players both report fair challenge.

## Quality checks

- [ ] Struggling players progress without grinding.
- [ ] Expert players are not punished for playing well.
- [ ] Adaptation is invisible in moment-to-moment play.
- [ ] Turning it off returns to fixed difficulty cleanly.

## Pitfalls

- Enemies visibly missing on purpose after player deaths.
- Scaling enemy health with player level making upgrades pointless.
- Adapting based on one bad fight.
- Hiding adaptation that affects competitive fairness.

**Deliverable:** An adaptation spec with signals, bounds, and opt-out behavior.
