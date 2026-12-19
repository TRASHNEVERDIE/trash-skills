---
name: playtest-telemetry-analysis
description: Instrument playtests with telemetry and turn player behavior into design decisions.
---

# Playtest Telemetry Analysis

Instrument playtests with telemetry and turn player behavior into design decisions.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Playtest feedback is anecdotes, not evidence
- Players quit at unknown points
- Balance changes are guesses

## Workflow
1. **Define questions first** — Where do players die, quit, get stuck, or ignore systems; instrument only those.
   Verify this step in a playable build or simulation before moving on.
2. **Event schema** — Session start, level start/end, death cause, purchase, and quit point with timestamps.
   Verify this step in a playable build or simulation before moving on.
3. **Funnels and heatmaps** — Completion funnel per level and death-position heatmaps reveal difficulty spikes.
   Verify this step in a playable build or simulation before moving on.
4. **Segment players** — New versus returning, difficulty chosen, and input type; averages hide problems.
   Verify this step in a playable build or simulation before moving on.
5. **Pair numbers with observation** — Watch five sessions to explain why the graph spikes where it does.
   Verify this step in a playable build or simulation before moving on.
6. **Consent and privacy** — Tell testers what is collected, collect the minimum, and anonymize reports.
   Verify this step in a playable build or simulation before moving on.
7. **Decision log** — Each change cites the metric and the expected effect; verify after the next test.
   Verify this step in a playable build or simulation before moving on.
8. **Avoid vanity metrics** — Total playtime alone says nothing; retention and completion by cohort do.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Every metric answers a stated question
- [ ] Quit and death points are visible per level
- [ ] Changes cite data and are re-measured
- [ ] Tester privacy is respected

## Pitfalls
- Collecting everything, analyzing nothing
- Averaging experts and beginners together
- Changing balance on one loud opinion
- Telemetry that slows the game build

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
