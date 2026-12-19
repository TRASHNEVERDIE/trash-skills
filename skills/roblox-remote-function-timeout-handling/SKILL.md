---
name: roblox-remote-function-timeout-handling
description: Handle RemoteFunction timeouts and errors so clients never hang waiting on the server.
---

# Roblox Remote Function Timeout Handling

A RemoteFunction that never returns freezes UI and soft-locks players.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Client requests data or actions with responses
- Server handlers can error or yield long
- Exploiters can invoke remotes rapidly
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Prefer RemoteEvents with replies.** Request/response via events with ids avoids indefinite yields.
   Test it with two Studio players so replication gaps show up immediately.
2. **Wrap handlers in pcall.** Server errors return a failure code, never silence.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Timeout on the client.** Race the invoke against a timer; show retry UI after the deadline.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Rate-limit invocations.** Per-player token bucket rejects spam before handler logic runs.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Make handlers idempotent.** Retried requests must not double-grant or double-charge.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Validate arguments first.** Cheap type and range checks reject garbage before expensive work.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Server errors surface as retryable failures, not hangs.
- Spamming a remote gets throttled, not queued forever.
- Retrying a purchase request charges once.
- UI always recovers from a failed request.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- InvokeServer with no timeout in critical UI paths.
- Handlers that yield on DataStore without error handling.
- Non-idempotent grants behind retry buttons.
- Trusting argument types from the client.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
