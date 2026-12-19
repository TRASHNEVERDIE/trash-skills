---
name: corrupted-zip-archive-recovery
description: Recover usable files from corrupted ZIP archives and verify what could not be saved.
---

# Corrupted Zip Archive Recovery

A damaged ZIP often loses only some entries. Salvage tools and partial extraction beat starting over.

## When to use

- Archive will not open or extraction stops midway
- Downloaded file fails its checksum
- Old backup archive reports errors

## Workflow

1. Keep the original archive untouched and work on a copy.
2. Check file size against the source; truncated downloads are the commonest cause.
3. Try listing contents to see whether the central directory is readable.
4. Extract entry by entry so one bad file does not block the rest.
5. Use repair options in archive tools to rebuild the directory.
6. Verify recovered files open correctly, especially documents and databases.
7. Re-download from source when possible and compare checksums.

## Quality checks

- Recovered files verified by opening them.
- Unrecoverable entries listed honestly.
- Original archive preserved until recovery is confirmed.

## Pitfalls

- Overwriting the only copy during repair attempts.
- Assuming extracted means intact without opening files.
- Running unknown recovery tools from ad-filled download sites.

## Worked example

Example: a 2 GB archive with a damaged directory yielded all but two files through entry-by-entry extraction.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
