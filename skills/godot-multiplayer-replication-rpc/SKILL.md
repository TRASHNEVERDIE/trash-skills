---
name: godot-multiplayer-replication-rpc
description: Build Godot multiplayer with MultiplayerSpawner, synchronizers, and RPCs that resist cheating and lag.
---

# Godot Multiplayer Replication Rpc

Godot's high-level multiplayer replicates nodes and properties, but authority decisions still belong to the designer. Decide who owns truth before writing RPCs.

## When to use

- Co-op or versus mode needs player spawning and movement sync
- Pickups, health, or scores must agree on all peers
- RPCs are being spammed or trusted too much

## Workflow

1. **Choose the topology**
   Server-authoritative for anything competitive; listen-server host for casual co-op, and say so in the design doc.

2. **Spawn through MultiplayerSpawner**
   Register spawnable scenes, spawn on the server, and let replication create matching nodes on clients.

3. **Synchronize minimal properties**
   Use MultiplayerSynchronizer for position and state at a sane interval; interpolate on clients instead of syncing every frame.

4. **Set authority per node**
   Player input nodes belong to their peer, world state to the server; check is_multiplayer_authority before simulating.

5. **Validate every RPC**
   Server re-checks range, cooldown, and inventory before applying damage or granting items requested by clients.

6. **Handle disconnects gracefully**
   On peer_disconnected, free their avatar, return held items to the world, and keep the match running.

## Quality checks

- Two clients see the same pickup disappear exactly once
- Movement looks smooth at 100 ms simulated latency
- A modified client cannot deal damage from across the map
- Host leaving ends or migrates the session without soft-locking

## Pitfalls

- Trusting client-reported positions for hit detection
- Syncing health, ammo, and animation flags all as separate RPCs
- Spawning players locally on each peer with mismatched names
- No lag compensation plan, so hits feel delayed and unfair
