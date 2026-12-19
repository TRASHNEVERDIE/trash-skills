---
name: dialogue-bark-system-design
description: Design dialogue barks for NPCs and companions with triggers, cooldowns, and variation that avoid repetition.
---

# Dialogue Bark System Design

Barks are the game's ambient voice. Trigger discipline and enough variants keep them charming instead of grating.

## When to use

- NPC lines repeat every few seconds
- Combat callouts are missing or misleading
- Barks play over important dialogue

## Workflow

1. **Trigger on events, not timers**
   Spotting enemies, low health, discoveries, and idle in new areas; pure timers feel random.

2. **Cooldown per category**
   Global and per-speaker cooldowns, longer for jokes, shorter for critical callouts.

3. **Write variants in threes**
   At least three lines per trigger, weighted so the best line is not the most common.

4. **Prioritize information**
   Danger callouts interrupt flavor; story dialogue suppresses barks entirely.

5. **Localize and subtitle**
   Barks get subtitles with speaker names; text length checked for UI space.

6. **Track heard lines**
   Save which barks played so rare lines surface and common ones retire.

## Quality checks

- No bark repeats within a short window
- Critical callouts are accurate and timely
- Flavor lines never talk over story scenes
- Players quote favorite barks instead of muting them

## Pitfalls

- One line per trigger repeated all game
- Barks announcing enemies that are already dead
- Every NPC in a crowd barking simultaneously
- Volume mixing that buries barks under combat noise
