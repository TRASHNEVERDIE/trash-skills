---
name: puzzle-game-design
description: Design puzzle games with clear rules, escalating insight, and levels that teach through play.
---

# Puzzle Game Design

A good puzzle has one clear goal, a small rule set, and an aha moment. Design levels that teach, twist, and combine ideas in that order, and protect players from brute-force tedium.

## When to use

- Creating a puzzle mechanic or a set of puzzle levels.
- Fixing puzzles that are confusing, trivial, or solved by random clicking.
- Ordering levels by difficulty and introducing mechanics gradually.
- Adding hints, undo, and quality-of-life without removing insight.

## Workflow

1. **Define the core rule** — Write the mechanic in one sentence and the win condition in another; remove rules that do not serve the aha.
   - If explaining needs a paragraph, simplify.

2. **Prototype in greybox** — Build the mechanic with shapes and instant reset; test whether manipulating it is interesting alone.
   - No art or story until the rule sings.

3. **Teach by level design** — First level: only solution teaches the rule. Then vary, then combine with previous ideas.
   - Avoid text tutorials where a safe experiment works.

4. **Design the insight curve** — Each level should require one new realisation or a new combination, not just more steps.
   - More pieces is not the same as more insight.

5. **Prevent brute force** — Limit moves, make states readable, or design spaces too large to guess but small enough to reason about.
   - If random clicking wins, the puzzle is broken.

6. **Add mercy systems** — Undo, reset, hint tiers (nudge, direction, solution), and no punishment for experimenting.
   - Hints preserve flow better than walkthrough searches.

7. **Playtest silently** — Watch where players stall, what they try, and whether solutions feel earned; ask them to explain the rule after.
   - Confusion about rules is a design bug; confusion about solution is the game.

8. **Order and pace levels** — Alternate hard and breather levels, cluster by mechanic, and end chapters with a combination exam.
   - Track solve time and hint use per level.

## Quality checks

- [ ] New players learn rules by playing the first levels, not reading.
- [ ] Solutions feel clever, not guessed or tedious.
- [ ] Difficulty rises through insight, not only size or step count.
- [ ] Undo/reset/hints keep players in flow without trivialising.
- [ ] Playtesters can state the core rule in their own words.

## Pitfalls

- **Tutorial text walls**: Long instructions are skipped; teach through constrained levels.
- **Hidden rules**: Undiscoverable interactions feel unfair; make rules consistent and visible.
- **Execution difficulty**: Precision timing in a thinking puzzle frustrates; separate dexterity from insight unless intended.
- **One-note levels**: Repeating the same insight with more pieces bores; twist or combine.
- **Punishing experiments**: Lives or timers during learning discourage the play puzzles need.
