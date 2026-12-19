---
name: game-balancing
description: Tune game numbers, difficulty, and economies with spreadsheets, clear targets, and honest playtests.
---

# Game Balancing

Balancing is turning feelings into numbers you can adjust. Decide what experience you
want, how long things should take, then measure real play and change one variable at a
time. Your own skill is not the average player's skill.

## When to use

- Enemies feel too tanky or die instantly.
- An in-game economy inflates or starves players.
- Difficulty spikes or flatlines across levels.
- Weapons, characters, or cards dominate every match.
- Progression feels grindy and players quit before rewards.

## Setup and inputs

- Spreadsheet listing stats: health, damage, cost, rewards, times.
- Target experience written down: time to kill, time to afford, win rate.
- Playtesters of varied skill, not only the developer.
- Telemetry or simple tally sheets for deaths, wins, and purchases.
- Version notes so changes can be compared and reverted.

## Workflow

1. **Define the target feeling.** Example: normal enemy dies in 3 hits, boss fight lasts 2 minutes, first upgrade affordable after 10 minutes.
2. **Model numbers in a spreadsheet.** Damage per second, time to kill, income per minute, and cost curves reveal problems before playtests.
3. **Set baselines and ratios.** Pick one reference weapon or character at 100 percent, tune others as trade-offs, not straight upgrades.
4. **Design difficulty curves.** Early wins teach confidence, mid-game tests combinations, late game demands mastery; avoid vertical walls.
5. **Balance economies with sinks.** Currency needs sources and sinks; if money only grows, prices and rewards lose meaning.
6. **Playtest and measure.** Record deaths, completion times, choices picked, and where players quit; feelings plus data beat either alone.
7. **Change one variable at a time.** Adjust, retest, compare; changing five numbers hides which one fixed or broke things.
8. **Protect player choice.** Multiple viable strategies should exist; if one option is always correct, nerf it or buff alternatives.

## Worked example

A tower-defense tune: basic tower kills a basic enemy in 4 shots, first upgrade costs
two waves of income, and a spreadsheet shows each tower's damage per cost before any
playtest.

## Quality checks

- [ ] Time-to-kill and time-to-afford match written targets.
- [ ] No single weapon or strategy dominates playtests.
- [ ] Difficulty rises in steps players can learn from.
- [ ] Economy has working sources and sinks all game long.
- [ ] Changes are tested one variable at a time with notes.
- [ ] New players and skilled players both find fair challenge.

## Pitfalls

- Balancing only by gut feeling with no numbers recorded.
- Tuning around developer skill, crushing new players.
- Buffing everything instead of fixing the one outlier.
- Grind walls disguised as difficulty.
- Changing many variables, then not knowing what worked.
- Ignoring dominant strategies because they are fun for you.

## Practice drill

Take one game system, write three target numbers, measure ten playtest runs, and adjust
a single stat. Repeat until measurements land near targets twice in a row.
