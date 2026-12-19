---
name: roblox-client-prediction-reconciliation
description: Predict movement and actions on the client, then reconcile with server authority.
---

# Roblox Client Prediction Reconciliation

Prediction hides latency; reconciliation keeps the server honest. You need both.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Fast movement or vehicles feel laggy
- Abilities need instant feedback
- Server remains authoritative for outcomes
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Predict locally, send inputs.** Client simulates immediately and sends timestamped inputs, not results.
   Test it with two Studio players so replication gaps show up immediately.
2. **Server simulates authoritatively.** Same movement rules run server-side from received inputs.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Compare and correct.** Client receives authoritative state; small errors blend, large errors snap.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Buffer inputs for replay.** After correction, replay unacknowledged inputs to resync prediction.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Predict cosmetics, not outcomes.** Muzzle flash and animation predict; damage and currency wait for server.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Measure correction magnitude.** Frequent large corrections signal rule mismatch between client and server.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Movement feels instant at 150 ms ping.
- Corrections are small blends, rarely visible snaps.
- Predicted effects never grant damage or items early.
- Client and server movement rules stay in one shared module.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Trusting client positions to avoid reconciliation work.
- Predicting currency or health changes.
- Different physics constants on client and server.
- Snapping on every correction, causing jitter.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
