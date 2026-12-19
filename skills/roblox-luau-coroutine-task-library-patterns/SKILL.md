---
name: roblox-luau-coroutine-task-library-patterns
description: Use Luau task library and coroutines correctly for delays, cancellation, and cleanup.
---

# Roblox Luau Coroutine Task Library Patterns

task.spawn, task.defer, and task.delay differ in ways that bite. Pick deliberately.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Delayed abilities, respawn timers, staged events
- Loops that must stop when objects die
- Legacy wait/spawn code being modernized
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Prefer task over legacy globals.** task.wait resumes precisely; legacy wait throttles and drifts.
   Test it with two Studio players so replication gaps show up immediately.
2. **Spawn for immediate, defer for later.** task.spawn runs now until first yield; task.defer queues after current resumption.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Make loops cancellable.** Check a token or connection state each iteration; store thread handles to cancel.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Tie lifetimes to instances.** Destroying signals or Maid-style cleanup stop loops tied to dead objects.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Avoid yielding in atomic sections.** Never yield between checking and spending currency.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Handle errors in threads.** pcall inside spawned threads so one failure does not silently kill a system.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Timers fire at designed times without drift.
- Loops stop when their owner is destroyed.
- No yield occurs inside transaction critical sections.
- Thread errors are logged, not silent.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Legacy wait() in timing-critical combat code.
- Infinite loops with no cancellation path.
- Yielding between balance check and deduction.
- Spawning threads per frame instead of reusing loops.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
