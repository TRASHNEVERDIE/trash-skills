---
name: roblox-player-data-merge-conflict-resolution
description: Resolve player data conflicts when sessions overlap across servers or devices.
---

# Roblox Player Data Merge Conflict Resolution

Two servers writing one profile is how items duplicate and progress vanishes.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Players hop servers quickly
- Private and public servers share profiles
- Offline progress accrues between sessions
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Use session locking.** Claim the profile on join; other servers wait or load read-only until release.
   Test it with two Studio players so replication gaps show up immediately.
2. **Stamp writes with session id.** Writes from a stale session are rejected, not merged blindly.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Release locks on leave and crash.** Lock expiry ensures a crashed server does not lock a player out forever.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Merge only commutative fields.** Currency deltas and counters can merge; inventory snapshots cannot.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Queue offline earnings.** Compute offline gains at load from timestamps, capped, instead of background writes.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Log conflict events.** Every rejected write records both session ids for debugging.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Rapid server hopping never duplicates items.
- Crashed server lock expires and player can rejoin.
- Offline earnings apply once, capped as designed.
- Stale session writes are rejected and logged.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Last-write-wins on whole profiles from two servers.
- Locks with no expiry locking players out after crashes.
- Merging inventories by union, duplicating traded items.
- Trusting client clocks for offline earnings.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
