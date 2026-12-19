---
name: roblox-streaming-enabled-worlds
description: Use StreamingEnabled for large maps without pop-in ruining gameplay.
---

# Roblox Streaming Enabled Worlds

Use StreamingEnabled for large maps without pop-in ruining gameplay.

## When to use

Use streaming when your map is big enough that loading everything hurts join times and memory.

- Open-world maps with distant landmarks.
- City roleplay maps with interiors.
- Racing tracks with long sight lines.

## Workflow

1. Enable StreamingEnabled and set target radius for your map scale.
2. Mark critical gameplay parts as persistent or stream-in priority.
3. Use Model streaming modes: atomic for buildings, persistent for spawn areas.
4. Test join experience on a low-end device profile.
5. Handle scripts referencing parts that may not be streamed in yet.
6. Use WaitForChild with timeouts and streaming-aware loading screens.
7. Keep gameplay-critical logic server-side where everything exists.
8. Tune radius against pop-in complaints and memory use.

## Quality checks

- Players spawn into a fully loaded safe area.
- Distant landmarks appear before they are reachable.
- No scripts error on unstreamed instances.
- Join time and memory improve versus non-streaming.

## Pitfalls

- Client scripts assuming the whole map exists break under streaming.
- Too-small radius causes visible pop-in during fast movement.
- Persistent models everywhere defeat streaming benefits.
- Vehicles crossing stream boundaries need testing.

## Server authority

Server logic sees the full world; streaming only affects what each client renders.
