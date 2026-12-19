---
name: companion-ai-follow-behavior
description: Design companion AI that follows, helps in combat, and never blocks doors or steals the player's moments.
---

# Companion Ai Follow Behavior

A good companion is invisible when not needed and clutch when needed. Pathing, positioning, and restraint make or break them.

## When to use

- Companion blocks doorways and narrow paths
- AI partner steals kills or triggers traps
- Companion gets stuck and teleports visibly

## Workflow

1. **Follow at an offset, not a leash**
   Target position behind and beside the player, with speed matching and catch-up sprint.

2. **Yield in tight spaces**
   Companion steps aside when the player moves toward them; never stands in door frames.

3. **Teleport only when unseen**
   If far behind or stuck, reposition off-screen or during transitions, never in view.

4. **Assist without stealing**
   Companion damage supports and sets up; finishing blows and puzzle solutions stay the player's.

5. **React to context**
   Barks and gestures for discoveries, danger, and idle moments, with cooldowns against repetition.

6. **Stay out of stealth math**
   Companion visibility does not alert guards, or stealth sections become escort frustration.

## Quality checks

- Companion never blocks a doorway in playtests
- Players feel helped, not carried or hindered
- Stuck recovery happens invisibly
- Barks add character without repeating every minute

## Pitfalls

- Companion triggering pressure plates and alarms
- Pathing through hazards the player carefully avoided
- Kill-stealing that denies player rewards
- Constant chatter with no cooldown or variety
