---
name: roblox-luau-table-serialization-safety
description: Design safe, versioned serialization for nested Luau tables sent to DataStores and remotes.
---

# Roblox Luau Table Serialization Safety

Serialization bugs quietly corrupt saves. Define what may cross a boundary before you encode anything.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Persisting nested inventories, settings, or quest flags
- Sending structured payloads through RemoteEvents
- Migrating an old save shape to a new one
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Whitelist the schema.** List allowed keys, types, and max lengths; reject unknown fields instead of storing them verbatim.
   Test it with two Studio players so replication gaps show up immediately.
2. **Strip non-serializable values.** Convert Vector3/CFrame/Color3 to plain number arrays; never store Instances, functions, or userdata.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Bound size and depth.** Cap nesting depth, array length, and string length so one payload cannot bloat a DataStore key.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Add a version field.** Stamp `v = 2` at the root and write a migrator for every older version you still support.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Validate on decode.** Type-check every field after loading; fall back to defaults per-field, not whole-profile resets.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Round-trip test.** Encode then decode sample profiles in Studio and diff them before shipping the schema.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- A profile with max-size inventory stays well under DataStore limits.
- Corrupted or hand-edited data loads as defaults, not errors.
- Old-version saves migrate without losing currency or items.
- No Instance references appear anywhere in encoded output.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Storing tables with mixed array/dictionary keys, which encode unpredictably.
- Trusting client-sent tables without re-validating types and ranges on the server.
- Renaming a field without a migrator and wiping player progress.
- Using JSON encoding for data that needs NaN or infinite values preserved.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
