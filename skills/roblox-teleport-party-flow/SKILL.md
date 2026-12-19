---
name: roblox-teleport-party-flow
description: Move parties of players between places together with TeleportService and reserved servers.
---

# Roblox Teleport Party Flow

Move parties of players between places together with TeleportService and reserved servers.

## When to use

Use this when a lobby place sends groups into match places and everyone must land in the same server.

- Lobby to match, hub to dungeon, or menu to private arena.
- Party leaders starting games for their group.
- Returning a whole party to the lobby after a match.

## Workflow

1. Reserve a server with ReserveServerAsync and keep the access code server-side.
2. Collect the party's Player objects and call TeleportAsync with the reserved code.
3. Pass match settings via teleport data, but re-validate them in the destination.
4. Handle TeleportInitFailed per player with a retry or return-to-lobby path.
5. Show a loading UI driven by teleport state changes on the client.
6. In the destination, read arrival data and seat players into teams or slots.
7. Set a join timeout: start the match when the party arrives or time expires.
8. Provide a solo fallback queue so a failed party teleport never strands players.

## Quality checks

- All party members land in one reserved server instance.
- A member who fails to teleport can rejoin the same match.
- Teleport data tampering cannot grant items or skip requirements.
- Players never sit on a loading screen with no exit.

## Pitfalls

- Teleport data is visible to clients; never put secrets in it.
- Reserved server codes must not be shared publicly in chat or UI.
- Large parties need batching awareness and failure handling per player.
- Studio cannot fully test teleports; verify in a published place.

## Server authority

The destination server re-checks eligibility, inventory, and match settings instead of trusting arrival data.
