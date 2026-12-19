---
name: ram-memory-error-testing-plan
description: Test RAM methodically to confirm or rule out memory errors behind random crashes.
---

# Ram Memory Error Testing Plan

Random blue screens and corrupted files can be RAM, but testing takes hours. Plan it so results are conclusive.

## When to use

- Crashes with varying error codes
- Files corrupt without explanation
- New RAM installed and stability dropped

## Workflow

1. Note crash codes and whether they change between incidents.
2. Reseat memory sticks and check they click fully into slots.
3. Run the OS memory diagnostic for a quick first pass.
4. Boot a dedicated memory tester and run at least four full passes overnight.
5. If errors appear, test one stick at a time to find the faulty module.
6. Check BIOS memory speed settings; aggressive profiles cause errors on some kits.
7. Retest at standard speeds before declaring hardware dead.

## Quality checks

- Tester completes multiple passes with zero errors, or faulty stick isolated.
- Crash frequency compared before and after the change.
- Memory settings recorded in BIOS.

## Pitfalls

- Running one quick pass and declaring RAM healthy.
- Mixing mismatched sticks and blaming the brand.
- Ignoring that overclocked memory profiles void stability assumptions.

## Worked example

Example: overnight testing found errors on one of two sticks; replacing that module ended months of random crashes.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
