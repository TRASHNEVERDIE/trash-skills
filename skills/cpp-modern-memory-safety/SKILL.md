---
name: cpp-modern-memory-safety
description: Write modern C++ with RAII, smart pointers, spans, and sanitizers to prevent memory bugs.
---

# Modern C++ Memory Safety

Write modern C++ with RAII, smart pointers, spans, and sanitizers to prevent memory bugs.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Legacy code mixes raw new and delete.
- Use-after-free bugs appear under load.
- APIs pass raw pointers and lengths.
- Performance code still needs safety.

## Workflow

1. **Own with RAII.** Every resource in a type whose destructor releases it.
2. **Prefer value semantics.** Unique_ptr for ownership, references for borrowing.
3. **Use span and string_view.** Pass views with size, never pointer-plus-length pairs.
4. **Ban owning raw pointers.** Raw pointers only as non-owning observers.
5. **Run sanitizers in CI.** AddressSanitizer and UBSan on the test suite.
6. **Check bounds in debug.** At() or assertions where indexing is computed.
7. **Fuzz parsers.** Any code reading untrusted bytes gets a fuzz target.

## Example

```cpp
std::unique_ptr<Session> make_session(Config cfg);
void render(std::span<const Item> items);

auto session = make_session(load_config());
render(session->items());
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Manual delete paired across function boundaries.
- Returning views into destroyed temporaries.
- Iterator invalidation after container mutation.
- Signed overflow assumed to wrap.
- Disabling sanitizers because they found real bugs.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
