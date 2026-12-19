---
name: roblox-error-telemetry-crash-reporting
description: Collect Luau errors and telemetry to find live bugs players never report.
---

# Roblox Error Telemetry Crash Reporting

Players quit over bugs they never describe. Telemetry is your bug report inbox.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Live game with silent script errors
- Updates need health monitoring
- Performance regressions go unnoticed
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Hook LogService errors.** Capture MessageOut errors with stack traces, throttled and deduplicated.
   Test it with two Studio players so replication gaps show up immediately.
2. **Tag with context.** Place version, server id, player count, and recent action accompany each error.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Count, do not flood.** Aggregate identical errors; alert on rate spikes after updates.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Track key funnels.** Tutorial completion, first purchase, session length reveal silent breakage.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Respect privacy.** No chat content or personal data in telemetry payloads.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Review after every update.** Error dashboard check is part of the release checklist.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- New errors after an update are visible within an hour.
- Top errors by count drive fix priority.
- Telemetry contains no personal data.
- Funnel drops trigger investigation.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Printing errors only to server output nobody reads.
- Logging every error occurrence without dedup.
- Collecting data nobody reviews.
- Client-reported errors trusted without sanitization.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
