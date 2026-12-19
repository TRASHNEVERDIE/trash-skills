---
name: roblox-luau-strict-typing
description: Use Luau strict mode and exported types to catch contract errors in your own Roblox game before runtime.
---

# Roblox Luau Strict Typing

Use Luau strict mode and exported types to catch contract errors in your own Roblox game before runtime.

## When to use

Reach for this when a growing codebase passes tables between modules and nil or wrong-field bugs keep reaching playtests.

- Core data shapes: player profiles, item definitions, ability configs.
- Remote payloads after server validation, typed as narrow structs.
- Shared ModuleScripts used by both server and client code.

## Workflow

1. Add `--!strict` to new modules first; convert leaf utility modules before big services.
2. Define exported types for every cross-module table, e.g. `export type ItemDef = {id: string, price: number}`.
3. Annotate function parameters and returns; let inference handle obvious locals.
4. Replace `any` at boundaries with `unknown`-style checks: validate type, then cast once.
5. Use string literal unions for enums (`type Rarity = "common" | "rare"`) instead of loose strings.
6. Run Studio's type checker and fix errors by category: nilability, then table shape, then generics.
7. Keep a types module free of runtime code so requiring it never creates cycles.
8. Add runtime asserts only where data enters from remotes or DataStores.

## Quality checks

- No new `--!nocheck` files without a dated reason comment.
- Type errors in the Output window are zero on a clean playtest start.
- Renaming a field in a type surfaces every call site that must change.
- Serialized data is validated before it is trusted as a typed value.

## Pitfalls

- Annotating everything slows iteration; type boundaries, not every local.
- Strict mode cannot verify DataStore contents or remote arguments.
- Overly clever generics become unreadable for collaborators.
- Casting with `:: any` everywhere silently defeats the whole exercise.

## Server authority

Types are a development aid, not security: the server still validates every client request at runtime.
