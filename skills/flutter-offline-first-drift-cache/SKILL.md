---
name: flutter-offline-first-drift-cache
description: Build offline-first Flutter data with Drift SQLite storage, sync queues, and conflict handling.
---

# Flutter Offline First Drift Cache

Offline-first means the local database is the source of truth for the UI and the network is a synchronisation detail. Design conflicts before they happen.

## When to use

- Field, travel, or low-connectivity apps that must work without signal
- Caching API responses with structured queries, not just key-value blobs
- Queueing user actions to sync when connectivity returns

## Key concepts

- Drift tables, DAOs, and reactive watch streams
- Sync queue table with operation type, payload, and retry count
- Connectivity checks plus server timestamps or version vectors
- Migrations with schemaVersion and MigrationStrategy

## Workflow

1. Model entities in Drift tables with stable client-generated IDs
2. Render UI from watch streams so local writes appear instantly
3. Record every mutation in a sync queue in the same transaction as the data change
4. Push queued operations in order when online, marking each synced only after server acknowledgement
5. Pull server changes and resolve conflicts by a stated rule: last-write-wins, server-wins, or manual merge
6. Show sync state honestly: pending count, last synced time, and failed items with retry
7. Test by toggling airplane mode through create, edit, delete, and reconnect cycles

## Quality checks

- Full create-edit-delete flow works offline and syncs without duplicates
- Killing the app mid-sync resumes without losing or double-applying operations
- Conflicts resolve by the documented rule and are visible in logs
- Database migrations preserve data across app updates

## Pitfalls

- Treating the API response as UI state and bolting on a cache later
- Deleting queue entries before the server confirms receipt
- Using auto-increment local IDs that collide with server IDs
- Syncing on every keystroke instead of batching queued operations
