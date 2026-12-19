---
name: roblox-retention-funnel-analysis
description: Find where new players drop off with funnel events from join to core loop.
---

# Roblox Retention Funnel Analysis

Find where new players drop off with funnel events from join to core loop.

## When to use

Use funnel analysis when many players join but few reach the fun part.

- Join to tutorial complete to first reward to day-2 return.
- Genre-specific milestones: first race, first hatch, first win.
- Comparing funnels before and after an update.

## Workflow

1. Define 5 to 8 funnel steps matching your core loop.
2. Log each step once per player with a custom analytics event.
3. Segment by device type and new versus returning players.
4. Compute step-to-step conversion and find the biggest cliff.
5. Watch session replays or playtest the cliff step specifically.
6. Fix one cliff at a time: shorten, teach, or reward earlier.
7. Re-measure with the same definitions for a fair comparison.
8. Set a target conversion per step based on genre norms.

## Quality checks

- Every funnel step fires exactly once per player.
- The biggest drop-off step is identified with data, not vibes.
- Changes move the targeted step's conversion.
- Device segments reveal mobile-specific friction.

## Pitfalls

- Too many events drown the signal and hit analytics limits.
- Measuring only averages hides new-player cliffs.
- Changing definitions mid-test invalidates comparisons.
- Vanity metrics like total joins do not diagnose retention.

## Server authority

Analytics events are logged server-side where possible so counts stay trustworthy.
