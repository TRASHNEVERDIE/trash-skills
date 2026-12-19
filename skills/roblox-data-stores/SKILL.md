---
name: roblox-data-stores
description: Save player progress safely with Roblox DataStores, including backups, retries, and session locking basics.
---

# Roblox Data Stores

## When to use

- Your game needs persistent coins, levels, inventory, or settings.
- Players report lost progress after updates or server shutdowns.
- You are adding trading, gifting, or anything where duplication hurts.
- A data reset or migration is planned and must not wipe veterans.

## Ground rules

- DataStores are server-only; never expose save logic to clients.
- Save a versioned table, not scattered keys, so migrations stay manageable.
- Assume every request can fail or throttle; design retries with backoff.
- Never overwrite good data with default data after a failed load.

## Workflow

1. Define a default data template with a version number and every field documented.
2. On player join, load with GetAsync inside pcall and retry a few times with growing delays.
3. If loading ultimately fails, let them play read-only or kick kindly; do not save defaults over their data.
4. Reconcile loaded data against the template so new fields get defaults and old fields survive.
5. Keep one in-memory copy per player on the server as the source of truth.
6. Mark data dirty when it changes; save on intervals, on leave, and on server close.
7. Use UpdateAsync when another server might touch the same key, so you transform fresh data.
8. Implement basic session locking: store a session id and timestamp, refuse or wait if another server holds it.
9. Release the lock on leave and refresh it periodically during long sessions.
10. BindToClose to save everyone before shutdown, with a time budget.
11. Keep a backup key per player, updated occasionally, for recovery after bad migrations.
12. Test in Studio with API access enabled, using a separate test datastore name.
13. Simulate failure: throttle, bad data shape, and a player leaving mid-save.
14. Log save failures with player id and error, without logging private data.
15. Before a schema change, write the migration and test it on copied sample data.

## What to store, what to skip

- Store progress, currency, owned items, settings, and timestamps.
- Do not store passwords, real names, or anything personal players type.
- Keep tables small; huge tables save slowly and hit limits.
- Timestamps in UTC make daily rewards and cooldowns predictable.

## Quality checks

- [ ] Failed load never leads to a default-data overwrite.
- [ ] Leaving, crashing, and server shutdown all save correctly.
- [ ] Two servers cannot edit the same player at once.
- [ ] Migration tested before publishing.
- [ ] Backup exists and restore steps are written down.

## Pitfalls

- Saving every coin change instantly and hitting request budgets.
- Trusting client-sent save data.
- Renaming fields without a migration, silently resetting progress.
- Testing only with your own account, which has developer shortcuts.
- Announcing a wipe after it happens instead of before.
