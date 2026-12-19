---
name: pwa-offline-sync-queue
description: Queue user mutations offline with Background Sync / IndexedDB and replay them safely on reconnect.
---

# Pwa Offline Sync Queue

Queue user mutations offline with Background Sync / IndexedDB and replay them safely on reconnect.

## When to use

- Field app users submit forms with intermittent connectivity
- Actions taken offline are lost
- Sync conflicts need handling

## Workflow

1. Store pending mutations in IndexedDB with id (uuid), payload, createdAt, retry count — show queued state in UI
2. Register Background Sync tag where supported; fallback to online event + on-load replay for Safari
3. Replay in order with idempotency key header so server dedupes retries
4. Handle conflicts: server returns 409 with current state; surface resolution UI instead of silent overwrite
5. Backoff retries with cap; move poison items to failed list with user-visible retry/discard
6. Test airplane mode submit, reconnect, verify single server record despite multiple replays

### Example: Queue submit

```
await db.queue.add({id:crypto.randomUUID(),payload,createdAt:Date.now()});
await registration.sync.register('sync-mutations'); // fallback: window online listener
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Offline submissions persist across app restart
- [ ] Replay is idempotent — no duplicates
- [ ] Conflicts surfaced, not silently lost

## Pitfalls

- Queue in memory/localStorage losing data or blocking UI
- No idempotency causing duplicate orders on retry
- Infinite retry loop draining battery

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
