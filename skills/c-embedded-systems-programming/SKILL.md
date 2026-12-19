---
name: c-embedded-systems-programming
description: Write embedded C with fixed buffers, interrupt discipline, and hardware abstraction layers.
---

# C for Embedded Systems

Write embedded C with fixed buffers, interrupt discipline, and hardware abstraction layers.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Firmware runs on a microcontroller.
- Interrupts share data with main code.
- Memory is measured in kilobytes.
- Hardware revisions change pin maps.

## Workflow

1. **Isolate hardware.** A HAL layer so logic compiles and tests on a host.
2. **No dynamic allocation after init.** Fixed pools and static buffers with known sizes.
3. **Keep ISRs tiny.** Set flags or enqueue, do real work in the main loop.
4. **Mark shared data volatile and atomic.** Or guard it with interrupt masking.
5. **Bound every loop.** Timeouts on peripheral waits so a fault cannot hang forever.
6. **Check stack depth.** Worst-case call chains measured, recursion avoided.
7. **Log over UART sparingly.** Ring buffer drained when idle, never blocking control.

## Example

```c
static volatile bool tick_pending;
void SysTick_Handler(void) { tick_pending = true; }

while (1) {
  if (tick_pending) { tick_pending = false; run_control_step(); }
}
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- printf inside interrupt handlers.
- malloc fragmentation in long-running firmware.
- Busy-waiting without timeouts on hardware flags.
- Magic register values with no named constants.
- Testing only on hardware, never on host.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
