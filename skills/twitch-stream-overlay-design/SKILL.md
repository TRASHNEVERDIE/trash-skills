---
name: twitch-stream-overlay-design
description: Design stream overlays: scenes, alerts, webcam frame, and panels that stay readable live.
---

# Twitch Stream Overlay Design

Design stream overlays: scenes, alerts, webcam frame, and panels that stay readable live.

## When to use
- A streamer needs overlays that do not cover gameplay.
- Alerts, chat, and goals compete for screen space.
- Overlay must work at stream resolution and bitrate.

## Inputs to gather first
- Game or content type and safe areas.
- Brand colors, logo, and mascot if any.
- Streaming software and scene list.

## Workflow
1. Map safe areas for gameplay HUD before decorating.
2. Design scenes: starting, live, break, ending.
3. Keep alert animations short and non-blocking.
4. Make text readable at 720p, not only full screen.
5. Build panels for schedule, rules, and socials.
6. Test overlay over bright and dark game scenes.

## Quality checks
- [ ] Gameplay HUD is never covered by decoration.
- [ ] Alerts finish quickly and do not stack forever.
- [ ] Text reads at typical viewer resolution.
- [ ] Scenes share one visual system.

## Pitfalls
- Border frames eating a quarter of the screen.
- Alert sounds and animations longer than the moment.
- Tiny panel text nobody reads.

## Deliverable
Overlay scene pack, alert spec, and safe-area guide.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.
