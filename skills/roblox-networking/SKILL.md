---
name: roblox-networking
description: Use RemoteEvents and replication correctly in your own Roblox game to cut lag and prevent client abuse.
---

# Roblox Networking

## When to use

- Buttons feel delayed or effects appear late for other players.
- You are adding combat, shops, inventory, or chat-like features.
- RemoteEvents are multiplying and nobody knows who fires what.
- You suspect clients are sending values the server should not trust.

## Mental model

- The server owns truth: health, currency, inventory, rewards.
- The client owns presentation: camera, UI, local effects, input.
- RemoteEvent is one-way messaging; RemoteFunction waits for a reply and can hang.
- Replication is automatic for server-created instances, with cost per change.

## Workflow

1. List every client-to-server action and write what the server must verify.
2. Create remotes in ReplicatedStorage with clear names like Shop_BuyItem.
3. Send intent, not results: send item id, never final price or new balance.
4. On the server, validate types, ranges, cooldowns, distance, and ownership.
5. Rate-limit each remote per player so spam cannot flood the server.
6. Reply with the smallest useful payload; avoid sending whole data tables.
7. Use attributes or value objects for state that many clients need to observe.
8. Fire client effects locally for responsiveness, then confirm with the server result.
9. Batch frequent updates, for example sending positions a few times per second, not every frame.
10. Prefer UnreliableRemoteEvent for disposable data like aim direction or footstep effects.
11. Avoid RemoteFunction for anything a malicious or laggy client could stall; add timeouts if used.
12. Keep server scripts in ServerScriptService and shared modules in ReplicatedStorage.
13. Test with Studio network simulation: add latency and packet loss, then play normally.
14. Test with two clients to see what other players actually observe.
15. Log rejected remote calls during development to catch bugs and abuse patterns.

## Lag reduction habits

- Preload assets so first use does not hitch.
- Reduce replicated part count and property changes per second.
- Move purely visual effects to each client instead of replicating them.
- Use streaming so clients load only nearby content.

## Quality checks

- [ ] Every remote handler validates input before acting.
- [ ] No currency, damage, or reward is decided on the client.
- [ ] Rate limits exist and fail silently without kicking honest players.
- [ ] Game remains playable at 200 ms simulated latency.
- [ ] Remote names and payloads are documented in one module.

## Pitfalls

- Trusting a client-sent price, damage number, or position.
- Firing a RemoteEvent inside a render loop.
- Using RemoteFunction where a one-way event would do.
- Replicating decorative particles from the server.
- Hiding remotes and thinking that counts as security.
