---
name: roblox-behavior-tree-npc-design
description: Design NPC behavior trees in Luau with selector, sequence, and decorator nodes.
---

# Roblox Behavior Tree NPC Design

Behavior trees keep complex NPC logic readable when if-else pyramids collapse.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- NPCs patrol, investigate, chase, attack, and flee
- Designers need to tweak priorities without rewriting code
- Many NPC types share behaviors with different parameters
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Define node contract.** Every node returns Success, Failure, or Running; Running resumes next tick.
   Test it with two Studio players so replication gaps show up immediately.
2. **Compose with selectors and sequences.** Selector tries children until one succeeds; sequence requires all to succeed.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Add decorators for conditions.** Cooldown, range-check, and health-threshold decorators wrap subtrees cleanly.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Keep blackboard state explicit.** Target, lastKnownPosition, alertLevel live in one table the tree reads and writes.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Tick at a budgeted rate.** Distant NPCs tick at 2 Hz, combat NPCs at 10 Hz; stagger ticks across frames.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Make leaves small.** MoveTo, PlayAnim, FireWeapon are leaf actions; decisions live in composites.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- A designer can reorder priorities by rearranging tree data.
- NPC never gets stuck in Running with no progress.
- Flee behavior interrupts combat the frame health crosses threshold.
- Server runs the tree; clients only receive replicated movement.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Hiding state in upvalues scattered across leaf functions.
- Ticking every NPC every frame regardless of distance.
- Letting leaf actions yield inside the tree without Running status.
- Trusting client-reported NPC positions for hit validation.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
