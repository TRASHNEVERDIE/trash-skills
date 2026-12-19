---
name: roblox-cross-server-messaging
description: Broadcast events between servers with MessagingService topics.
---

# Roblox Cross Server Messaging

Broadcast events between servers with MessagingService topics.

## When to use

Use MessagingService for lightweight signals like global events, shutdown warnings, or announcement relays.

- Starting a double-XP event on every server at once.
- Announcing a rare drop or world boss to all servers.
- Coordinating update shutdowns with a countdown.

## Workflow

1. Define topic names in one registry; keep payloads small JSON-friendly tables.
2. Publish from a trusted server context, such as an admin command run server-side.
3. Subscribe once per server at startup and route by message type field.
4. Add a message id and timestamp; ignore duplicates and stale messages.
5. Rate-limit publishing: batch announcements instead of sending per event.
6. Expect loss: design so a missed message degrades gracefully.
7. For anything that must not be lost, pair messaging with a MemoryStore record.
8. Log received messages in Studio with a debug flag.

## Quality checks

- An event published in one server appears in others within seconds.
- Duplicate deliveries do not double-trigger rewards.
- A server that joins late can fetch current event state another way.
- Message volume stays far below service limits.

## Pitfalls

- MessagingService is not a database and guarantees no delivery.
- Payload size limits are small; send ids, not inventories.
- Every server receives every message; filter by place or mode.
- Admin commands triggering publishes still need permission checks.

## Server authority

Receiving servers validate message contents before acting; a message is a signal, not proof.
