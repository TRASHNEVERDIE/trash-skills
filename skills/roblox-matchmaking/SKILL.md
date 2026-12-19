---
name: roblox-matchmaking
description: Design matchmaking and lobby flow for your own Roblox Studio game, including parties and skill ranges.
---

# Roblox Matchmaking

Matchmaking balances wait time against fair matches. Start simple (fill lobbies fast), add skill widening over time, handle parties and leavers cleanly.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding queues, lobbies, parties, or ranked matchmaking
- Using TeleportService to move matched players to a match place
- Reducing queue times or one-sided matches

## Workflow

1. Choose model: single-server lobby rounds, or queue place teleporting groups to match servers (ReserveServer + TeleportToPrivateServer).
2. Queue state on server: player, party id, mode, rating, enqueue time; one entry per player, cancel on leave.
3. Party rules: leader queues for party, size fits match, average/max skill for matching; show party in queue UI.
4. Matching loop every few seconds: group by mode, prefer similar skill, widen gap as wait grows, fill open matches first.
5. Rating: simple Elo/MMR from server-validated results, placement matches, decay if ranked; show tier, hide exact MMR if toxic.
6. Match start: countdown, map vote if any, teleport with TeleportOptions + reserved code; failure returns players to queue front.
7. Backfill/leavers: join-in-progress for casual, light predictable ranked abandon penalty, do not harshly punish disconnects.
8. Queue UI: estimated wait, players in queue, mode, cancel; update at most once per second.
9. Test simulated: solo, full party, odd numbers, all cancel, teleport fails, match server crashes.

### Widening skill window (sketch)

```luau
local function skillWindow(waitSeconds)
  return math.min(100 + waitSeconds * 10, 800)
end
local function compatible(a, b, now)
  local gap = math.abs(a.rating - b.rating)
  return gap <= math.max(skillWindow(now - a.since), skillWindow(now - b.since))
end
```

## Quality checks

- [ ] Players cannot queue twice or while already in a match
- [ ] Parties stay together and cannot exceed match size
- [ ] Wait time widens skill range instead of queueing forever
- [ ] Teleport failure returns players to queue with party intact
- [ ] Rating only changes from server-validated results
- [ ] Cancel/leave cleans queue state immediately

## Pitfalls

- Strict skill matching in small playerbase, endless queues
- Trusting client-sent rating, mode, or party membership
- Teleporting one by one without reserved server, splitting match
- No backfill, so one leaver ruins casual match
- Punishing all disconnects as intentional abandonment
- Queue UI spamming RemoteEvents every frame
