---
name: roblox-cross-server-party-matchmaking
description: Matchmake parties across servers using MessagingService and reserved servers.
---

# Roblox Cross Server Party Matchmaking

Parties that split across servers kill retention. Coordinate before teleporting anyone.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Friends queue together for matches
- Skill or level brackets separate queues
- Matches need balanced team sizes
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Elect a party leader queue entry.** Only the leader enqueues, carrying party size and average rating.
   Test it with two Studio players so replication gaps show up immediately.
2. **Publish queue state via MessagingService.** Servers advertise open slots; a matchmaker role assembles full lobbies.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Reserve the match server.** CreateReservedServer and teleport the whole party with one code.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Handle partial failures.** If one member fails to teleport, offer rejoin to the same reserved server.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Backfill carefully.** Mid-match joiners fill slots without breaking team balance rules.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Expire stale queue entries.** Heartbeats keep entries alive; silent entries are purged.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Parties always land in the same match together.
- Queue times stay bounded at off-peak hours.
- Failed teleports can rejoin the reserved match.
- Team sizes differ by at most one at match start.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Teleporting members individually hoping they meet.
- Queue entries that never expire, forming ghost lobbies.
- Client-reported ratings used for matchmaking.
- No backfill policy, matches dying after one leaver.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
