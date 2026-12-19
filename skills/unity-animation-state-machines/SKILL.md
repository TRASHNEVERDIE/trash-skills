---
name: unity-animation-state-machines
description: Build Unity Animator state machines, blend trees, and layers that stay manageable.
---

# Unity Animation State Machines

Build Unity Animator state machines, blend trees, and layers that stay manageable.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Animator graphs become unreadable spaghetti
- Transitions pop or fire late
- Upper-body and locomotion animations conflict

## Workflow
1. **Parameters with discipline** — Few named bools/triggers/floats; drive them from one character controller script.
   Verify this step in a playable build or simulation before moving on.
2. **Blend trees for locomotion** — Speed and direction blends with thresholds matched to actual movement speeds.
   Verify this step in a playable build or simulation before moving on.
3. **Layers for body parts** — Base locomotion, upper-body actions with masks, additive hit reactions.
   Verify this step in a playable build or simulation before moving on.
4. **Transition rules** — Exit time only where needed, interruption sources set deliberately, no any-state abuse.
   Verify this step in a playable build or simulation before moving on.
5. **Root motion decision** — In-place with code movement for responsiveness, root motion for authored actions; not both.
   Verify this step in a playable build or simulation before moving on.
6. **Animation events sparingly** — Footsteps and hit frames, with fallbacks if events are missed.
   Verify this step in a playable build or simulation before moving on.
7. **Sub-state machines by mode** — Ground, air, combat, and traversal grouped and color-commented.
   Verify this step in a playable build or simulation before moving on.
8. **Debug view** — Runtime overlay showing current state and parameter values during playtests.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Graph readable by a new team member
- [ ] No popping between locomotion states
- [ ] Upper-body actions overlay cleanly
- [ ] Parameters driven from one place

## Pitfalls
- Any-state transitions for everything
- Triggers left set causing late transitions
- Root motion fighting code movement
- Hundreds of unnamed parameters

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
