---
name: property-based-testing-hypothesis
description: Find edge cases automatically with Hypothesis strategies, shrinking, and invariant properties.
---

# Property-Based Testing with Hypothesis

Find edge cases automatically with Hypothesis strategies, shrinking, and invariant properties.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Example tests miss boundary bugs.
- Parsers and serializers need round-trip proof.
- Stateful logic has hidden sequences.
- Bugs hide in rare input shapes.

## Workflow

1. **State invariants.** Round-trip, idempotence, ordering, and conservation laws.
2. **Build strategies from domain types.** Valid inputs first, then adversarial ones.
3. **Let shrinking work.** Report the minimal failing example in the bug ticket.
4. **Add stateful testing for machines.** Rules generate action sequences against a model.
5. **Seed and database settings in CI.** Failures reproduce deterministically.
6. **Combine with examples.** Properties explore, examples pin known regressions.
7. **Tune deadlines honestly.** Slow properties get budgets, not silent skips.

## Example

```python
@given(st.lists(st.integers()))
def test_sort_is_idempotent(xs):
    assert sort_items(sort_items(xs)) == sort_items(xs)
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Properties that merely restate the implementation.
- Strategies generating only trivial inputs.
- Ignoring shrunk counterexamples as noise.
- No seed control, so CI failures vanish.
- Testing performance inside property tests.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
