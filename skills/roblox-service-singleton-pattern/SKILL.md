---
name: roblox-service-singleton-pattern
description: Structure server logic as lazily-initialized singleton services with explicit Init and Start phases.
---

# Roblox Service Singleton Pattern

Structure server logic as lazily-initialized singleton services with explicit Init and Start phases.

## When to use

Use this when scripts in ServerScriptService require each other in tangled order and startup races appear.

- Games with 5+ server systems: data, economy, combat, quests, matchmaking.
- Shared state that must exist exactly once per server.
- Systems needing a clean shutdown hook for saving.

## Workflow

1. Create one ModuleScript per service under ServerScriptService/Services.
2. Give each service `Init()` for wiring references and `Start()` for loops and connections.
3. Bootstrap from a single server script that requires all services, inits all, then starts all.
4. Expose methods, not mutable tables; keep internal state in local upvalues.
5. Have services communicate through method calls or a small signal module, not shared globals.
6. Register cleanup with `game:BindToClose` in the data service only, once.
7. Document each service's dependencies at the top of its file.
8. Add a debug command (Studio-only) that lists service states.

## Quality checks

- Starting the server twice in Studio produces identical initialization logs.
- No service requires another inside a function that runs during Init.
- Removing one service fails loudly at bootstrap, not mid-game.
- State cannot be mutated from outside except through methods.

## Pitfalls

- Circular requires return partially-loaded modules; split shared types out.
- Doing heavy work in Init blocks every other service.
- Singletons make unit testing harder; keep pure logic in separate modules.
- A god-service that owns everything recreates the original tangle.

## Server authority

Services run on the server and own authoritative state; clients only receive replicated views.
