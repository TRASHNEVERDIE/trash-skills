---
name: unity-profiler-frame-debugging
description: Find and fix Unity frame spikes with the Profiler, Frame Debugger, and memory tools using repeatable captures.
---

# Unity Profiler Frame Debugging

Find and fix Unity frame spikes with the Profiler, Frame Debugger, and memory tools using repeatable captures.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- The game stutters on device but runs fine in the editor.
- You do not know whether CPU, GPU, GC, or loading causes the hitch.
- A release build must hit a stable frame target.

## Inputs to gather

- Target device and frame budget in milliseconds
- A repeatable scene or route that reproduces the spike
- Recent changes suspected of causing regressions

## Workflow

1. **Capture on device.** Profile a development build on the target hardware; editor numbers mislead.
2. **Find the spike frame.** Sort by frame time, select the worst frame, and read the hierarchy top-down.
3. **Split CPU vs. GPU.** Check whether the main thread waits on rendering or the GPU is saturated.
4. **Hunt GC allocations.** Sort by GC Alloc; fix per-frame string, LINQ, and closure allocations in hot paths.
5. **Inspect draw calls.** Use Frame Debugger to count batches and find broken SRP batching or material variants.
6. **Check loading hitches.** Look for synchronous Instantiate, Resources.Load, or shader compilation on the spike frame.
7. **Fix one cause, recapture.** Change one thing, repeat the same route, and compare frame graphs side by side.

## Quality checks

- [ ] Worst-frame time, not average, meets the budget on target device.
- [ ] Zero GC allocation per frame in steady gameplay.
- [ ] The same capture route is saved for regression comparison.
- [ ] Fixes are verified in a release-like build, not only development.

## Pitfalls

- Optimizing code that profiling shows is 0.1 ms of a 30 ms frame.
- Profiling with VSync hiding the real frame cost.
- Pooling everything before knowing what actually allocates.
- Trusting editor play mode as a proxy for a phone.

**Deliverable:** A before/after profiler capture pair with the root cause named and fixed.
