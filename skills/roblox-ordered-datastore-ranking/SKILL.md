---
name: roblox-ordered-datastore-ranking
description: Build global leaderboards with OrderedDataStores and paginated reads.
---

# Roblox Ordered Datastore Ranking

Build global leaderboards with OrderedDataStores and paginated reads.

## When to use

Use this for all-time or seasonal rankings that must span every server in your game.

- Top players by wins, coins earned, or fastest completion.
- Seasonal boards that reset by using a new key name.
- Podium displays in the lobby showing the top 10.

## Workflow

1. Pick one numeric score per board; store it as an integer (scale decimals by 1000).
2. Update scores on meaningful events, not every frame or coin pickup.
3. Use UpdateAsync or SetAsync with the player's UserId as the key.
4. Read pages with GetSortedAsync, ascending or descending as needed.
5. Cache the top page on each server and refresh every few minutes.
6. Resolve UserIds to names in batches and cache them.
7. For seasons, suffix the store name with the season id and archive winners.
8. Show the local player's rank separately via a targeted read.

## Quality checks

- Leaderboard reflects a new high score within one refresh cycle.
- Ties display in a stable, explainable order.
- Reads never happen per-player per-frame.
- Season rollover does not erase the previous board.

## Pitfalls

- OrderedDataStore values must be integers; floats get truncated.
- Writing on every small gain hits request limits fast.
- Names change; always resolve from UserId at display time.
- Cheated scores need server-side sanity caps before writing.

## Server authority

Scores are written by the server from validated gameplay, never accepted from the client.
