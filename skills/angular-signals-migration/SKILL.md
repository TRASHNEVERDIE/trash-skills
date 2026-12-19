---
name: angular-signals-migration
description: Migrate Angular components from RxJS/zone-heavy patterns to signals, computed, and effects incrementally.
---

# Angular Signals Migration

Migrate Angular components from RxJS/zone-heavy patterns to signals, computed, and effects incrementally.

## When to use

- Change detection runs excessively in large component trees
- Template async pipes and subscriptions are hard to trace
- Team adopting zoneless Angular

## Workflow

1. Start leaf components: replace local state BehaviorSubject with signal(), derived values with computed()
2. Convert @Input to input() signals where touching component; keep outputs as output()
3. Use effect() only for side effects (logging, DOM, storage) — never to sync state that computed can derive
4. Interop with RxJS via toSignal/toObservable at service boundaries; keep HTTP in services returning Observables
5. Enable OnPush everywhere during migration; measure change-detection cycles before/after
6. Migrate route by route; avoid big-bang rewrite and keep tests green each step

### Example: Signal component

```
count=signal(0); doubled=computed(()=>this.count()*2);
inc(){this.count.update(v=>v+1);} // template: {{ doubled() }}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Fewer change-detection cycles in profile
- [ ] No subscription leaks (fewer manual subscribes)
- [ ] Effects contain no state-sync logic

## Pitfalls

- Writing to signals inside computed (must be pure)
- Using effect to copy one signal to another instead of computed
- Migrating everything at once without tests

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
