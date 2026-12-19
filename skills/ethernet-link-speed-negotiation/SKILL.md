---
name: ethernet-link-speed-negotiation
description: Diagnose wired links stuck at 100 Mbps instead of gigabit and restore full link speed.
---

# Ethernet Link Speed Negotiation

A gigabit port negotiating at 100 Mbps usually means a damaged pair in the cable, not a slow internet plan.

## When to use

- File transfers cap near 11 MB/s on a wired connection
- Link light shows amber instead of green on a gigabit switch
- Speed dropped after moving or re-terminating a cable

## Workflow

1. Check the negotiated speed in the OS network settings, not just a speed test.
2. Swap in a short known-good Cat5e or Cat6 patch cable and retest.
3. Inspect RJ45 plugs for bent pins, untwisted pairs, or a plug crimped over the jacket.
4. Test the wall run with a cable tester for open or shorted pairs; gigabit needs all four pairs.
5. Try a different switch port to rule out a damaged port.
6. Confirm both ends are set to auto-negotiation rather than forced speed or duplex.
7. Replace any flat, kinked, or CCA cable on long runs with solid copper Cat6.

## Quality checks

- Link reports 1 Gbps (or 2.5 Gbps where supported) on both ends.
- Local file copy exceeds 80 MB/s between two wired machines.
- Result stable after unplugging and reconnecting.

## Pitfalls

- Forcing gigabit in settings, which causes errors on a bad cable.
- Blaming the ISP for a local link-speed problem.
- Using a two-pair phone-style cable that can never do gigabit.

## Worked example

Example: a desktop stuck at 100 Mbps returned to gigabit after a wall jack with one crushed pair was re-punched.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
