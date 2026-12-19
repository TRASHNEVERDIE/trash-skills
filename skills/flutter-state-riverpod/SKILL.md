---
name: flutter-state-riverpod
description: Structure Flutter apps with Riverpod providers, code generation, and clean async state.
---

# Flutter State Riverpod

Structure Flutter apps with Riverpod providers, code generation, and clean async state.

## When to use

- The task involves flutter state riverpod and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Choose provider types deliberately: Provider for services, FutureProvider for one-shot async, Notifier for mutable state.
2. Keep providers small and composable so widgets watch only the slice they render.
3. Model async UI with AsyncValue and handle loading, error, and data in every consumer.
4. Dispose controllers and subscriptions through provider lifecycle hooks, not widget guesswork.
5. Override providers in tests with fakes instead of mocking the whole framework.
6. Separate repository, service, and UI layers; widgets never call HTTP clients directly.
7. Use select to narrow rebuilds when a provider holds a large object.
8. Log provider errors centrally so silent failures surface during development.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Watching providers inside callbacks instead of reading them, causing rebuild loops.
- One giant app-state provider that rebuilds every screen on any change.
- Swallowing AsyncValue errors and showing blank screens.
- Business logic inside build methods.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
