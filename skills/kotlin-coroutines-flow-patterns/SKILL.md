---
name: kotlin-coroutines-flow-patterns
description: Model asynchronous Kotlin streams with Flow, StateFlow, and SharedFlow, choosing the right operator and sharing strategy.
---

# Kotlin Coroutines Flow Patterns

Flow is cold by default; StateFlow and SharedFlow are hot. Picking wrongly causes duplicate work, lost events, or stale UI state.

## When to use

- Repository data streams feeding Android UI state
- Search-as-you-type with debounce and cancellation
- One-off events such as navigation or snackbars from a ViewModel

## Key concepts

- flow builder, map, filter, debounce, distinctUntilChanged
- StateFlow for UI state, SharedFlow for events
- stateIn and shareIn with SharingStarted.WhileSubscribed
- flatMapLatest for switching to the newest query

## Workflow

1. Decide cold versus hot: cold for per-collector work, hot for shared state
2. Expose StateFlow from ViewModels with an explicit initial value
3. Use flatMapLatest for search so stale requests are cancelled
4. Apply debounce and distinctUntilChanged before hitting the network
5. Share upstream work with WhileSubscribed(5000) to survive rotation without leaking
6. Handle errors with catch and retry with backoff at the repository layer
7. Test flows with Turbine and a test dispatcher, advancing virtual time

## Quality checks

- Rotation does not restart network work or lose UI state
- Rapid typing issues one request for the final query
- One-off events are not replayed to new collectors after rotation
- Cancellation propagates and no work continues after the scope ends

## Pitfalls

- Collecting a cold flow in multiple places and duplicating network calls
- Using StateFlow for events, then wondering why identical events are conflated
- Launching flows in GlobalScope with no lifecycle owner
- Swallowing CancellationException in catch blocks
