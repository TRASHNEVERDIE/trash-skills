---
name: game-juice-polish
description: Add game feel and polish through feedback, timing, particles, sound, and screen effects without hurting clarity.
---

# Game Juice Polish

Juice is communication: every action should confirm input, show consequence, and feel satisfying. Add feedback in layers, then remove anything that obscures gameplay or causes motion discomfort.

## When to use

- Making hits, pickups, jumps, and UI actions feel responsive and rewarding.
- Fixing a game that works mechanically but feels flat or unresponsive.
- Adding hit-stop, screen shake, particles, tweens, and sound layers.
- Balancing polish against readability, performance, and accessibility.

## Workflow

1. **Audit current feedback** — Play and list actions with no visual, audio, or haptic response: landing, damage, pickup, button press.
   - Fix silent actions first.

2. **Tighten input response** — Reduce input latency, add buffering, and make characters react on the same frame as input.
   - Feel starts with responsiveness, not particles.

3. **Layer feedback per event** — For a hit: flash, knockback, particles, sound, damage number, brief hit-stop; scale intensity with importance.
   - Small events get small feedback.

4. **Use easing and squash** — Tween UI scale, squash-and-stretch jumps, and ease camera moves instead of linear motion.
   - Overshoot slightly on rewards; keep controls precise.

5. **Add sound early** — Layer transient click, body, and tail sounds; randomise pitch slightly to avoid repetition fatigue.
   - Mute test: the game should still read visually.

6. **Tune shake and effects** — Screen shake proportional to impact, short duration, with a settings slider and off option.
   - Never shake during precision aiming sections.

7. **Protect readability** — Keep player, hazards, and pickups visually distinct while effects play; cap particle counts.
   - Test in the busiest scene, not an empty room.

8. **A/B with players** — Toggle juice layers, watch whether players notice improvements or only noise, and keep the winners.
   - Record before/after clips for comparison.

## Quality checks

- [ ] Every core action has immediate visual and audio confirmation.
- [ ] Important events feel bigger than minor ones.
- [ ] Effects never hide hazards, health, or the player character.
- [ ] Shake/flash can be reduced or disabled in settings.
- [ ] Frame rate holds in the most effect-heavy scene.

## Pitfalls

- **Juice as camouflage**: Particles cannot fix unresponsive controls or dull mechanics.
- **Everything explodes**: Constant maximum feedback makes nothing feel important.
- **Long hit-stop**: Freezing too often breaks flow and timing; keep it to milliseconds.
- **Motion sickness**: Heavy shake, FOV kicks, and flashing need options and limits.
- **Performance spikes**: Unpooled particles and sounds stutter on low-end devices; pool and cap.
