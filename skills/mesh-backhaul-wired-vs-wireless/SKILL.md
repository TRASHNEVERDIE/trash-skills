---
name: mesh-backhaul-wired-vs-wireless
description: Decide between wired and wireless mesh backhaul and verify the real throughput at each node.
---

# Mesh Backhaul Wired Vs Wireless

Mesh marketing quotes combined speeds. The backhaul link between nodes is what decides speed in far rooms.

## When to use

- Far-room mesh speed is far below the plan speed
- Choosing node positions in a house with ethernet in some rooms
- A node shows a weak backhaul warning in the app

## Workflow

1. Measure speed at the main router wired, then beside each node, then in the target room.
2. Check each node's backhaul signal or link rate in the mesh app.
3. Where ethernet exists, wire the node and confirm the app reports wired backhaul.
4. For wireless backhaul, move nodes closer to each other, not just closer to the dead zone.
5. Prefer tri-band systems for wireless backhaul so client traffic gets its own radio.
6. Avoid daisy-chaining more than two wireless hops; each hop roughly halves throughput.
7. Retest the target room and record before/after medians.

## Quality checks

- Far-room throughput measured, not assumed from signal bars.
- Each node shows good backhaul quality in the app.
- No node placed inside a cabinet or behind a TV.

## Pitfalls

- Placing a node in the dead zone itself, where it has nothing good to repeat.
- Counting combined band speeds as usable throughput.
- Wiring a node into a switch loop that creates broadcast storms.

## Worked example

Example: wiring one node by ethernet raised the far bedroom from 45 Mbps to 310 Mbps on the same mesh kit.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
