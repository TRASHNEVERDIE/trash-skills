---
name: roblox-memorystore-queue-design
description: Coordinate work across servers with MemoryStore queues and sorted maps.
---

# Roblox Memorystore Queue Design

Coordinate work across servers with MemoryStore queues and sorted maps.

## When to use

Use MemoryStores for short-lived cross-server data: matchmaking pools, global announcements, or job queues.

- Matchmaking tickets waiting for a full lobby.
- Cross-server event triggers like a global boss spawn.
- Rate-limited global counters that reset hourly.

## Workflow

1. Choose the structure: queue for jobs, sorted map for ranked expiring entries, hash map for lookup.
2. Set expirations on everything; MemoryStore is a cache, not a database.
3. Include a unique id and timestamp in each payload for deduplication.
4. Read with visibility timeouts so a crashed consumer's item reappears.
5. Cap payload size and polling frequency; respect per-minute request budgets.
6. Handle throttling errors with backoff, not tight retry loops.
7. Mirror anything valuable into a DataStore before acting on it.
8. Monitor queue depth and alert when consumers fall behind.

## Quality checks

- Killing a consumer server does not lose its in-flight item.
- Expired entries disappear without manual cleanup.
- Duplicate deliveries are detected by id and ignored.
- Request usage stays within budget at peak player count.

## Pitfalls

- MemoryStore data can vanish; never store sole copies of player assets.
- Polling every second from every server exhausts quotas.
- No transactions across keys; design for eventual consistency.
- Sorted map scores are numbers only; encode tie-breakers carefully.

## Server authority

Cross-server messages are hints between your own servers; re-validate player state before granting anything.
