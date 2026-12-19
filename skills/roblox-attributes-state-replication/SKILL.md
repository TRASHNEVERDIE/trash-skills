---
name: roblox-attributes-state-replication
description: Replicate small pieces of state with Instance attributes instead of extra RemoteEvents.
---

# Roblox Attributes State Replication

Replicate small pieces of state with Instance attributes instead of extra RemoteEvents.

## When to use

Use attributes when clients need to observe values like health state, team, or machine status that change occasionally.

- Per-instance state: door locked, machine level, NPC mood.
- Player flags other clients should see, such as VIP or AFK.
- Values GUI scripts read via GetAttributeChangedSignal.

## Workflow

1. List each attribute, its type, default, and who may write it (server only, by rule).
2. Set defaults in Studio or at spawn so clients never read nil unexpectedly.
3. Write attributes from the server; let replication carry them to all clients.
4. On the client, connect `GetAttributeChangedSignal(name)` instead of polling every frame.
5. Keep attribute names short and consistent; they replicate as strings.
6. Use attributes for state, RemoteEvents for actions and one-off effects.
7. Clear temporary attributes on respawn or round reset.
8. Cap attribute count per instance; bulk data belongs in a profile table.

## Quality checks

- A second client sees attribute changes without any remote traffic.
- No client script calls SetAttribute on shared gameplay state.
- Missing attributes fall back to a documented default.
- Attribute changes per second stay low during busy gameplay.

## Pitfalls

- Attributes replicate to everyone; never store secrets or currency logic there.
- Rapidly changing values (position, timers) flood replication.
- Attribute names are case-sensitive and typo-prone without constants.
- Clients can locally fake attributes, so the server must never read them back as truth.

## Server authority

Treat attributes as a server-published display layer; authoritative values live in server memory or DataStores.
