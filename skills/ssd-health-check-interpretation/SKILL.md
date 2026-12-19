---
name: ssd-health-check-interpretation
description: Interpret SSD health reports to decide whether a drive is safe, aging, or about to fail.
---

# Ssd Health Check Interpretation

Health percentages mix wear, spare blocks, and errors. Read the attributes, not just the headline number.

## When to use

- Drive health shows a worrying percentage
- Computer freezes during file copies
- Deciding whether to trust an old SSD with important data

## Workflow

1. Back up first if the drive holds anything irreplaceable.
2. Read SMART attributes: percentage used, available spare, media errors, unsafe shutdowns.
3. Distinguish wear (predictable) from media errors (urgent).
4. Check total bytes written against the drive's rated endurance.
5. Look at temperature history; sustained heat shortens life.
6. Run the maker's diagnostic tool for a second opinion.
7. Plan replacement when spare blocks fall or errors grow between checks.

## Quality checks

- Backup verified before any stress testing.
- Wear versus error risk stated plainly.
- Replacement decision based on trend, not one number.

## Pitfalls

- Running long surface scans on a failing drive before backing up.
- Panicking over 90 percent health that means 10 percent wear.
- Trusting a drive with growing media errors because it still boots.

## Worked example

Example: 82 percent health with zero media errors meant years of life left; growing errors on another drive meant immediate replacement.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
