---
name: roblox-crafting-recipe-dependency-graph
description: Model crafting recipes as a dependency graph to compute costs, unlocks, and cycles.
---

# Roblox Crafting Recipe Dependency Graph

Deep crafting trees hide circular recipes and absurd total costs until players find them.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Items craft from items that craft from raw materials
- Workstations gate recipe tiers
- Players need total raw-material cost displays
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Store recipes as data.** Output, inputs with quantities, station, and unlock condition in one table.
   Test it with two Studio players so replication gaps show up immediately.
2. **Detect cycles at load.** Depth-first search flags any recipe that (in)directly requires itself.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Compute raw cost recursively.** Memoized expansion totals base materials for any item, respecting batch yields.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Validate against economy.** Raw cost in time should sit below the item's shop or trade value.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Craft as a transaction.** Check all inputs, consume all, grant output — never partial consumption.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Gate by discovery.** Recipes unlock via level, quest, or finding the item; server checks unlock before crafting.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- No recipe cycle exists in shipped data.
- Displayed raw-material totals match recursive computation.
- Crafting with insufficient inputs consumes nothing.
- Locked recipes cannot be crafted via remote calls.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Hard-coding recipes inside UI scripts.
- Batch yields ignored in cost math, underpricing items.
- Consuming ingredients before checking station proximity.
- Letting clients specify outputs instead of recipe ids.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
