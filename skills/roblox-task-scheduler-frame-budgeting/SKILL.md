---
name: roblox-task-scheduler-frame-budgeting
description: Budget per-frame work in Luau so heavy systems spread across frames instead of spiking.
---

# Roblox Task Scheduler Frame Budgeting

One 50 ms frame feels worse than five 10 ms frames. Spread the work.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- AI, pathfinding, or generation spikes frame time
- Many systems update every heartbeat
- Mobile devices stutter under load
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Measure system costs.** MicroProfiler or manual timers rank systems by frame share.
   Test it with two Studio players so replication gaps show up immediately.
2. **Assign millisecond budgets.** Each heavy system gets a slice; work queues carry over to next frame.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Prioritize visible work.** Near-player AI and effects run first; distant work defers.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Use task.defer and queues.** Chunk long loops, yielding between chunks with budget checks.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Degrade gracefully.** Under sustained overload, reduce tick rates before dropping frames.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Keep input and camera unbudgeted.** Responsiveness-critical work never waits in a queue.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Frame time stays under target during worst-case load.
- Queued work completes within acceptable latency.
- Distant systems degrade before nearby ones.
- No single system can monopolize a frame.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Running full AI for all NPCs every heartbeat.
- Budgeting by item count instead of measured time.
- Yielding inside physics-critical code paths.
- Ignoring server frame budget while fixing client.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
