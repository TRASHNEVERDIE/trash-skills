---
name: automation-scripts
description: Automate repetitive tasks with scheduled scripts, file handling, and simple reports.
---

# Automation Scripts

Automation pays off when a task repeats weekly: renaming exports, summarising sales,
reminding yourself. Automate the boring; keep humans approving anything public or
financial.

## When to use

- Renaming and organising downloaded files regularly
- Generating daily or weekly summary reports
- Sending yourself reminders or digests
- Syncing folders between phone and PC

## Workflow

1. **Pick a task you already do manually.**
   Automate a proven routine, not a hypothetical one.
2. **Write the manual steps down.**
   Each step becomes a function; note decisions only a human should make.
3. **Make it idempotent.**
   Running twice produces the same result as running once; skip already-done items.
4. **Add dry-run and logging.**
   Preview changes, log timestamps, counts, and failures to a file.
5. **Handle failures loudly.**
   Notify yourself on error; silent failure is worse than no automation.
6. **Schedule appropriately.**
   Cron, Task Scheduler, or Termux jobs; avoid peak times and respect platform rules.
7. **Keep credentials out of code.**
   Environment variables or OS keychain; least-privilege accounts for automation.
8. **Review monthly.**
   Check logs, update for changed formats, delete automations you no longer need.

## Quality checks

- [ ] A failed run alerts you instead of pretending success
- [ ] Re-running after a crash does not duplicate work
- [ ] Logs show what changed, when, and why
- [ ] You can disable the automation in one step

## Pitfalls

- Automating actions on accounts you do not own
- Bulk messaging or posting that violates platform rules
- No backup before a script moves or deletes files
- Scheduling so aggressively it looks like abuse to a service
