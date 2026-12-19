---
name: wifi-coverage-walk-test-plan
description: Map real WiFi coverage room by room with repeatable signal and speed tests before moving hardware.
---

# Wifi Coverage Walk Test Plan

Bars on a phone hide dead spots. A structured walk test separates weak signal, slow backhaul, and a single bad client.

## When to use

- Video calls freeze in one room but work near the router
- Planning access point placement before buying mesh hardware
- Verifying coverage after moving furniture or the router

## Workflow

1. Sketch the floor plan and mark router, thick walls, mirrors, aquariums, and metal cabinets.
2. Pick fixed test points: desk, bed, sofa, kitchen table, and the worst corner.
3. At each point record RSSI in dBm, band (2.4 or 5 GHz), link rate, and ping to the router.
4. Run three short speed tests per point at the same time of day and note the median, not the best.
5. Repeat with doors closed, since hollow and solid doors change results noticeably.
6. Mark points below about -70 dBm or with ping spikes over 100 ms as problem zones.
7. Move the router to a central, elevated, open spot and retest only the problem zones.
8. If one zone stays weak, test a temporary access point there before committing to a purchase.

## Quality checks

- Same device, same points, and same test server used before and after.
- Problem zones confirmed by RSSI and ping, not by one speed test.
- Final map saved with date and router position noted.

## Pitfalls

- Testing only next to the router and assuming the whole home is covered.
- Confusing internet plan speed with local WiFi signal quality.
- Hiding the router inside a metal cabinet or behind a TV.

## Worked example

Example: a bedroom at -78 dBm with 180 ms ping spikes improved to -62 dBm after the router moved from a floor corner to a hallway shelf, with no new hardware.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
