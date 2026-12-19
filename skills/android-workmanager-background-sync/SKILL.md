---
name: android-workmanager-background-sync
description: Schedule reliable deferrable Android background work with WorkManager constraints, backoff, and unique work policies.
---

# Android Workmanager Background Sync

WorkManager is for work that must eventually run even if the app closes, not for instant tasks. Design around constraints and idempotency because the system chooses the exact run time.

## When to use

- Uploading queued photos, logs, or form submissions when connectivity returns
- Periodic cache refresh, database cleanup, or token rotation
- Chained jobs where a download must finish before processing starts

## Key concepts

- OneTimeWorkRequest and PeriodicWorkRequest (minimum 15 minutes)
- Constraints: NetworkType, requiresCharging, requiresDeviceIdle, storage not low
- Unique work with ExistingWorkPolicy.KEEP, REPLACE, or APPEND_OR_REPLACE
- Result.success, Result.retry, and Result.failure from a CoroutineWorker

## Workflow

1. Classify the job: deferrable and guaranteed, or immediate (use a foreground service or coroutine instead)
2. Make the worker idempotent by keying uploads with a client-generated UUID the server can deduplicate
3. Build the request with constraints, input Data under the 10 KB limit, and exponential backoff starting near 30 seconds
4. Enqueue as unique work so repeated taps or app restarts do not create duplicate chains
5. Observe WorkInfo by unique name to show pending, running, or failed state in the UI
6. Handle Result.retry only for transient errors such as timeouts and 5xx responses; fail fast on 4xx
7. Test with the WorkManager test driver and by toggling airplane mode mid-upload

## Quality checks

- Killing and relaunching the app does not lose or duplicate the job
- Airplane mode defers network work and reconnecting resumes it without user action
- Battery settings show no excessive wake locks from overly frequent periodic work
- Logs distinguish retryable failures from permanent ones

## Pitfalls

- Using WorkManager for exact-time alarms; use AlarmManager with exact-alarm permission instead
- Putting large payloads or bitmaps in input Data instead of passing a file URI or row ID
- Returning retry forever on a malformed request, draining battery in a loop
- Forgetting that periodic work timing is inexact and can drift by hours
