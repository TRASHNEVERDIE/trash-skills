---
name: roblox-crop-offline-growth
description: Grow crops over real time, including while players are offline.
---

# Roblox Crop Offline Growth

Grow crops over real time, including while players are offline.

## When to use

Use timestamp-based growth for farming games where returning to ripe crops drives retention.

- Plant, water, harvest cycles across sessions.
- Growth stages shown by swapping models.
- Withering if unharvested too long.

## Workflow

1. Store plantedAt timestamps and crop type per plot in the profile.
2. Compute growth stage from elapsed server time on load and on tick.
3. Use os.time on the server; never trust client clocks.
4. Swap stage models or scale plants as thresholds pass.
5. Apply watering as a growth-rate multiplier with its own timestamp.
6. Cap offline progress at maturity so crops wait for harvest.
7. Decide wither rules and warn players before loss.
8. Batch plot updates; only recompute plots near stage changes.

## Quality checks

- Crops planted yesterday are mature on return.
- Changing device clock does not accelerate growth.
- Stage visuals match computed growth exactly.
- Harvest yields match crop definitions.

## Pitfalls

- Per-second updates for hundreds of plots waste performance.
- Storing growth as a counter breaks when servers restart.
- Withering without warning feels like theft.
- Plot ownership must be checked before planting or harvesting.

## Server authority

Planting, growth, and harvest yields are all resolved with server time and ownership checks.
