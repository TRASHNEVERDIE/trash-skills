---
name: enemy-ai-state-machine-design
description: Design enemy AI state machines for patrol, alert, combat, and retreat that players can read and exploit.
---

# Enemy Ai State Machine Design

Readable AI is fun AI: players learn states, predict transitions, and feel clever. Hidden randomness feels like cheating.

## When to use

- Enemies feel dumb or omniscient, never in between
- Guards instantly know player position
- Combat AI needs variety without new animations

## Workflow

1. **Define states and transitions**
   Patrol, suspicious, alert, combat, search, retreat; each with entry, exit, and timeout conditions.

2. **Sense through channels**
   Vision cone, hearing radius, and damage events feed awareness at different rates.

3. **Telegraph state changes**
   Icons, barks, and posture shifts announce suspicion before full alert.

4. **Vary by parameters**
   Same state machine, different aggression, accuracy, and leash range per enemy type.

5. **Lose the player fairly**
   Search last known position, check nearby cover, then give up and return to patrol.

6. **Cap group intelligence**
   Limit simultaneous attackers with tokens so crowds threaten without stun-locking.

## Quality checks

- Players can describe why an enemy alerted
- Breaking line of sight enables escape and stealth kills
- Enemy types behave distinctly with shared code
- No enemy tracks through walls without a sense event

## Pitfalls

- Instant alert from a single pixel of exposure
- All enemies sharing one brain and converging perfectly
- States with no exit, leaving guards searching forever
- Difficulty raised only by accuracy and health inflation
