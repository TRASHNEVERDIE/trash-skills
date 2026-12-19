---
name: roblox-obby-design
description: Design obstacle course stages, checkpoints, and a fair difficulty curve for your own Roblox obby.
---

# Roblox Obby Design

## When to use

- You are building an obby or adding stages to an existing one.
- Players quit at the same stage repeatedly.
- Stages feel random: easy, impossible, easy again.
- Mobile players struggle where PC players breeze through.

## Difficulty curve

- Teach one mechanic safely, test it, then combine it with others.
- Difficulty rises in waves with rest stages between hard sections.
- The first ten stages decide whether players stay; make them welcoming.
- A hard stage should be hard because of skill, not camera or lag.

## Workflow

1. List your mechanics: jumps, moving platforms, kill bricks, timers, gravity zones.
2. Order stages so each mechanic is introduced alone before combinations.
3. Build stages as separate models with consistent start and end platforms.
4. Place checkpoints at stage starts; save stage progress in player data.
5. Make kill parts visually consistent so danger is readable at a glance.
6. Size jumps for mobile controls: generous landing areas, clear edges.
7. Add skip options carefully, earned or limited, so one stage cannot end a run.
8. Theme sections with color and scenery changes every ten to twenty stages.
9. Add collectibles or secrets for skilled players without blocking beginners.
10. Test every stage yourself on keyboard, touch layout, and gamepad.
11. Watch friends play without helping; note where they hesitate or fall.
12. Track stage completion in analytics if possible and soften outlier stages.
13. Add a lobby, stage select for completed stages, and a finish celebration.
14. Reward completion with a badge, cosmetic, or title, not only currency.
15. Update with new stage packs instead of stretching one endless corridor.

## Stage craft

- The next platform should be visible from the current one.
- Moving platforms need predictable timing and safe waiting spots.
- Avoid invisible walls; if a path is blocked, show why.
- Shortcuts reward skill; skips that bypass everything do not.

## Quality checks

- [ ] Every stage is beatable on mobile controls.
- [ ] Checkpoints save and respawn correctly.
- [ ] Danger parts look dangerous everywhere.
- [ ] Difficulty spikes were playtested, not guessed.
- [ ] Finish reward and stage select work after rejoining.

## Pitfalls

- Copying a famous obby's stages layout for layout.
- Pixel-perfect jumps early in the game.
- Kill bricks hidden inside friendly-looking scenery.
- Selling skips for stages designed to be unfair.
- Long stages with no checkpoint punishing one mistake.
