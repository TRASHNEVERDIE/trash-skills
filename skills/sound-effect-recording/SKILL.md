---
name: sound-effect-recording
description: Record clean foley and sound effects with a phone for games, videos, and animations.
---

# Sound Effect Recording

Great sound effects are often ordinary objects recorded closely. A phone, a quiet room,
and a bit of performance can produce footsteps, doors, splashes, and UI clicks that fit
your project better than random downloads, with no licensing worry.

## When to use

- A game or animation needs footsteps, hits, or door sounds.
- Downloaded effects do not match your scene or style.
- You want a personal SFX library you fully own.
- A video needs foley: cloth, paper, eating, typing sounds.
- Budget is zero but a phone and household objects exist.

## Setup and inputs

- Phone with a voice recorder app that saves WAV if possible.
- Quietest room available; fans, TV, and traffic off or distant.
- Props gathered: shoes, keys, paper, water bowl, cardboard, tools.
- Headphones to monitor and review takes immediately.
- A list of needed sounds with variations (soft, hard, fast).

## Workflow

1. **Plan the sound list.** Write each effect plus 3 variations; recording extras now is cheaper than re-recording later.
2. **Quiet the room.** Close windows, silence notifications, record 10 seconds of room tone to judge noise and for editing.
3. **Get close, avoid clipping.** Place the phone 15-30 cm from the source, test the loudest hit, and lower gain or move back if it distorts.
4. **Perform the action.** Foley is acting: walk in place on gravel, twist celery for bone-like snaps, splash hands for water movement.
5. **Record multiple takes.** Capture 5-10 takes per sound with slight differences; games feel fake when one sample repeats identically.
6. **Label immediately.** Rename files clearly (`footstep_gravel_01.wav`) while you still remember what each take is.
7. **Edit tightly.** Trim silence, fade tiny clicks at edges, normalize sensibly, and remove rumble with a gentle high-pass filter.
8. **Layer for size.** Combine recordings: a door slam plus latch click plus room thump feels bigger than any single take.
9. **Back up the library.** Keep raw takes and edited versions in separate folders, synced somewhere safe.

## Worked example

Game footsteps: shoes on tile, sandals on concrete, and boots in a tray of gravel, five
takes each, trimmed and named. Layered under a character controller, they sell movement
instantly.

## Quality checks

- [ ] No clipping or phone-handling noise in final takes.
- [ ] Room noise is low enough that quiet sounds stay clean.
- [ ] Each effect has variations, not one repeated sample.
- [ ] Files are named, trimmed, and easy to find months later.
- [ ] Sounds work at game volume without harsh peaks.
- [ ] Raw recordings are kept for future re-edits.

## Pitfalls

- Recording far away in an echoey room, capturing mostly walls.
- One take per sound, causing obvious repetition in-game.
- Phone notifications or voices sneaking into takes.
- Over-normalizing, raising noise floor with the signal.
- Unlabeled files named `Recording_47` forever.
- Recording other people's private conversations; never do this.

## Practice drill

Record a 20-sound starter pack in one afternoon: UI click, coin-like clink, door,
footsteps on two surfaces, splash, paper, keyboard, and a success chime made from
glasses.
