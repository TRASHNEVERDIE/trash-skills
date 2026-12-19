---
name: roblox-ability-cooldown-server-clock
description: Implement ability cooldowns measured on the server clock so clients cannot reset or shorten them.
---

# Roblox Ability Cooldown Server Clock

Cooldowns are economy. If the client owns the timer, the client owns the ability.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Abilities, potions, or tools have reuse timers
- Players report cooldowns desyncing after lag spikes
- UI needs a smooth radial cooldown sweep
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Store readyAt on the server.** Save `os.clock()`-based or server-time timestamps per player per ability in a server table.
   Test it with two Studio players so replication gaps show up immediately.
2. **Check before casting.** Reject the cast if now < readyAt; return remaining time so the client can resync its UI.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Send duration, not authority.** Tell the client the cooldown length for display; never accept a client 'cooldown finished' message.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Handle death and respawn rules.** Decide per ability whether death clears, pauses, or preserves the timer, and encode it in config.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Persist long cooldowns.** Daily or hourly timers belong in the profile with unix timestamps, not session memory.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Tune with haste modifiers.** Apply cooldown reduction at cast time and clamp to a minimum so stacking cannot reach zero.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Spamming the cast remote during cooldown never triggers the effect.
- UI sweep matches server readiness within a frame or two.
- Rejoining does not reset a persisted long cooldown.
- Cooldown reduction stacking stops at the designed floor.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Counting down with task.wait on the client and trusting its completion.
- Using tick() comparisons across server and client clocks interchangeably.
- Resetting all cooldowns on respawn by accident when clearing character state.
- Forgetting to clear per-player tables on PlayerRemoving, leaking memory.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
