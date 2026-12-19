---
name: websocket-reconnection-strategy
description: Design WebSocket reconnection with backoff, resume tokens, and missed-message recovery.
---

# Websocket Reconnection Strategy

Design WebSocket reconnection with backoff, resume tokens, and missed-message recovery.

## When to use

- Realtime clients drop and miss events or reconnect in storms.
- Building chat, live dashboards, or notifications.

## Workflow

1. Send heartbeat ping/pong and detect half-open connections with a read deadline.
2. Reconnect with exponential backoff plus jitter, capped, and reset after stable connection.
3. Give each event a sequence number; client sends last_seen on reconnect and server replays gap or says resync.
4. Authenticate on reconnect and re-check room membership; tokens may have expired while offline.
5. Make client send queue bounded; on overflow, drop oldest with explicit resync rather than unbounded memory.
6. Test by killing server, toggling network, and reconnecting 1k clients at once to check storm behavior.

## Example

```text
reconnect delay = min(30s, 1s * 2^attempt) + jitter(0..1s)
```

## Quality checks

- [ ] Backoff with jitter implemented.
- [ ] Sequence-based resume or resync.
- [ ] Auth rechecked on reconnect.
- [ ] Reconnect storm tested.

## Pitfalls

- Immediate reconnect loop from all clients.
- Assuming messages during disconnect are unimportant.
- No heartbeat, zombie connections linger.
- Unbounded client send buffer.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
