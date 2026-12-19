---
name: browser-profile-corruption-recovery
description: Recover a corrupted browser profile while preserving bookmarks, passwords, and sessions.
---

# Browser Profile Corruption Recovery

Crashes, missing bookmarks, and reset settings often mean profile damage, not a broken browser install.

## When to use

- Browser opens to a blank or reset state
- Bookmarks or history disappeared
- Extensions keep disabling themselves

## Workflow

1. Check whether a second profile was created accidentally.
2. Sign in to browser sync and let it restore before manual fixes.
3. Back up the profile folder before changing anything.
4. Test with extensions disabled to isolate a bad add-on.
5. Create a fresh profile and import bookmarks and passwords selectively.
6. Check disk health if corruption repeats across apps.
7. Keep sync enabled so the next recovery is automatic.

## Quality checks

- Bookmarks and passwords restored and verified.
- Browser stable across restarts.
- Profile backup saved before experiments.

## Pitfalls

- Deleting the profile folder as a first step.
- Installing cleaner tools that wipe browser data.
- Assuming sync restored everything without checking counts.

## Worked example

Example: bookmarks reappeared after switching back to the original profile; the browser had created a new one after a crash.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
