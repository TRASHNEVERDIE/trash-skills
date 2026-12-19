---
name: roblox-anti-duplication-transaction-audit
description: Audit item and currency transactions to detect and reverse duplication exploits.
---

# Roblox Anti Duplication Transaction Audit

Duplication is discovered by players before developers. Audit trails let you find and fix the hole.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Trading, dropping, or mail moves valuable items
- A dupe bug is suspected or confirmed
- Support must restore or remove items fairly
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Log every valuable transfer.** Giver, receiver, item, quantity, source system, timestamp, resulting balances.
   Test it with two Studio players so replication gaps show up immediately.
2. **Give items unique ids.** Rare items carry instance ids so copies are detectable.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Reconcile totals daily.** Sum of an item across profiles should change only by designed sources and sinks.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Freeze, then fix.** On confirmed dupe, disable the transfer path first, patch second, clean third.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Remove dupes by id.** Delete duplicate instance ids, keeping the original owner's copy.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Compensate honest traders.** Players who traded fairly for duped items get a defined remedy.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Any rare item's full ownership history is queryable.
- Total item counts reconcile against sources and sinks.
- Dupe path can be disabled without shutting the game.
- Cleanup removes copies, not originals.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- No transaction logs, making cleanup guesswork.
- Stackable rares with no instance identity.
- Patching the bug but leaving duped stock in circulation.
- Punishing players who unknowingly received dupes.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
