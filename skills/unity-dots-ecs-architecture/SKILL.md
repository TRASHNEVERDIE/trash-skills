---
name: unity-dots-ecs-architecture
description: Apply Unity DOTS/ECS where entity counts demand it: jobs, Burst, and data-oriented design.
---

# Unity DOTS ECS Architecture

Apply Unity DOTS/ECS where entity counts demand it: jobs, Burst, and data-oriented design.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Thousands of units choke MonoBehaviour updates
- You need multithreaded simulation
- ECS is being used where it adds only complexity

## Workflow
1. **Profile first** — ECS pays off at thousands of similar entities; small counts stay MonoBehaviour.
   Verify this step in a playable build or simulation before moving on.
2. **Components as pure data** — Small structs, no references, archetypes grouped by access pattern.
   Verify this step in a playable build or simulation before moving on.
3. **Systems with job scheduling** — Parallel jobs with Burst, dependencies declared, no main-thread stalls.
   Verify this step in a playable build or simulation before moving on.
4. **Hybrid presentation** — ECS simulates, GameObjects or Graphics render; sync transforms efficiently.
   Verify this step in a playable build or simulation before moving on.
5. **Baking workflow** — Author in GameObjects, bake to entities; keep authoring intuitive for designers.
   Verify this step in a playable build or simulation before moving on.
6. **Determinism awareness** — Job order and floating point affect replays and networking; plan accordingly.
   Verify this step in a playable build or simulation before moving on.
7. **Memory layout** — Chunk iteration and avoiding random access keep caches happy.
   Verify this step in a playable build or simulation before moving on.
8. **Migration plan** — Convert one hot system at a time, measure, and keep a fallback path.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Frame time improves measurably after conversion
- [ ] Jobs run parallel without sync stalls
- [ ] Designers still author content easily
- [ ] Small systems remain simple MonoBehaviours

## Pitfalls
- ECS for fifty objects out of fashion
- Components holding managed references
- Ignoring job dependencies causing race bugs
- Converting everything at once

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
