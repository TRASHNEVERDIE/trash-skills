---
name: roblox-luau-scripting
description: Write clean, typed, maintainable Luau for your own Roblox Studio games.
---

# Roblox Luau Scripting

Use this skill when writing, reviewing, or refactoring Luau code for a game
you own and build in Roblox Studio. It covers style, typing, services,
events, and safe patterns for everyday gameplay code.

## When To Use

- Adding a new gameplay feature, tool, NPC behavior, or UI controller.
- Refactoring a long script into smaller, testable modules.
- Fixing nil errors, race conditions, or memory leaks.
- Reviewing code before publishing an update.

Do not use it for code meant to run outside your own game. All examples
assume Studio, a published place you control, and normal client/server rules.

## Core Principles

- Prefer clarity over cleverness. Future you should understand it in a minute.
- One script, one job. Split unrelated logic into separate ModuleScripts.
- Validate on the server. The client is for input and presentation.
- Fail loudly in Studio, fail gracefully in live servers.
- Avoid magic numbers. Name constants at the top of the file.

## Workflow

1. Define the feature in one sentence and list its inputs and outputs.
2. Decide where it runs: server Script, client LocalScript, or shared module.
3. Sketch the data shape first, for example a table type for player state.
4. Write the smallest version that works in a test place.
5. Add type annotations to public functions and module returns.
6. Test with one player, then with two players in a local server.
7. Check the output window for warnings before committing the change.

## Style Guide

- Use PascalCase for services, classes, and exported types.
- Use camelCase for local variables and functions.
- Use UPPER_SNAKE_CASE only for true constants.
- Indent with tabs, as Studio defaults, and keep lines reasonably short.
- Name booleans as questions: `isAlive`, `hasKey`, `canJump`.
- Prefer `local` everywhere. Never create accidental globals.
- Use `task.wait`, `task.spawn`, and `task.delay` instead of legacy calls.
- Use `Instance.new` sparingly; clone templates from ServerStorage instead.

## Typing

Enable strict mode at the top of important modules:

```lua
--!strict
local PlayerData = {}
export type Profile = {
    coins: number,
    level: number,
    unlocked: { [string]: boolean },
}
return PlayerData
```

- Annotate function parameters and return values in shared modules.
- Use optional types `T?` only when nil is a real, handled case.
- Avoid `any` as a shortcut; narrow unknown remote arguments instead.

## Services And Instances

- Get services once at the top with `game:GetService`.
- Use `WaitForChild` for replicated objects that may load late.
- Use `FindFirstChild` when absence is expected and handled.
- Never assume a character exists; listen to `CharacterAdded`.
- Store references, but disconnect connections when objects are destroyed.

Example pattern:

```lua
local Players = game:GetService("Players")
local function onCharacter(player: Player, character: Model)
    local humanoid = character:WaitForChild("Humanoid") :: Humanoid
    humanoid.Died:Connect(function()
        -- handle respawn state here
    end)
end
Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function(character)
        onCharacter(player, character)
    end)
end)
```

## Events And Loops

- Prefer events over polling loops when an event exists.
- If you must loop, use a clear interval and a stop condition.
- Debounce touch and click handlers to avoid duplicate firing.
- Clean up `Heartbeat` and `RenderStepped` connections on removal.
- Use `CollectionService` tags for groups of similar objects.

## Error Handling

- Wrap risky external calls, such as DataStore requests, in `pcall`.
- Log context with `warn`, including player name and feature name.
- Never silently swallow an error that affects player progress.
- Return success flags from save functions so callers can retry.

## Quality Checks

- No output errors during a full play session in Studio.
- Works after respawn, after rejoin, and with a second player.
- No connections left running after the object is destroyed.
- Functions do one thing and fit on one screen where practical.
- All remote arguments are type-checked on the server.
- Comments explain why, not what the next line obviously does.

## Common Pitfalls

- Using `wait()` and `spawn()`, which are deprecated and imprecise.
- Assuming `player.Character` exists at join time.
- Storing authoritative values only on the client.
- Creating instances every frame instead of pooling or reusing them.
- Long scripts that mix UI, data, and gameplay in one file.
- Forgetting to handle players who leave mid-operation.
- Comparing floating point numbers with exact equality.

## Small Refactor Checklist

- Extract repeated blocks into a named local function.
- Move shared constants into a config module.
- Rename vague variables like `data`, `thing`, and `temp2`.
- Delete dead code instead of commenting it out forever.
- Add a short header comment: purpose, owner system, dependencies.
