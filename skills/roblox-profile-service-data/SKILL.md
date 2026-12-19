---
name: roblox-profile-service-data
description: Use session-locked profile data patterns on Roblox to prevent duplication and data loss.
---

# Roblox Profile Service Data

Use session-locked profile data patterns on Roblox to prevent duplication and data loss.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Player data duplicates or rolls back
- DataStore throttling causes save failures
- Schema changes break old saves

## Workflow
1. **Session locking** — One server owns a profile at a time; other servers wait or kick with a clear message.
   Verify this step in a playable build or simulation before moving on.
2. **Load with retries and fallback** — If data fails to load, do not overwrite with defaults; block play safely.
   Verify this step in a playable build or simulation before moving on.
3. **Reconcile schema** — New fields get defaults on load; removed fields are ignored, never error.
   Verify this step in a playable build or simulation before moving on.
4. **Save on interval and leave** — Autosave periodically and on PlayerRemoving, with BindToClose for shutdowns.
   Verify this step in a playable build or simulation before moving on.
5. **Mock mode for Studio** — Test data logic without touching live DataStores.
   Verify this step in a playable build or simulation before moving on.
6. **Versioned keys and backups** — Keep a backup key per player for recovery from corruption.
   Verify this step in a playable build or simulation before moving on.
7. **Validate on server** — All currency and inventory changes computed server-side from trusted state.
   Verify this step in a playable build or simulation before moving on.
8. **Monitor failures** — Log load/save errors with user id and error type for support investigations.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] No duplication across server hops
- [ ] Failed loads never overwrite real data
- [ ] Old saves gain new fields safely
- [ ] Shutdowns save every profile

## Pitfalls
- Saving from the client
- Default data overwriting a failed load
- Ignoring DataStore request budgets
- Schema changes without reconciliation

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
