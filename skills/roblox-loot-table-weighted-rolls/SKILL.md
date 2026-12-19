---
name: roblox-loot-table-weighted-rolls
description: Build weighted loot tables with pity timers and server-side rolls players can trust.
---

# Roblox Loot Table Weighted Rolls

Random rewards need math players can verify and odds designers can tune.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Chests, drops, or gacha-style rewards
- Rare items need guaranteed eventual drops
- Odds must be disclosed accurately
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Define weights, not percentages.** Weights sum freely; probability is weight over total, computed at roll time.
   Test it with two Studio players so replication gaps show up immediately.
2. **Roll on the server only.** Client requests the open; server rolls, grants, and returns the result.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Add pity counters per player.** Track rolls since last rare; force the rare at the designed ceiling, stored in profile.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Separate tables by source.** Boss chest, trash mob, and event tables evolve independently.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Log roll outcomes.** Aggregate actual drop rates weekly and compare against designed odds.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Publish honest odds.** Displayed percentages derive from the same weights the server uses.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Simulated 100k rolls match designed percentages within tolerance.
- Pity guarantees the rare within the stated maximum rolls.
- No client message can influence which item drops.
- Displayed odds equal server weights after any tuning change.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Rolling on the client and asking the server to grant the result.
- Percentages that do not sum to 100 after edits.
- Pity counters stored client-side or reset by rejoining.
- Silent odds changes without updating displayed rates.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
