---
name: kinetic-typography-promo
description: Make text-driven promo and opener videos where animated words, rhythm, and sound carry the message.
---

# Kinetic Typography Promo

## When to use
- Launch teasers, event openers, and sale announcements.
- Lyric-style clips and quote videos.
- Brand manifestos where the words are the product.
- Intros for a channel, podcast, or stream.

## Format defaults
- Vertical 1080x1920 for social promos; 1920x1080 for openers.
- 30 or 60 fps; fast text moves look better at 60.
- 5–20 seconds; every word earns its screen time.
- One display font family, two weights, strict palette.

## Core principle
In kinetic type, timing is the design. Words should land on the
beat, move the way they mean (a heavy word drops, a fast word
zips), and leave before they become wallpaper.

## Workflow

### 1. Cut the script to a chant
Write the message, then remove every word that is not load-bearing.
Aim for short phrases of two to five words per screen. Mark the
single hero phrase that gets the biggest treatment and the final
frame: name, date, or call to action.

### 2. Choose type with a voice
Pick a font whose personality matches the message: condensed and
tall for urgency, rounded for friendliness, serif for elegance.
Check the license covers commercial video use. Test the longest
word at full size; it decides your maximum scale.

### 3. Storyboard the rhythm
Map phrases to a beat grid from your music track. Decide per
phrase: entrance style, hold duration, exit style. Vary the
pattern every few phrases so viewers cannot predict the next
move, but keep a consistent rule for emphasis words.

### 4. Build animation primitives in code
Reusable moves: slide with mask reveal, scale punch, letter
stagger, word swap in place, tracking expansion, rotation snap.
Implement them as functions of time in Canvas, Remotion, or
SVG so timing is frame-accurate and repeatable across versions.

### 5. Use scale and space dramatically
Fill the frame with one word, then cut to tiny text in a corner
for contrast. Align to a grid even when it looks chaotic;
intentional misalignment reads as energy, accidental as error.
Keep critical words inside platform safe zones in vertical cuts.

### 6. Color and background discipline
Background stays quiet: solid, subtle gradient, or slow-moving
texture. Accent color reserved for the words that matter most.
If everything is highlighted, nothing is. Check contrast at
phone brightness in daylight.

### 7. Sound as the metronome
Cut and land words on beats, add whoosh or click accents only
on major moves, and let the final frame hit with the music's
resolution. License the track for the intended use, or compose
a simple loop so rights are never in question.

### 8. Render and adapt
Render deterministically, encode with ffmpeg to H.264 MP4.
Produce alternate aspect ratios by re-laying out text, not by
cropping. Export the final frame as a static poster version.

## Quality checks
- Readable at full speed on first viewing, no pausing needed.
- The hero phrase is unmistakably the peak.
- Final frame holds long enough to read and remember.
- No word is clipped by frame edges or platform UI.
- Motion styles match word meanings rather than randomizing.

## Common pitfalls
- Full sentences on screen; viewers read slower than you think.
- A new font or effect for every phrase.
- Text moving during its hold, forcing eyes to chase it.
- Music whose beat grid fights the phrase lengths.
- Using a famous song or movie quote without rights.
- Ending without a clear name, date, or next step.

## Deliverable
The MP4 in each required aspect ratio, a poster frame, and the
timing map so copy changes can be re-rendered quickly.
