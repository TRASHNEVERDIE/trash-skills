---
name: linux-disk-space-triage
description: Find what filled a Linux disk using safe, read-only inspection before deleting anything.
---

# Linux Disk Space Triage

A full root filesystem breaks logins and databases. Find the growth first; deletion without diagnosis repeats.

## When to use

- No space left on device errors
- Services failing after months of fine operation
- Disk usage alert from monitoring

## Workflow

1. Check filesystem usage and inode usage separately; either can fill first.
2. Walk the largest directories from the root with a disk usage summary.
3. Inspect journal and log sizes; a runaway service can write gigabytes.
4. Look for deleted-but-open files held by a process after log rotation.
5. Check container images, old kernels, and package caches.
6. Review home directories and downloads on shared machines.
7. Truncate or rotate logs properly and fix the noisy service, not just the symptom.

## Quality checks

- Largest consumers named with sizes.
- Free space restored with headroom, not just a few megabytes.
- Root cause fixed so the disk does not refill this week.

## Pitfalls

- Deleting files in system directories by guesswork.
- Removing database files to free space.
- Ignoring inodes when millions of tiny files are the problem.

## Worked example

Example: a debug log grew to 40 GB; fixing the log level and rotating it restored the server permanently.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
