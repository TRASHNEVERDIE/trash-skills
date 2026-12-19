---
name: roblox-game-architecture
description: Design client/server structure, remotes, and modules for a Roblox game.
---

# Roblox Game Architecture

Use this skill when planning how a Roblox game is organized: what runs on
the server, what runs on the client, how they communicate, and how modules
depend on each other without becoming tangled.

## When To Use

- Starting a new game and laying out folders and systems.
- Adding multiplayer features such as trading, combat, or rounds.
- Untangling a project where every script talks to every other script.
- Deciding whether a feature needs a RemoteEvent or RemoteFunction.

## Mental Model

- Server is the referee: data, economy, damage, round state, saving.
- Client is the presenter: input, camera, UI, local effects, prediction.
- Shared modules hold config, types, and pure helper functions.
- Replication is a one-way mirror of server truth, not a suggestion.

If a value matters for fairness or persistence, the server owns it.

## Recommended Layout

- `ServerScriptService`: server entry point and server-only systems.
- `ServerStorage`: templates, maps, and assets clients never need directly.
- `ReplicatedStorage`: shared modules, config, and RemoteEvents.
- `StarterPlayerScripts`: client entry point and controllers.
- `StarterGui`: UI templates cloned or bound by client controllers.
- `StarterCharacterScripts`: small per-character client behaviors only.

Keep one clear entry script per side that requires and starts systems in
a deliberate order. Avoid dozens of auto-running scripts with hidden order.

## Module Design

- Each system is a ModuleScript with `Init` and optionally `Start` methods.
- `Init` wires dependencies; `Start` begins loops and event listening.
- Systems expose a small public API and keep internals local.
- Avoid circular requires. Extract shared types into a types module.
- Pass dependencies in, or use a simple service locator with clear names.

Example shape:

```lua
local EconomyService = {}
local balances: { [Player]: number } = {}

function EconomyService.GetBalance(player: Player): number
    return balances[player] or 0
end

function EconomyService.AddCoins(player: Player, amount: number)
    -- validate amount, update, replicate, mark dirty for saving
end

return EconomyService
```

## Remotes

- Create all remotes in one folder in ReplicatedStorage, named by intent.
- Prefer RemoteEvents for fire-and-forget messages in both directions.
- Use RemoteFunctions sparingly; a yielding client call can hang.
- Never trust client arguments: check types, ranges, ownership, cooldowns.
- Rate-limit remote handlers per player to prevent spam.
- Version your payloads when a live game must support older clients briefly.

Good remote names read like sentences: `RequestPurchase`, `RoundStateChanged`,
`OpenShop`, `InventoryUpdated`. Avoid generic names like `Remote1`.

## State Replication

- For simple values, use attributes or ValueObjects the client can observe.
- For structured state, send a snapshot table, then small delta updates.
- Keep replicated data minimal; do not send whole save files to everyone.
- The client renders state; it does not invent authoritative state.

## Data Flow Example: Shop Purchase

1. Client sends item id only, never price or resulting balance.
2. Server checks the catalog, balance, and purchase limits.
3. Server deducts, grants the item, and marks data dirty.
4. Server replies with the new balance and inventory delta.
5. Client updates UI and plays a confirmation effect.

## Rounds And Match State

- Model match flow as explicit states: Lobby, Countdown, Playing, Results.
- One server module owns transitions and timers.
- Broadcast state changes; clients react with UI and camera work.
- Handle late joiners by sending current state on request or on join.
- Handle players leaving mid-round without breaking team counts.

## Performance Boundaries

- Keep per-frame client work small and pooled where possible.
- Do not fire remotes every frame; batch or throttle updates.
- Stream large maps and keep workspace part counts intentional.
- Profile with the developer console before optimizing blindly.

## Quality Checks

- A new contributor can find where a feature lives in under a minute.
- No client script can grant itself currency, items, or wins.
- Every remote handler validates input and has a cooldown.
- Systems can be disabled individually for debugging.
- Joining mid-round, leaving mid-round, and respawning all behave.
- Server shutdown saves data through `BindToClose` handling.

## Common Pitfalls

- Putting game logic in LocalScripts because it was faster to test.
- Giant shared modules that every system requires for unrelated reasons.
- RemoteFunctions for actions that should never yield the client.
- Duplicating config values on client and server until they drift.
- Hidden dependencies through globals or `_G`.
- Building for one player and discovering multiplayer bugs at launch.

## Planning Template

For each new system, write down: purpose, owner side, public API,
remotes used, data stored, dependencies, and failure behavior.
If you cannot fill that in, the design is not ready to code yet.
