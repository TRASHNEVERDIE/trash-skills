---
name: termux-api-device-automation
description: Automate Android device tasks from Termux with Termux:API for notifications, clipboard, sensors, and battery checks.
---

# Termux Api Device Automation

Termux:API exposes device features to shell scripts. It is powerful for personal automation within what Android allows a normal app to do.

## When to use

- Shell scripts that notify, vibrate, or speak on completion
- Reading battery, clipboard, or sensor data from the terminal
- Personal automation triggered by cron or file changes

## Key concepts

- termux-notification, termux-toast, termux-vibrate commands
- termux-battery-status and termux-sensor JSON output
- termux-clipboard-get and termux-clipboard-set
- Termux:API app and termux-api package pairing

## Workflow

1. Install both the Termux:API app and the termux-api package, then grant permissions
2. Test each command interactively before scripting around it
3. Parse JSON output with jq instead of scraping text
4. Wrap calls with timeouts so a hung API command cannot stall a script
5. Keep automation personal and visible: notifications should say what ran and why
6. Avoid polling sensors in tight loops; sample at sane intervals
7. Log script runs to a file you can inspect when something misbehaves

## Quality checks

- Scripts complete and notify even when Termux is in the background, within Android limits
- Permission denials produce clear log entries, not silent failure
- Battery impact of scheduled checks is measured and acceptable
- No automation acts on other people's devices or accounts

## Pitfalls

- Assuming Termux:API can bypass Android permission or background limits
- Polling location or sensors continuously and draining the battery
- Hardcoding device-specific output formats without parsing JSON
- Running unreviewed scripts downloaded from the internet with API access
