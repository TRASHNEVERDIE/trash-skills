---
name: roblox-teleport-data-handoff-validation
description: Validate teleport data on arrival so players cannot forge mode, rewards, or party state.
---

# Roblox Teleport Data Handoff Validation

Teleport data is client-visible and client-influenceable. Treat it as a claim, not a fact.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Modes, difficulty, or rewards pass between places
- Parties teleport together with roles
- Ranked matches start via teleport
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Send minimal claims.** Ids and mode names only; never currency amounts or reward tables.
   Test it with two Studio players so replication gaps show up immediately.
2. **Re-derive entitlements on arrival.** Destination server checks passes, level, and party membership itself.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Sign or store server-side.** For high-stakes data, store the payload in MemoryStore keyed by a one-time token.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Expire handoff tokens.** Tokens valid for minutes and single use, bound to the player id.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Default safely on bad data.** Invalid payload lands in lobby mode, not in a rewarded match.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Log forged attempts.** Repeated invalid payloads flag accounts for review.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Edited teleport data cannot grant rewards or rank.
- Handoff tokens cannot be replayed by another player.
- Expired tokens route players to a safe default.
- Legitimate party teleports arrive with roles intact.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Trusting teleport data for currency or item grants.
- Reusable tokens shared between accounts.
- Crashing the destination script on malformed data.
- Sending whole profiles through teleport data.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
