---
name: sidechain-compression-pumping-control
description: Use sidechain compression to create space and rhythmic pumping without swallowing the trigger or the ducked signal.
---

# Sidechain Compression Pumping Control

Use sidechain compression to create space and rhythmic pumping without swallowing the trigger or the ducked signal.

Sidechaining is both a mix-clarity tool and a groove effect. The craft is choosing what triggers, how fast the gain moves, and how much movement the listener should actually notice.

## When to use
- A kick masks the bass on every hit, or a vocal needs the pad to dip underneath it.
- You want audible EDM-style pumping as a deliberate rhythmic effect.
- A dense arrangement needs momentary space without static EQ cuts.

## Workflow
1. **Pick one trigger and one target.**
   Route kick to bass, vocal to music bus, or snare to reverb return; avoid chaining everything to everything.
2. **Filter the detector.**
   High-pass the sidechain input around 80-150 Hz for kick triggers so rumble does not hold the compressor open.
3. **Set threshold by gain-reduction meter.**
   Aim for 2-4 dB of ducking for clarity, 6-10 dB only when pumping is the effect itself.
4. **Tune attack to the transient.**
   Start at 0.1-5 ms so the kick peak clears; slow it if you hear clicking on the target.
5. **Tune release to the tempo.**
   Sync release so gain recovers just before the next hit; at 128 BPM a quarter note is about 469 ms.
6. **Choose ratio and knee.**
   Use 4:1 with a soft knee for transparent ducking, higher ratios for hard gating-style chops.
7. **Decide external vs internal trigger.**
   A silent ghost kick gives pumping in breakdowns where the real kick drops out.
8. **Automate the amount by section.**
   Reduce depth in verses, increase it in drops, and bypass it where the target carries the melody.

## Quality checks
- Solo the target and confirm the ducking follows the trigger rhythm, not random low-frequency energy.
- Check in mono that bass notes keep their pitch identity between kicks.
- Compare loudness-matched bypass so pumping is not mistaken for improvement.
- Listen on a phone speaker; excessive ducking reads as volume wobble there.

## Pitfalls
- Ducking the whole mix bus from the kick makes vocals seasick.
- Release too long leaves the bass permanently turned down in fast patterns.
- Unfiltered detector input reacts to sub rumble and never releases.
- Sidechaining reverb returns and dry signals by the same amount kills depth cues.
