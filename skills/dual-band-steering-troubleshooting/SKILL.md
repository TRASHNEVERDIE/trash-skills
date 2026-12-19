---
name: dual-band-steering-troubleshooting
description: Fix devices clinging to the wrong 2.4 GHz or 5 GHz band on a combined-SSID router.
---

# Dual Band Steering Troubleshooting

Band steering nudges clients, but the client makes the final choice. Sticky phones and old IoT gear often ignore the nudge.

## When to use

- A phone stays on slow 2.4 GHz beside the router
- Smart plugs or cameras drop off a combined network
- Speeds vary wildly between rooms on the same SSID

## Workflow

1. List which devices misbehave and check the band each one reports in the router client list.
2. Temporarily split SSIDs into separate 2.4 and 5 GHz names to prove whether steering is the cause.
3. For IoT devices, keep them on 2.4 GHz only; many cannot see 5 GHz at all.
4. Lower 2.4 GHz transmit power slightly so nearby clients prefer 5 GHz.
5. Set 5 GHz channel width to 80 MHz and pick a channel away from radar DFS ranges if drops occur.
6. Toggle the client's WiFi off and on in the problem room to force a fresh band choice.
7. If steering still fails, keep split SSIDs and connect devices deliberately by distance.

## Quality checks

- Each problem device lands on the intended band after reconnecting.
- IoT devices stay online for 24 hours without drops.
- Near-router speed test matches expected 5 GHz throughput.

## Pitfalls

- Forcing 5 GHz on devices two walls away where 2.4 GHz is actually faster.
- Blaming steering when the real cause is a weak signal in that room.
- Changing five settings at once so the fix cannot be identified.

## Worked example

Example: a laptop stuck at 40 Mbps on 2.4 GHz jumped to 380 Mbps after 2.4 GHz power was reduced and it roamed to 5 GHz in the same room.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
