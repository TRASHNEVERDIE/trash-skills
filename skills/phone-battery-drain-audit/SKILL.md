---
name: phone-battery-drain-audit
description: Find what is actually draining a phone battery using built-in stats before replacing hardware.
---

# Phone Battery Drain Audit

Most sudden drain is an app, a weak signal, or a stuck sync, not a dying battery. Stats beat guesses.

## When to use

- Battery percentage falls fast with light use
- Phone feels warm in a pocket
- Drain started after an update or new app

## Workflow

1. Charge to 100 percent, use normally for a day, then open battery usage stats.
2. Rank apps by drain and flag anything high that was barely opened.
3. Check signal strength history; hunting for signal in weak coverage drains fast.
4. Review location, background refresh, and notification load for top offenders.
5. Check battery health percentage where the OS reports it; below about 80 percent suggests wear.
6. Update or reinstall a misbehaving app and clear its cache.
7. Retest for a day and compare screen-on time, not just percentage.

## Quality checks

- Top drain source identified with numbers.
- Screen-on time compared across two similar days.
- Battery health checked before paying for a replacement.

## Pitfalls

- Installing booster or cleaner apps that drain more than they save.
- Judging by one hour of use after a major OS update.
- Replacing the battery when a single app was looping sync.

## Worked example

Example: a shopping app using 31 percent in background was fixed by restricting its background activity, restoring a full day of use.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
