---
name: roblox-datastore-session-locking
description: Prevent data loss and duplication with session locking around player profile DataStores.
---

# Roblox Datastore Session Locking

Prevent data loss and duplication with session locking around player profile DataStores.

## When to use

Use session locking when players can join another server while an old server still holds their unsaved profile.

- Any game where currency or items have real progression value.
- Teleport-heavy games where rejoins overlap.
- Trading or gifting systems sensitive to duplication.

## Workflow

1. Store a session id and timestamp alongside the profile in the same key.
2. On load, use UpdateAsync: if a fresh foreign session exists, wait or kick with a retry message.
3. Stamp the lock with server JobId and refresh it on each autosave.
4. Release the lock on PlayerRemoving and BindToClose after the final save.
5. Force-release locks older than a threshold (e.g. 30 minutes) as crashed sessions.
6. Handle the same player rejoining the same server as a lock renewal, not a conflict.
7. Log lock steals and waits to an analytics event for tuning.
8. Test with two Studio servers or a friend joining while you teleport.

## Quality checks

- Joining a second server never loads a stale duplicate profile.
- A crashed server's lock expires and the player can play again.
- Autosave, leave-save, and shutdown-save all release or refresh correctly.
- No save overwrites a newer session's data.

## Pitfalls

- Locking without expiry permanently bricks accounts after crashes.
- UpdateAsync transforms must be pure and fast; no yielding inside.
- Kick messages must tell players to wait, not look like a ban.
- Session locks do not fix bugs that grant items twice in one session.

## Server authority

Locking protects server-owned profiles; clients never write profile data directly.
