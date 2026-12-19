---
name: termux-cron-scheduled-scripts
description: Schedule recurring Termux scripts with cronie or termux-job-scheduler, handling wake locks and Android background limits.
---

# Termux Cron Scheduled Scripts

Android aggressively stops background work. Scheduled Termux jobs need the right scheduler and realistic expectations about timing.

## When to use

- Daily backups, log rotation, or data sync from a phone
- Periodic checks that notify only when something changes
- Housekeeping scripts for downloads and caches

## Key concepts

- cronie crontab inside Termux
- termux-job-scheduler for Android JobScheduler integration
- termux-wake-lock and battery optimisation exemptions
- Idempotent scripts with locking via flock

## Workflow

1. Decide cronie versus job scheduler: exact-ish timing versus battery-friendly deferral
2. Make the script idempotent and safe to run twice or after a missed slot
3. Add a lock file so overlapping runs cannot corrupt output
4. Log start, end, and exit code with timestamps to a rotating log
5. Exempt Termux from battery optimisation if timing matters, understanding the cost
6. Test by scheduling one minute ahead and locking the phone
7. Handle no-network runs by queueing work instead of failing loudly

## Quality checks

- Jobs run on schedule with the phone locked and idle
- Missed runs catch up or skip cleanly without duplicate side effects
- Logs show successes and failures with reasons
- Battery usage stays acceptable over a week of runs

## Pitfalls

- Expecting cron precision while Android dozes the device
- Scripts that assume network or unlocked storage is always available
- No locking, so a slow run overlaps the next scheduled run
- Silent failures because output went nowhere
