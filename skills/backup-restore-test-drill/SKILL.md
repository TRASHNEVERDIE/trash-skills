---
name: backup-restore-test-drill
description: Test that backups actually restore, on a schedule, before a real disaster demands it.
---

# Backup Restore Test Drill

Untested backups are hopes. A restore drill proves files, permissions, and passwords all work.

## When to use

- Backup runs nightly but has never been restored
- New backup system just installed
- Important project depends on one drive

## Workflow

1. Pick a representative set: documents, photos, and one application file.
2. Restore to a separate folder or spare device, never over the originals.
3. Open restored files and check dates and completeness.
4. Time the restore to know realistic recovery duration.
5. Test account access: backup encryption password and 2FA.
6. Record drill date, scope, and any failures.
7. Fix failures and repeat the drill within a week.

## Quality checks

- Restored files open and match originals.
- Recovery time measured and acceptable.
- Credentials proven to work.

## Pitfalls

- Restoring over live data as the test.
- Testing one tiny text file and declaring victory.
- Keeping the only backup copy beside the computer.

## Worked example

Example: a drill revealed backups excluded a key folder for months; fixing the selection took five minutes.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
