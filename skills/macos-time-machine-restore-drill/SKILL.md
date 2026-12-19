---
name: macos-time-machine-restore-drill
description: Prove a Time Machine backup actually restores files, and rehearse full recovery steps.
---

# Time Machine Restore Drill

An untested backup is a hope. A ten-minute drill restoring real files turns it into a plan.

## When to use

- Backup drive has run for years untested
- New Mac migration is coming
- Disk space on backup drive is nearly full
- You rely on one backup copy only

## Workflow

1. **Check last backup time.**
   Confirm a successful backup completed recently, not just attempted.
2. **Restore a test file.**
   Enter Time Machine, pick an older version of a real document, restore to a test folder.
3. **Verify content.**
   Open the restored file and confirm it is the expected version, not corrupt.
4. **Check backup exclusions.**
   Review excluded folders so nothing vital is silently skipped.
5. **Estimate full-restore time.**
   Note backup size and connection speed; wired beats Wi-Fi for full restores.
6. **Add a second copy.**
   Keep an offsite or cloud copy so theft or fire cannot take both.
7. **Label and rotate drives.**
   If rotating two drives, label them and store one away from the Mac.
8. **Calendar the drill.**
   Repeat quarterly and before major macOS upgrades.

## Quality checks

- [ ] A real file restored and opened successfully
- [ ] Exclusions reviewed and intentional
- [ ] Second copy exists away from the machine
- [ ] Drill date recorded with next one scheduled

## Pitfalls

- Assuming green ticks mean restorable data
- One backup drive beside the laptop as sole copy
- Excluding the folder that mattered most
- First restore attempt during an actual disaster
