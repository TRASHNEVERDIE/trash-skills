---
name: stealth-light-shadow-visibility
description: Design stealth visibility from light, posture, and movement so players can read how hidden they are.
---

# Stealth Light Shadow Visibility

Stealth fairness is information: players must know why they were seen. Light levels, stance, and speed feed one readable meter.

## When to use

- Guards spot players through darkness unfairly
- Players cannot tell if they are hidden
- Stealth feels binary instead of gradual

## Workflow

1. **Sample light at the player**
   Measure illumination at torso height; shadow, dim, and lit bands map to detection ranges.

2. **Multiply by posture and speed**
   Crouching and slow movement shrink detection; sprinting in light is visible far away.

3. **Show a visibility meter**
   Gem, eye icon, or silhouette shading updates continuously, not only when spotted.

4. **Stage guard awareness**
   Suspicious, searching, and alert states with icons and barks give players time to react.

5. **Design shadow routes**
   Levels offer dark paths with riskier shortcuts through light, rewarding observation.

6. **Tune detection time by distance**
   Close guards react fast, distant ones slowly, so brief exposure is survivable.

## Quality checks

- Players predict spotting before it happens
- Dark routes exist but are slower or riskier
- Awareness states give fair escape windows
- Meter matches guard behavior in tests

## Pitfalls

- Binary hidden-or-seen with no warning
- Light meter reading the floor while guards see the head
- Guards with identical vision in darkness and daylight
- Stealth mandatory in levels with no shadow cover
