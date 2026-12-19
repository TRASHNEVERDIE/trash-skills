---
name: roblox-memory-store-sorted-map-leaderboard
description: Build live cross-server leaderboards with MemoryStore sorted maps and expiry.
---

# Roblox Memory Store Sorted Map Leaderboard

MemoryStore leaderboards update in seconds; DataStore ones update whenever. Know the trade.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Global top-100 visible in every server
- Scores change frequently during events
- Leaderboard resets weekly or per season
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Write scores with expiry.** SortedMap entries carry expiration matching your season length.
   Test it with two Studio players so replication gaps show up immediately.
2. **Throttle writes per player.** Update at most every few seconds and only when score changed.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Read ranges, not everything.** GetRangeAsync for top N plus the player's own rank lookup.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Handle eventual consistency.** Display may lag seconds; never gate rewards on MemoryStore reads alone.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Persist final results elsewhere.** Season-end rewards compute from DataStore records, MemoryStore is display.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Namespace by season.** New season, new map name; old data expires on its own.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Top-100 reflects new scores within seconds across servers.
- Write volume stays within MemoryStore quotas at full servers.
- Player's own rank shows even outside top 100.
- Season reset needs no manual cleanup.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Writing to MemoryStore every score tick.
- Awarding prizes from eventually-consistent reads.
- No expiry, stale entries haunting the board forever.
- Client-submitted scores without server verification.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
