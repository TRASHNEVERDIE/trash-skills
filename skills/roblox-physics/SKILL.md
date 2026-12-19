---
name: roblox-physics
description: Tune constraints, vehicles, and physics objects in your own Roblox game so movement feels stable and fun.
---

# Roblox Physics

## When to use

- Cars flip, doors jitter, elevators shake, or ragdolls explode.
- You are building vehicles, boats, planes, or moving platforms.
- Physics objects behave differently with many players in the server.
- A minigame depends on balls, crates, or destructible props.

## Key ideas

- Anchored parts never move; unanchored parts obey physics and cost performance.
- Constraints connect parts: hinges, springs, ropes, motors, and align tools.
- Assembly ownership decides whose device simulates a physics assembly.
- Mass, density, friction, and elasticity shape feel more than raw speed.

## Workflow

1. Prototype with simple blocks before detailed models; tune feel on grey boxes.
2. Anchor everything decorative. Only gameplay objects stay unanchored.
3. Set custom physical properties deliberately instead of accepting defaults.
4. For vehicles, start with a chassis, hinge or cylindrical constraints for wheels, and motor torque limits.
5. Lower the center of mass with a heavy low part so cars corner without flipping.
6. Add AlignOrientation or angular velocity limits to stabilize, in small amounts.
7. Test steering at low and high speed, on slopes, and with a passenger.
8. For doors and elevators, prefer tweened or kinematic motion over pure physics when reliability matters.
9. Use network ownership carefully: give the driver ownership of their vehicle assembly.
10. Cap velocities with sanity checks so collisions do not launch parts across the map.
11. Pool reusable physics props instead of cloning hundreds during gameplay.
12. Check collision groups so debris does not block players or triggers.
13. Test on a phone-class device profile; physics that feels fine on PC can stutter on mobile.
14. Add a reset or respawn button for stuck vehicles, because players will get stuck.
15. Record tuning values in a config module so experiments are easy to revert.

## Feel checklist

- Acceleration should ramp, not snap to top speed.
- Braking distance must match map scale and road width.
- Small bumps should not stop a vehicle dead.
- Sound and camera shake sell speed better than extra velocity.

## Quality checks

- [ ] Vehicle survives ramps, curbs, and other players bumping it.
- [ ] No jitter when idle; sleeping assemblies stay asleep.
- [ ] Server frame time stays healthy with all vehicles active.
- [ ] Stuck players can reset without leaving the game.
- [ ] Physics behaves the same in Studio and a live server.

## Pitfalls

- Too many unanchored parts in one assembly.
- Extremely stiff springs that oscillate forever.
- Trusting client physics for races or rewards without server checks.
- Building a huge detailed car before the chassis drives well.
- Forgetting that passengers see different physics than the driver.
