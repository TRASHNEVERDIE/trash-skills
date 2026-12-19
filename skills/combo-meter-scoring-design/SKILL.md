---
name: combo-meter-scoring-design
description: Design combo meters, style ranks, and score systems that reward varied, aggressive play.
---

# Combo Meter Scoring Design

Design combo meters, style ranks, and score systems that reward varied, aggressive play.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Score systems reward spamming one safe move.
- Combo drops feel arbitrary and frustrating.
- Ranks do not reflect how well players actually played.

## Inputs to gather

- Scoring goals: mastery, variety, speed, no-damage
- Move list and their risk/reward
- Leaderboard or rank thresholds

## Workflow

1. **Reward variety.** Diminishing points for repeated moves; bonuses for mixing tools.
2. **Set decay fairly.** Meter drains at a pace that encourages aggression without panic.
3. **Rank with thresholds.** D-to-S ranks calibrated from playtest score distributions, not guesses.
4. **Show feedback constantly.** Rank letters, point popups, and sound pitch communicate state.
5. **Protect against farming.** Weak enemies give capped combo value; score per encounter bounded.
6. **Separate score from progression.** High score is pride/rewards, not required power.
7. **Playtest degenerate strategies.** Try to break scoring with one move; fix multipliers until variety wins.

## Quality checks

- [ ] Top ranks require varied, risky play.
- [ ] Combo loss moments feel earned, not random.
- [ ] Score distribution spreads players across ranks meaningfully.
- [ ] Farming weak enemies cannot beat skilled play.

## Pitfalls

- One spammable move outscoring full move-list play.
- Meter decaying during unskippable animations.
- Rank thresholds set before any playtesting.
- Score popups obscuring combat readability.

**Deliverable:** A scoring formula with variety rules, decay, and rank thresholds.
