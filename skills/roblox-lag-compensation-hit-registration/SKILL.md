---
name: roblox-lag-compensation-hit-registration
description: Compensate for latency in hit registration while keeping victims' cover meaningful.
---

# Roblox Lag Compensation Hit Registration

Hit registration fairness is a dial between shooter and victim. Set it deliberately.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- PvP shooting or melee with varied ping
- Hit disputes dominate feedback
- Ranked modes need consistent rules
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Measure ping distribution.** Design compensation around your actual player ping percentiles.
   Test it with two Studio players so replication gaps show up immediately.
2. **Rewind within a cap.** Historical hitboxes up to a fixed ms limit; beyond that, victim wins.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Favor the shooter slightly.** Hitscan favors shooter within cap; melee favors victim on dodge timing.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Show hit feedback honestly.** Hitmarkers confirm server-validated hits, not client guesses.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Separate ranked rules.** Ranked may cap compensation tighter; communicate it in mode description.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Review death-behind-cover clips.** Sample replays to tune the cap against real frustration.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- On-target shots register at typical ping.
- Deaths long after reaching cover are rare.
- Hitmarkers match server decisions.
- Compensation cap is documented and consistent.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Unlimited rewind making cover useless.
- Client-side hit declaration.
- Compensating melee and hitscan identically.
- No feedback distinguishing hit, miss, and rejected shot.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
