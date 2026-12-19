---
name: game-tutorial-design
description: Design tutorials that teach through play with pacing, practice spaces, and minimal text.
---

# Game Tutorial Design

The best tutorial is invisible: safe spaces, one new idea at a time, and immediate practice. Teach only what the next five minutes need, and let players experiment without punishment.

## When to use

- Onboarding new players to controls and core mechanics.
- Fixing tutorials players skip, fail, or find patronising.
- Teaching complex systems (crafting, builds, strategy) gradually.
- Designing contextual hints, practice modes, and accessibility options.

## Workflow

1. **List required knowledge** — Write what players must know in minute 1, minute 10, and hour 2; teach in that order only.
   - Everything else waits until it is relevant.

2. **Teach one verb at a time** — Introduce move, then jump, then interact, each with a safe task that requires it.
   - Combine verbs only after each is comfortable.

3. **Show, do not tell** — Use level layout, lighting, animation, and ghost prompts instead of paragraphs of text.
   - If text is needed, keep it under one line per prompt.

4. **Make failure safe** — Tutorial hazards respawn instantly without resource loss or score penalty.
   - Fear blocks experimentation and learning.

5. **Prompt contextually** — Show the input icon when the situation occurs, fade it after successful use a few times.
   - Prompts must match the player's actual device and remapping.

6. **Let players skip and revisit** — Skip button, practice arena, and a help/codex screen for returning players.
   - Experienced players resent forced slow tutorials.

7. **Check comprehension by play** — Observe new players without helping; note stalls longer than about 20 seconds and fix the teaching, not the player.
   - Ask afterwards what they think each system does.

8. **Add accessibility from start** — Remappable controls, hold-vs-toggle options, subtitle size, colour-blind cues, and difficulty assists.
   - The tutorial should teach these options exist.

## Quality checks

- [ ] A new player reaches core gameplay within minutes without external help.
- [ ] Each mechanic is practised safely before it is tested under pressure.
- [ ] Prompts match input device and disappear once learned.
- [ ] Skipping and revisiting help are both easy.
- [ ] Playtest stalls point to specific fixes, not general confusion.

## Pitfalls

- **Front-loading everything**: Teaching hour-2 systems in minute 1 guarantees forgetting.
- **Text walls**: Long boxes are skipped; constrain the level to teach instead.
- **Punishing tutorial failure**: Death penalties during learning create anxiety and quitting.
- **Wrong button prompts**: Keyboard icons for gamepad players destroy trust; detect device.
- **No practice space**: One forced success is not mastery; allow repetition.
