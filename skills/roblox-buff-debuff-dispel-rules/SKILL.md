---
name: roblox-buff-debuff-dispel-rules
description: Design buff and debuff stacking, refresh, and dispel rules that stay predictable.
---

# Roblox Buff Debuff Dispel Rules

Status rules nobody wrote down become exploits everybody finds.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Multiple sources apply the same buff
- Cleanses remove some effects but not others
- Buffs persist through death or zone changes selectively
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Categorize every effect.** Buff/debuff, magic/physical, dispel priority, and whether it survives death.
   Test it with two Studio players so replication gaps show up immediately.
2. **Pick a stacking rule per effect.** Stack count, refresh duration, replace if stronger, or independent instances — one per effect.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Cap stacks and duration.** Hard caps prevent infinite scaling from many appliers.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Order dispels explicitly.** Cleanse removes highest-priority debuff first; document what is undispellable.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Recompute stats from sources.** Derived stats recalculate from active effects; never add/subtract incrementally.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Show remaining time honestly.** UI timers come from server end-times, refreshed on reapply.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Applying the same buff from two players follows the documented rule.
- Dispel removes effects in the designed order every time.
- Stats return exactly to base when all effects expire.
- Death clears precisely the effects marked non-persistent.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Incrementally adding and subtracting stat modifiers, drifting over time.
- Letting clients declare their own active buffs.
- Uncapped stacking from area effects with many appliers.
- Hidden undispellable effects that frustrate counterplay.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
