---
name: roblox-state-machine-character-controller
description: Build a finite state machine for character movement states with clean transitions and server checks.
---

# Roblox State Machine Character Controller

Movement bugs usually come from flags fighting each other. One explicit state with entry/exit hooks ends that.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Character can run, slide, climb, swim, and stagger
- Boolean flags like isSliding and isClimbing conflict
- Animations and speed multipliers depend on current state
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Enumerate states and transitions.** Write a transition table: from Slide you may enter Run or Jump, never Swim directly.
   Test it with two Studio players so replication gaps show up immediately.
2. **Centralize changeState().** One function runs exit hook, swaps state, runs entry hook; nothing else assigns state.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Separate input intent from state.** Client sends desired actions; the machine decides if the transition is legal right now.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Drive animation from state.** Entry hooks play the state's track; exit hooks stop it with a short fade.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Replicate state, not flags.** One replicated state value keeps other clients' animation and effects consistent.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Validate speed on the server.** Server checks displacement against the state's max speed plus a tolerance margin.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- No combination of inputs produces two states at once.
- Every state has a defined exit back to Idle or Run.
- Landing, death, and respawn reset the machine deterministically.
- Server rejects movement faster than the active state allows.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Scattering state checks across many scripts that each set WalkSpeed.
- Letting the client declare its state without server plausibility checks.
- Forgetting exit hooks, leaving slide friction or camera effects stuck on.
- Using wait() inside entry hooks, which reorders transitions unpredictably.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
