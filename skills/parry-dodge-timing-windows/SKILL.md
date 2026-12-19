---
name: parry-dodge-timing-windows
description: Tune parry and dodge timing windows, i-frames, and input buffering for responsive defensive combat.
---

# Parry Dodge Timing Windows

Defense feel is measured in frames. Generous-but-honest windows, clear feedback, and buffered inputs make players feel skilled.

## When to use

- Parries feel inconsistent or unresponsive
- Dodging through attacks works randomly
- Players mash defense because timing is unclear

## Workflow

1. **Set windows in frames**
   Parry active 6-10 frames at 60 fps, dodge i-frames covering the middle of the roll; publish internally.

2. **Buffer inputs**
   Accept parry or dodge pressed slightly early during recovery and execute on the first free frame.

3. **Signal success unmistakably**
   Sound, flash, slow-motion, or camera kick on perfect parry versus normal block.

4. **Price defense in stamina**
   Dodges and failed parries cost stamina so defense cannot replace positioning forever.

5. **Match enemy telegraphs**
   Attack wind-ups readable at the speed windows demand; fast attacks get louder cues.

6. **Test on real displays**
   Input latency varies; validate windows on target hardware, not only the dev machine.

## Quality checks

- Skilled players parry consistently, beginners sometimes
- Dodge i-frames match the animation's evasive portion
- Buffered inputs prevent dropped defensive actions
- Perfect defense feels rewarding, not mandatory for every enemy

## Pitfalls

- Windows so tight only frame-perfect play works
- I-frames extending past the roll animation visibly
- No feedback difference between block and parry
- Enemy attacks faster than human reaction with no telegraph
