---
name: roblox-remote-rate-limit-budgeting
description: Budget RemoteEvent traffic with per-player token buckets and payload discipline.
---

# Roblox Remote Rate Limit Budgeting

Budget RemoteEvent traffic with per-player token buckets and payload discipline.

## When to use

Use this when remotes fire often (abilities, building, chat emotes) and abuse or lag appears.

- High-frequency actions: shooting, placing blocks, emotes.
- Remotes that trigger expensive server work or DataStore writes.
- Any remote a modified client could spam.

## Workflow

1. Inventory every RemoteEvent and RemoteFunction with its expected rate.
2. Assign each a token bucket: burst allowance plus refill per second, per player.
3. Check the bucket before doing any expensive validation or work.
4. Validate argument types, ranges, and ownership after the rate check.
5. Prefer FireClient for targeted updates over FireAllClients broadcasts.
6. Batch small updates (inventory deltas) into one remote per tick where possible.
7. Drop excess requests silently; log only aggregated abuse counters.
8. Surface a gentle client cooldown UI so honest players rarely hit the limit.

## Quality checks

- Spamming a remote 100x per second costs the server almost nothing.
- Normal play never triggers the limiter in playtests.
- Each remote has a documented rate and payload schema.
- Server frame time stays stable during a spam test.

## Pitfalls

- Rate limiting is not validation; still check every argument.
- Too-tight limits punish high-ping players retrying legitimately.
- RemoteFunctions that yield can be stalled by clients; prefer events.
- Global limits let one spammer block everyone; limit per player.

## Server authority

Rate limits protect the server, and every accepted request is still fully validated server-side.
