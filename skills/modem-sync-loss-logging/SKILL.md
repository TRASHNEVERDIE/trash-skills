---
name: modem-sync-loss-logging
description: Log modem sync losses with timestamps and line stats to prove intermittent line faults to an ISP.
---

# Modem Sync Loss Logging

Intermittent drops vanish when a technician visits. A timestamped log with signal levels turns a complaint into evidence.

## When to use

- Internet drops several times a day and recovers by itself
- ISP support says the line looks fine during the call
- Drops seem tied to rain, heat, or time of day

## Workflow

1. Open the modem status page and note downstream/upstream power and SNR values when healthy.
2. Record the exact time, duration, and light pattern for every drop for at least three days.
3. Photograph the modem lights during a drop before rebooting anything.
4. Check splitters, corroded connectors, and loose coax or DSL cables by hand.
5. Remove extra splitters and test with the modem on the first outlet where the line enters.
6. Compare SNR during drops with healthy values; a falling margin points to line noise.
7. Send the ISP the log with dates, times, and stat changes and ask for a line test.
8. Keep logging for a week after any repair to confirm the fault is gone.

## Quality checks

- Log covers at least three days with timestamps and durations.
- Healthy versus faulty signal values recorded side by side.
- Cabling inside the home ruled out before blaming the street line.

## Pitfalls

- Rebooting instantly every time, destroying the evidence.
- Accepting a new modem repeatedly without a line check.
- Logging only from memory at the end of the week.

## Worked example

Example: drops at 19:10, 19:40, and 20:05 with SNR falling from 38 dB to 29 dB led the ISP to find a corroded street connector.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
