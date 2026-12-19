---
name: roblox-leaderboards
description: Build in-game and global leaderboards for your own Roblox Studio game using OrderedDataStores safely.
---

# Roblox Leaderboards

Leaderboards need trustworthy scores, cheap reads, and graceful failure. Separate session stats from global records and cache aggressively.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding top-player boards, weekly boards, or personal bests
- Using OrderedDataStore without hitting rate limits
- Showing ranks in world (surface GUI) and in UI

## Workflow

1. Decide boards: all-time, weekly (key includes week), friends, personal best; each needs its own key design.
2. Score integrity: only server-validated results write scores; never accept client-sent score values.
3. Write sparingly: update OrderedDataStore only on new personal best or session end, not every point.
4. Read with cache: fetch top 50-100 every few minutes on server, share to clients; clients never trigger datastore reads directly.
5. Display: rank, avatar thumbnail (GetUserThumbnailAsync), display name, formatted score; handle unknown users gracefully.
6. Weekly reset: key like Wins_2026_W24 from server time; new week starts empty automatically, old week readable for rewards.
7. Personal rank: paging to find a player is expensive; show personal best and snapshot ranks during cache refresh if needed.
8. Failure handling: pcall every call, show last cached board or 'unavailable', retry with backoff.
9. Anti-abuse: cap plausible scores; validate gameplay server-side so exploit scores never write.

### Cached top list (server sketch)

```luau
local board = DataStoreService:GetOrderedDataStore('Wins_AllTime')
local cache, cacheTime = {}, 0
local function getTop()
  if os.time() - cacheTime < 180 then return cache end
  local ok, pages = pcall(function() return board:GetSortedAsync(false, 50) end)
  if ok then cache = pages:GetCurrentPage(); cacheTime = os.time() end
  return cache
end
```

## Quality checks

- [ ] Scores only from server-validated gameplay
- [ ] Reads cached; opening board does not hit DataStore per player
- [ ] Board shows last good data when DataStore fails
- [ ] Weekly/all-time keys cannot overwrite each other
- [ ] Names/avatars load without blocking whole board
- [ ] Impossible scores rejected/capped before writing

## Pitfalls

- Writing to OrderedDataStore on every coin/point change
- Trusting client-reported times/scores for global rank
- Each client calling GetSortedAsync unthrottled via RemoteFunction
- Storing display names as keys instead of UserId
- No pcall, so datastore outage errors whole server script
- Showing raw UserIds when username lookup fails
