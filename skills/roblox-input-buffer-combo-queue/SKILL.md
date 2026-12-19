---
name: roblox-input-buffer-combo-queue
description: Buffer player inputs so combos and actions feel responsive without executing early.
---

# Roblox Input Buffer Combo Queue

Buffering is the difference between 'the game ate my input' and fluid combos.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Combo attacks chain on timed presses
- Jump or dodge pressed slightly early should still work
- Animation locks block inputs briefly
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Timestamp every buffered input.** Store action and press time; expire entries after ~150-250 ms.
   Test it with two Studio players so replication gaps show up immediately.
2. **Consume at legal moments.** When the current action reaches its cancel window, pop the buffered action.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Prioritize by design.** Dodge may override attack in buffer; document the priority order.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Show buffered state subtly.** Optional UI flash confirms the press registered.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Reconcile with server timing.** Send action intent with client timestamp; server validates against its own windows.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Clear buffer on stun.** Hitstun and death flush the queue so stale inputs do not fire after recovery.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Pressing attack slightly before cancel window still chains the combo.
- Inputs older than the buffer window never execute.
- Stun clears buffered actions completely.
- Buffering does not allow actions faster than frame data permits.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Unbounded buffers that replay inputs seconds later.
- Executing buffered actions client-side without server validation.
- Buffering movement keys, causing drift after menus close.
- Different buffer windows per platform with no design reason.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
