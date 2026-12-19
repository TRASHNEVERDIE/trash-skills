---
name: procedural-level-design
description: Generate procedural levels that are always solvable, varied, and tuned with constraints and validation.
---

# Procedural Level Design

Procedural generation is design with rules: handcraft the grammar, constraints, and validation, then let randomness arrange within them. Always guarantee solvability and measure variety.

## When to use

- Creating roguelike floors, endless runners, or generated puzzles.
- Fixing generated levels that are impossible, boring, or repetitive.
- Choosing generation methods: rooms-and-corridors, BSP, cellular automata, wave function collapse.
- Seeding, validating, and playtesting generated content.

## Workflow

1. **Define level grammar** — Room types, connections, key/lock rules, enemy and loot budgets, and required set pieces.
   - Generation arranges designed pieces; it does not invent design.

2. **Pick an algorithm** — BSP for rooms, cellular automata for caves, drunkard's walk for organic paths, WFC for tile coherence.
   - Prototype the simplest method that fits the fantasy.

3. **Generate with seeds** — Use a seeded RNG, log the seed per run, and allow seed entry for debugging and sharing.
   - Reproducible bugs need reproducible levels.

4. **Guarantee solvability** — Graph-check reachability of exit, keys before locks, and required resources; regenerate or repair failures.
   - Never ship a generator without automated validation.

5. **Control difficulty** — Budget enemies, hazards, and rewards by depth/zone; place rest and shop rooms deliberately.
   - Random placement of elite enemies at spawn is unfair.

6. **Add handcrafted anchors** — Start, boss, treasure, and tutorial rooms are authored; generated space connects them.
   - Anchors give identity and pacing control.

7. **Measure variety** — Generate 1000 levels, inspect statistics: size, path length, dead ends, room type frequency.
   - If most levels feel samey, widen grammar, not just size.

8. **Playtest extremes** — Test smallest, largest, luckiest, and unluckiest seeds with real players.
   - Edge cases are where generation breaks trust.

## Quality checks

- [ ] Every generated level passes automated solvability and reachability checks.
- [ ] Seeds reproduce levels exactly for debugging and sharing.
- [ ] Difficulty and loot budgets stay within designed ranges.
- [ ] Players perceive variety in decisions, not only layout shapes.
- [ ] Handcrafted anchors preserve pacing and identity.

## Pitfalls

- **Pure randomness**: Unconstrained generation produces impossible or dull levels; add grammar and budgets.
- **No validation**: Shipping untested generation guarantees some players hit impossible levels.
- **Variety illusion**: Shuffled identical rooms feel repetitive; vary encounters and choices.
- **Performance spikes**: Generating huge levels on the main thread freezes the game; chunk or async.
- **Seedless debugging**: Without seeds, player bug reports cannot be reproduced.
