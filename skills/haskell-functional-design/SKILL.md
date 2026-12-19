---
name: haskell-functional-design
description: Model domains in Haskell with algebraic data types, total functions, and effects at the edges.
---

# Haskell Functional Design

Model domains in Haskell with algebraic data types, total functions, and effects at the edges.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Invalid states should be unrepresentable.
- Parsing and validation logic is tangled.
- Side effects leak through pure code.
- A team wants compiler-checked refactors.

## Workflow

1. **Model with ADTs.** Sum types for states, newtypes for IDs and units.
2. **Make functions total.** Pattern match every case, avoid partial head and fromJust.
3. **Parse, do not validate.** Turn raw input into typed values once at the boundary.
4. **Push effects outward.** Pure core computes, thin IO shell executes.
5. **Use typeclasses sparingly.** Only where behaviour genuinely varies by type.
6. **Property-test invariants.** Round-trips, idempotence, and ordering laws.
7. **Keep modules small.** Export lists that hide constructors of invariant types.

## Example

```haskell
data Status = Draft | Published UTCTime | Archived
newtype ItemId = ItemId Int

publish :: UTCTime -> Status -> Status
publish now Draft = Published now
publish _ other = other
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Stringly-typed data where ADTs belong.
- Partial functions crashing on empty input.
- Monad transformer stacks nobody can read.
- Lazy IO surprises with file handles.
- Over-abstracting before two real use cases exist.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
