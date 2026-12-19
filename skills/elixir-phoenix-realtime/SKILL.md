---
name: elixir-phoenix-realtime
description: Build fault-tolerant Phoenix apps with LiveView, channels, presence, and OTP supervision.
---

# Elixir Phoenix Realtime Apps

Build fault-tolerant Phoenix apps with LiveView, channels, presence, and OTP supervision.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Many users share live state.
- Presence and typing indicators are required.
- A crash in one session must not kill others.
- Realtime updates replace polling.

## Workflow

1. **Design supervision first.** Each risky process under a supervisor with a restart strategy.
2. **Keep LiveView state small.** Derive from assigns, push heavy data to the database.
3. **Use PubSub topics per room.** Broadcast diffs, not whole collections.
4. **Track presence separately.** Presence is ephemeral, never the source of truth.
5. **Handle reconnects.** Mount must rebuild state from params and session alone.
6. **Bound mailbox growth.** Throttle high-frequency events before they flood a process.
7. **Test channels and LiveViews.** Join, broadcast, and disconnect paths all covered.

## Example

```elixir
def handle_event("save", %{"title" => title}, socket) do
  {:ok, item} = Items.create(%{title: title})
  Phoenix.PubSub.broadcast(MyApp.PubSub, "items", {:created, item})
  {:noreply, stream_insert(socket, :items, item)}
end
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Storing the whole dataset in every LiveView process.
- Treating presence as durable data.
- Broadcasting full lists on every keystroke.
- Letting one slow client block a shared process.
- Skipping reconnect handling until production.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
