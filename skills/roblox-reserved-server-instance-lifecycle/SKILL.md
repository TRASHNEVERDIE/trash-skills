---
name: roblox-reserved-server-instance-lifecycle
description: Manage reserved server lifecycles: creation, population, shutdown, and cleanup.
---

# Roblox Reserved Server Instance Lifecycle

Reserved servers are powerful and easy to leak: empty instances running forever.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Private matches, dungeons, or housing instances
- Instances should close when empty
- Players rejoin in-progress instances
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Create with purpose metadata.** Teleport data carries mode, owner, and expiry so the instance knows its job.
   Test it with two Studio players so replication gaps show up immediately.
2. **Track population server-side.** Player count drives idle timers; zero players starts shutdown countdown.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Grace period for rejoins.** Disconnected players get a window to return before instance closes.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Save state before shutdown.** Instance results write to DataStores before the last player leaves.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Prevent instance farming.** Rate-limit creation per player; reuse instances where possible.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Handle creation failures.** TeleportService errors surface a retry, not a stuck loading screen.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Empty instances shut down within the designed window.
- Rejoining within grace returns to the same instance.
- Match results persist even if everyone leaves at once.
- Instance creation cannot be spammed.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Instances with no idle shutdown running indefinitely.
- State saved only when a specific player leaves.
- Teleport data trusted without server-side validation.
- No feedback when reserved server creation fails.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
