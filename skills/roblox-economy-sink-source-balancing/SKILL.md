---
name: roblox-economy-sink-source-balancing
description: Balance a Roblox game economy by measuring currency sources and sinks per player hour.
---

# Roblox Economy Sink Source Balancing

Inflation is a measurement problem before it is a design problem. Count what enters and leaves.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Prices feel meaningless weeks after launch
- New players cannot afford items veterans farm easily
- You are adding a new currency or shop
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Inventory every source.** Quests, drops, daily rewards, selling: record expected currency per hour for each.
   Test it with two Studio players so replication gaps show up immediately.
2. **Inventory every sink.** Repairs, crafting fees, rerolls, cosmetics: sinks must scale with wealth, not just flat prices.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Instrument per-player flow.** Log earned and spent by category; review median, not mean, to avoid whale distortion.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Set a target net rate.** Decide how many hours a mid-tier item should take and price backwards from that.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Add repeatable sinks.** Consumables and upgrades with diminishing returns absorb veteran stockpiles.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Re-check after events.** Double-currency weekends permanently shift the money supply; plan a sink alongside.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Median player net currency per hour matches your design target.
- Top-decile balances are not growing unbounded week over week.
- New-player time-to-first-upgrade stays inside the intended window.
- Every source has a paired sink of comparable scale.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Balancing from gut feel without per-category earn/spend logs.
- Adding sources in updates but never new sinks.
- Flat repair costs that become trivial once players are rich.
- Letting tradable currency be farmed by alt accounts without limits.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
