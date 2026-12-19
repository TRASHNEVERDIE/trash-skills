---
name: roblox-inventory-stack-transaction-logic
description: Implement stackable inventory add, remove, split, and merge operations as atomic server transactions.
---

# Roblox Inventory Stack Transaction Logic

Inventory duplication usually starts with a half-applied stack operation. Treat every change as a transaction.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Items stack to a max count per slot
- Crafting consumes partial stacks across slots
- Trading or dropping moves partial quantities
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Model slots explicitly.** Fixed slot array with {itemId, count} or nil; empty is nil, never count zero.
   Test it with two Studio players so replication gaps show up immediately.
2. **Plan before mutating.** Compute a plan: which slots fill or drain and by how much; abort if the plan cannot complete.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Apply atomically.** Mutate only after validation passes, then fire one replication update with the final state.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Define overflow behavior.** Leftover items drop to the ground, mail to the player, or block pickup — pick one and document it.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Guard re-entrancy.** Lock the player's inventory during a transaction so two remotes cannot interleave mutations.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Log every delta.** Record item, quantity, source, and resulting balance for later duplication audits.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Adding 250 arrows to 64-max stacks fills exactly four slots.
- Failed crafts consume nothing, even partial ingredients.
- Rapid double-clicks never duplicate or delete a stack.
- Client display always matches the server slot array after each op.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Removing items slot-by-slot and erroring halfway through.
- Letting the client specify resulting counts instead of requested actions.
- Allowing count zero or negative stacks to persist in saves.
- Splitting stacks without checking destination slot capacity.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
