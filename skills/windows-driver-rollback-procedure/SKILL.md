---
name: windows-driver-rollback-procedure
description: Roll back a bad Windows driver cleanly and stop Windows reinstalling it immediately.
---

# Windows Driver Rollback Procedure

A fresh driver that breaks audio, Wi-Fi or display should be rolled back, then pinned until a fixed version ships.

## When to use

- Device broke right after an update
- Audio, Wi-Fi or display regressed
- Windows keeps reinstalling the bad version
- You need the older driver for stability

## Workflow

1. **Confirm timing.**
   Check update history to tie the breakage to a specific driver version.
2. **Create a restore point.**
   Snapshot before driver surgery so retreat is one click.
3. **Roll back in Device Manager.**
   Use Roll Back Driver if offered; note the version you return to.
4. **Install maker package if needed.**
   If rollback is greyed out, install the previous version from the device maker.
5. **Pause the bad update.**
   Hide or pause that driver update so Windows does not reinstall it overnight.
6. **Test the device thoroughly.**
   Exercise sleep, wake and the original failing scenario.
7. **Watch for fixed releases.**
   Check maker notes monthly; unpin when a corrected version appears.
8. **Record versions.**
   Log bad and good version numbers for future updates.

## Quality checks

- [ ] Device works on the older driver through sleep cycles
- [ ] Bad version is blocked from auto-reinstall
- [ ] Restore point exists from before the change
- [ ] Good/bad versions documented

## Pitfalls

- Letting Windows Update undo the rollback nightly
- Downloading drivers from random driver sites
- Rolling back without a restore point
- Forgetting to unpin when a fix ships
