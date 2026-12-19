---
name: react-native-expo-workflow
description: Ship React Native apps with Expo, EAS builds, OTA updates, and native module discipline.
---

# React Native with Expo Workflow

Ship React Native apps with Expo, EAS builds, OTA updates, and native module discipline.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Cross-platform app needs fast iteration.
- OTA updates must be safe to roll back.
- Native code enters the project.
- Store releases need automation.

## Workflow

1. **Start managed, eject consciously.** Config plugins before custom native code.
2. **Use EAS Build profiles.** Development, preview, and production separated.
3. **Ship OTA updates with channels.** Staged rollout and instant rollback plan.
4. **Handle permissions per platform.** Rationale copy and denied-state UI designed.
5. **Test on real low-end devices.** Performance budgets measured where users are.
6. **Automate store submission.** EAS Submit with metadata in version control.
7. **Crash reporting from day one.** Source maps uploaded per release.

## Example

```tsx
export default function ItemsScreen() {
  const { data } = useItems();
  return <FlatList data={data} keyExtractor={(i) => i.id}
    renderItem={({ item }) => <Text>{item.title}</Text>} />;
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

- OTA updates changing native behaviour unsafely.
- Testing only on flagship phones.
- Permissions requested without explanation.
- Secrets bundled into the JS bundle.
- No rollback plan for bad updates.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
