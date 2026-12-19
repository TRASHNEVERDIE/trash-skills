---
name: idle-game-design
description: Design idle and incremental games with satisfying growth curves, prestige loops, and honest monetisation.
---

# Idle Game Design

Idle games are spreadsheets with feelings: numbers must grow at a pace that always shows a next goal. Model the economy first, then add theme, automation, and prestige.

## When to use

- Creating a clicker or incremental game loop and upgrade tree.
- Balancing costs, production rates, and prestige resets.
- Designing offline progress and automation unlocks.
- Avoiding manipulative monetisation and dead-end pacing.

## Workflow

1. **Define the fantasy and verb** — What grows, what the player clicks or manages, and what the big number represents.
   - Theme should explain why numbers explode.

2. **Model growth in a spreadsheet** — Base cost, cost multiplier (often 1.07-1.15 per purchase), production per unit, and time-to-afford each tier.
   - Simulate the first hour minute by minute.

3. **Layer unlocks** — New generators, upgrades, managers/automation, and mechanics unlock just before boredom peaks.
   - Each layer should change decisions, not only totals.

4. **Design active vs idle** — Clicking or active play gives a boost, but idle progress remains meaningful; cap required attention.
   - Respect players who check in twice a day.

5. **Add prestige thoughtfully** — Reset for a permanent multiplier or new mechanic when growth stalls; show projected gain clearly.
   - First prestige timing teaches the loop; do not bury it.

6. **Handle offline progress** — Calculate elapsed time, cap gains (e.g. 8-24h), and present a clear welcome-back summary.
   - Use server time or sanity checks if leaderboards matter.

7. **Set monetisation ethics** — Sell convenience, cosmetics, or content; never sell relief from deliberately broken pacing or use dark patterns.
   - No fake countdowns or confusing currencies.

8. **Playtest pacing** — Watch first-session milestones: first upgrade in seconds, first automation in minutes, first prestige in target window.
   - Adjust multipliers, not individual prices, for systemic fixes.

## Quality checks

- [ ] A new player always sees an affordable goal within a short wait.
- [ ] Growth feels accelerating, with no multi-hour dead zones early.
- [ ] Prestige decision is clear, with visible projected benefit.
- [ ] Offline gains are generous, capped, and explained.
- [ ] Monetisation is optional and transparent, never required to progress reasonably.

## Pitfalls

- **Exponential wall**: Costs outrunning production with no new layer kills motivation.
- **Too many currencies**: Each currency needs a distinct decision; otherwise merge them.
- **Prestige too late**: Players quit before discovering the main loop; signal it early.
- **Punishing absence**: Decay or loss while offline breeds resentment, not engagement.
- **Number formatting neglect**: Unreadable 14-digit numbers need suffixes (K, M, B) and consistent precision.
