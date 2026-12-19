---
name: wifi-channel-interference-diagnosis
description: Find crowded Wi-Fi channels and neighbour interference, then retune bands for stable throughput.
---

# Wi-Fi Channel Interference Diagnosis

Slow Wi-Fi at certain hours is often airtime contention, not a broken router. Measuring channels before changing settings avoids random tweaks.

## When to use

- Speed collapses in evenings but wired tests stay fast
- Many neighbouring networks are visible
- Video calls stutter in one room only
- You changed channels before with no lasting gain

## Workflow

1. **Baseline wired vs wireless.**
   Run the same speed test wired, then beside the router, then in the problem room; record time and band.
2. **Scan the spectrum.**
   Use a Wi-Fi analyser to list neighbouring SSIDs, channels, widths and signal strength on 2.4 and 5 GHz.
3. **Check channel overlap.**
   On 2.4 GHz prefer 1, 6 or 11; note overlapping networks stronger than about -75 dBm.
4. **Narrow the width.**
   In dense areas set 2.4 GHz to 20 MHz; keep 5 GHz at 40/80 MHz only if channels are clear.
5. **Move band by device.**
   Put stationary high-demand devices on 5 GHz, leave distant low-rate devices on 2.4 GHz.
6. **Reduce non-Wi-Fi noise.**
   Keep router away from microwaves, baby monitors, Bluetooth hubs and thick metal enclosures.
7. **Change one variable.**
   Apply one channel change, reboot clients if needed, and retest at the same busy hour.
8. **Log the result.**
   Record channel, width, test location and result for a week before deciding it is fixed.

## Quality checks

- [ ] Wired baseline proves the internet line itself is healthy
- [ ] Chosen 2.4 GHz channel is 1, 6 or 11 and least crowded
- [ ] Retest done at the previously bad time of day
- [ ] No client was left on a band it cannot use well

## Pitfalls

- Picking the emptiest-looking channel that overlaps two strong networks
- Using 40 MHz on crowded 2.4 GHz and doubling interference
- Testing only beside the router
- Blaming the ISP before a wired comparison
