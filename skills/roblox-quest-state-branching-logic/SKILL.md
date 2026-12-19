---
name: roblox-quest-state-branching-logic
description: Implement branching quest state with objectives, choices, and server-tracked completion.
---

# Roblox Quest State Branching Logic

Quests are state machines wearing story clothes. Track state, not just a step counter.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Quests branch on player choices
- Objectives include talk, collect, kill, and reach steps
- Quest items must not duplicate or vanish
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Model quest state explicitly.** NotStarted, Active with objective index, ChoicePending, Completed, Failed per quest id.
   Test it with two Studio players so replication gaps show up immediately.
2. **Define objectives as predicates.** Each objective is a checkable condition the server evaluates on relevant events.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Record choices permanently.** Branch decisions save to profile and gate later dialogue and rewards.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Grant rewards once.** Completion flag and reward grant happen in one server transaction.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Handle abandon and retake.** Abandoning clears objective progress but not permanent choice flags, by design.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Sync quest log from server.** Client UI renders server state; it never advances objectives locally.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Rejoining mid-quest restores exact objective progress.
- Branch choices cannot be replayed for both rewards.
- Quest items are removed on completion and cannot be traded.
- Objective counters never exceed their target.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Advancing objectives from client remotes without verification.
- Storing quest progress only in session memory.
- Rewarding before marking completion, allowing double-claim on lag.
- Branch flags that reset when a quest is abandoned.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
