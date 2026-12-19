---
name: level-design-basics
description: Design game levels with pacing, landmarks, and teaching through play instead of text tutorials.
---

# Level Design Basics

A good level teaches, tests, and twists one idea at a time. Players should always know
roughly where to go, feel progress through landmarks, and learn mechanics by doing them
safely before doing them under pressure.

## When to use

- A platformer, puzzle, or adventure level needs structure.
- Players get lost, bored, or stuck in playtests.
- A new mechanic must be taught without long text boxes.
- Levels feel like random rooms instead of a journey.
- Difficulty spikes cause players to quit early.

## Setup and inputs

- Greybox tools: simple blocks in your engine or on paper.
- One core mechanic or idea per level section.
- Landmark plan: what visible goal pulls players forward?
- Playtesters who have never seen the level before.
- Notes template for where players hesitated or died.

## Workflow

1. **Define the level's one idea.** Name it in a sentence: double-jump over gaps, push crates onto switches. Everything serves that idea.
2. **Greybox the layout.** Block paths, platforms, and rooms with plain shapes; test movement before any art is added.
3. **Teach safely first.** Introduce the mechanic where failure is cheap, then add risk, then combine with earlier skills.
4. **Use landmarks and sightlines.** A tower, glowing door, or unique tree orients players; frame the goal in view at decision points.
5. **Pace intensity.** Alternate challenge and rest: hard jump sequence, calm vista, puzzle, then a short combat or chase.
6. **Reward exploration.** Optional paths hide collectibles or shortcuts, teaching players that curiosity pays.
7. **Place checkpoints fairly.** Before hard sections, not after; respect player time and frustration limits.
8. **Playtest silently.** Watch without helping, note every hesitation and wrong turn, then fix the level, not the player.

## Worked example

A first double-jump level: safe gap teaching the jump, slightly wider gap with a
collectible arc showing the path, then a tower climb mixing double-jumps with moving
platforms.

## Quality checks

- [ ] Players finish without verbal guidance from the designer.
- [ ] New mechanic is taught safely before it is tested.
- [ ] Landmarks keep orientation clear at junctions.
- [ ] Challenge and rest sections alternate deliberately.
- [ ] Deaths feel fair and checkpoints respect player time.
- [ ] Optional paths reward curiosity without blocking progress.

## Pitfalls

- Decorating before greybox movement feels good.
- Teaching three mechanics in one room.
- Long empty corridors with nothing to do or see.
- Difficulty spikes with no practice space before them.
- Hidden required paths with no visual language.
- Explaining the level to playtesters instead of fixing it.

## Practice drill

Greybox a 3-minute level teaching one mechanic in three beats: safe try, risky test,
creative twist. Playtest on a friend and change one thing based on where they hesitated.
