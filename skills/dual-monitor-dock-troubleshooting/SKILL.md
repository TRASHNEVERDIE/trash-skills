---
name: dual-monitor-dock-troubleshooting
description: Fix docks that drop displays, limit refresh rates or fail to wake monitors.
---

# Dual Monitor Dock Troubleshooting

Dock faults hide in cable bandwidth, firmware and power budgets. Test each display path separately.

## When to use

- Second monitor flickers or drops
- Refresh rate capped below spec
- Monitors do not wake after sleep
- USB devices on the dock disconnect

## Workflow

1. **Map the chain.**
   List laptop port, dock model, cable types and each monitor's resolution/refresh.
2. **Check bandwidth math.**
   Two 4K displays may exceed one cable's DisplayPort lanes; lower refresh to test.
3. **Swap cables singly.**
   Replace one cable at a time with certified, short, rated cables.
4. **Update dock firmware.**
   Makers fix wake and flicker bugs in firmware; note versions before and after.
5. **Verify power delivery.**
   Dock must supply enough watts for the laptop under load, not just idle.
6. **Test direct connection.**
   Plug a monitor straight into the laptop to isolate dock versus display.
7. **Adjust sleep settings.**
   Disable USB selective suspend or fast startup if wake failures persist.
8. **Reduce to stable config.**
   Lock a resolution/refresh combination that survives a week of sleep cycles.

## Quality checks

- [ ] Both displays hold spec resolution and refresh
- [ ] Wake from sleep works repeatedly
- [ ] Cables are certified and as short as practical
- [ ] Firmware versions recorded after update

## Pitfalls

- Chaining adapters until bandwidth collapses
- Using charge-only USB-C cables for video
- Blaming monitors before testing direct connection
- Ignoring dock power limits under load
