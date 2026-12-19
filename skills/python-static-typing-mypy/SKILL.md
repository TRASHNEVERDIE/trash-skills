---
name: python-static-typing-mypy
description: Add strict, useful type hints to a Python codebase and enforce them with mypy in CI.
---

# Python Static Typing Mypy

Add strict, useful type hints to a Python codebase and enforce them with mypy in CI.

## When to use

- The task involves python static typing mypy and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Start with the public API surface: annotate function signatures and return types before annotating internals.
2. Replace bare dict and list with precise generics, TypedDict, or dataclasses where the shape is known.
3. Model optional values honestly with X | None and handle the None branch instead of casting it away.
4. Use Protocol classes for duck-typed interfaces so implementations need not inherit from a base class.
5. Enable mypy strictness module by module, fixing one package at a time rather than drowning in errors.
6. Ban blanket type: ignore comments; require an error code and a short reason on every suppression.
7. Run mypy in CI on the same Python version as production and cache results for speed.
8. Review annotations in code review like logic: a wrong type is a bug that misleads every reader.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Annotating everything as Any, which silences the checker while adding noise.
- Casting to silence errors instead of narrowing with isinstance or a guard.
- Turning on strict mode for the whole repo at once and abandoning it under error volume.
- Letting stale ignores accumulate after the underlying error is fixed.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
