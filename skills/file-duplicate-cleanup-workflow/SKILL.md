---
name: file-duplicate-cleanup-workflow
description: Remove duplicate files safely using hashes and review, keeping the best copy of each.
---

# File Duplicate Cleanup Workflow

Duplicate finders match names or content; only content hashes are trustworthy, and deletions need a review step.

## When to use

- Drive full of copied folders from old backups
- Same photos in five places with different names
- Preparing an archive to move to new storage

## Workflow

1. Back up or snapshot before any bulk deletion.
2. Scan by content hash, not filename or size alone.
3. Group duplicates and keep the copy in the most organized location.
4. Prefer keeping originals over edited or compressed copies where both exist.
5. Move candidates to a holding folder for two weeks instead of deleting outright.
6. Exclude system and application folders from the scan.
7. Record space reclaimed and where the kept copies live.

## Quality checks

- No unique file deleted; holding period passed cleanly.
- Kept copy is the highest quality version.
- Folder structure simpler after cleanup than before.

## Pitfalls

- Deleting by name match, which kills different files sharing a name.
- Cleaning duplicates inside app libraries that manage their own files.
- Skipping the holding folder to save time.

## Worked example

Example: hashing found 60 GB of true duplicates across three backup folders while sparing edited versions with the same names.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
