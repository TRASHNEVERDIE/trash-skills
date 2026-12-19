---
name: windows-update-failure-recovery
description: Recover from stuck or failing Windows updates without losing files or reinstalling blindly.
---

# Windows Update Failure Recovery

Update error codes point to specific causes: disk space, corrupted cache, drivers, or pending reboots.

## When to use

- Update stuck at a percentage for hours
- Same error code returns every attempt
- Update loop after restart

## Workflow

1. Note the exact error code and update KB number before changing anything.
2. Check free disk space; feature updates need substantial working room.
3. Restart once cleanly and retry before deeper fixes.
4. Run the built-in update troubleshooter and read its result.
5. Pause updates for a week if a known bad update is widely reported.
6. Clear the update download cache only after stopping the update service properly.
7. Check device manager for a failing driver blocking the upgrade.
8. As a last step, use in-place repair install keeping files and apps.

## Quality checks

- Update completes or a specific blocker is identified.
- Personal files untouched throughout.
- System restore point exists before major repair steps.

## Pitfalls

- Deleting system folders by hand from random forum posts.
- Forcing updates on a nearly full disk.
- Reinstalling Windows for a single failed cumulative update.

## Worked example

Example: error 0x800f0922 traced to low free space in a small partition; freeing 25 GB let the update finish.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
