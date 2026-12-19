---
name: roblox-npc-ai
description: Build believable NPC behavior, pathfinding, and dialogue for characters in your own Roblox game.
---

# Roblox NPC AI

## When to use

- Shopkeepers, quest givers, guards, or enemies need to move and react.
- NPCs get stuck on stairs, doors, or each other.
- Dialogue needs branches, conditions, or quest hooks.
- You want ambient villagers so a town feels alive.

## Design before code

- Give each NPC one job: sell, guard, guide, fight, or decorate.
- Write three states maximum to start: idle, alert, act. Add states only when needed.
- Decide senses: sight range, hearing range, and how fast they forget a player.
- Write dialogue in short lines a mobile player can read quickly.

## Workflow

1. Build the NPC model with a Humanoid, HumanoidRootPart, and anchored decoration removed.
2. Set collision groups so NPCs do not push players or stack in doorways.
3. Create a server script per NPC type, not per individual NPC, using CollectionService tags.
4. Implement a state machine: Idle, Wander, Chase, Attack, Return, Dead as needed.
5. Use PathfindingService to compute paths, and handle blocked paths by recomputing.
6. Add path waypoints with actions for jumps, doors, or ladders where needed.
7. Throttle thinking: run decisions every 0.2 to 0.5 seconds, not every frame.
8. For targeting, check distance, line of sight with raycasts, and team or faction.
9. Add leash range so enemies return home instead of chasing across the map.
10. For dialogue, store lines in a ModuleScript table keyed by NPC and quest state.
11. Show dialogue on the client, but validate choices and rewards on the server.
12. Give feedback: head turn toward speaker, idle animation, nameplate, and prompt.
13. Spawn and despawn NPCs based on player distance to save server performance.
14. Test with many NPCs at once, not just one, and watch server frame time.
15. Playtest dialogue with sound off and small screen size to check readability.

## Dialogue writing tips

- First line states who they are and what they want.
- Choices should differ in outcome, not just wording.
- Keep Indonesian and English versions in separate tables if you localize.
- Avoid walls of text; two lines per bubble is plenty.

## Quality checks

- [ ] NPC recovers when its path is blocked or target leaves.
- [ ] NPCs do not fall through floors or climb unintended geometry.
- [ ] Server validates quest completion and rewards.
- [ ] Animations stop cleanly when state changes.
- [ ] Performance holds with a full server of players nearby.

## Pitfalls

- Running pathfinding every frame for every NPC.
- Client-side enemy damage that players can spoof.
- Dialogue that locks the player with no exit option.
- Enemies with perfect aim and no reaction delay; unfair feels broken.
- Copying NPC models or dialogue from another game.
