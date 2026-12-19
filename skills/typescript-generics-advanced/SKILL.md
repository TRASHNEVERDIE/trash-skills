---
name: typescript-generics-advanced
description: Write expressive TypeScript generics, conditional types, and mapped types without over-engineering.
---

# Typescript Generics Advanced

Write expressive TypeScript generics, conditional types, and mapped types without over-engineering.

## When to use

- The task involves typescript generics advanced and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Reach for a generic only when a type relationship must be preserved, such as input element to output element.
2. Constrain type parameters with extends so callers get helpful errors instead of unknown-type failures.
3. Use conditional types with infer to extract return types, array elements, or promise values.
4. Build mapped types to derive readonly, partial, or picked variants from one source of truth.
5. Prefer union types and discriminated unions over generics when the set of cases is small and known.
6. Test complex types with Expect<Equal<...>> assertions so refactors that break inference fail loudly.
7. Name type parameters descriptively (TItem, TKey) once a signature has more than one.
8. Document a tricky generic with a small usage example showing what inference produces.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Generic soup that makes error messages unreadable for every caller.
- Using any inside a generic, which quietly disables checking downstream.
- Over-abstracting a helper used exactly once.
- Conditional types so deep they hit instantiation limits on large unions.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
