---
name: roblox-spatial-hash-neighbor-queries
description: Use spatial hashing for fast neighbor queries among many moving entities.
---

# Roblox Spatial Hash Neighbor Queries

Checking every pair of entities is quadratic. A spatial hash makes neighbors near-constant.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Crowds, flocking, or area effects
- Hundreds of NPCs check nearby players
- Tower defense targeting scans enemies
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Choose cell size by query radius.** Cell size near typical query radius minimizes cells checked.
   Test it with two Studio players so replication gaps show up immediately.
2. **Insert entities by cell key.** Hash position to cell coordinates; store ids per cell in tables.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Query neighboring cells.** Check the 3x3 block around the querier for radius up to cell size.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Update on cell change only.** Rehash when an entity crosses a cell boundary, not every frame.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Handle large entities.** Insert into every overlapped cell or store separately in a big-entity list.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Benchmark against brute force.** Confirm crossover point; small counts may not need hashing.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Neighbor queries stay fast at 500+ entities.
- Entities crossing cells never vanish from queries.
- Area effects hit exactly the entities in radius.
- Memory use is proportional to entity count.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Cell size far smaller than query radius, checking dozens of cells.
- Rebuilding the whole hash every frame.
- Forgetting entities larger than one cell.
- Using spatial hash for 20 entities where brute force is fine.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
