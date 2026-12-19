---
name: macos-login-item-audit
description: Audit macOS login items and background agents to cut slow boots and mystery pop-ups.
---

# Macos Login Item Audit

Years of installers leave helpers behind. Auditing them speeds login and removes forgotten updaters.

## When to use

- Mac takes minutes to become usable after login
- Unknown app windows open at startup
- Fans spin up right after boot

## Workflow

1. Open login items settings and list everything allowed in background.
2. Match each item to an app still installed and actually used.
3. Disable, do not delete, items in doubt so the change is reversible.
4. Check launch agents folders for orphaned helpers from removed apps.
5. Restart and time how long until the desktop is responsive.
6. Re-enable anything whose absence broke a needed feature, such as sync or VPN.
7. Repeat the audit after installing large suites that add helpers.

## Quality checks

- Boot-to-usable time measured before and after.
- Every remaining item has a known purpose.
- Nothing needed for work or security disabled.

## Pitfalls

- Deleting system launch daemons to speed things up.
- Disabling security or backup agents by mistake.
- Judging speed during the first boot after an OS update.

## Worked example

Example: removing nine orphaned helpers cut login-to-usable time from 95 seconds to 35 seconds.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
