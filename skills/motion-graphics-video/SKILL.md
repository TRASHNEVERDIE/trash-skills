---
name: motion-graphics-video
description: Build motion graphics explainers and promos rendered with code, using shapes, icons, charts, and timed text.
---

# Motion Graphics Video

## When to use
- Explaining a product, app, or process in under a minute.
- Promo clips for a service, event, or launch.
- Animated charts and numbers for social posts.
- Intros, transitions, and lower-third packages for a channel.

## Format defaults
- Vertical 1080x1920 for shorts, 1920x1080 for landscape promos.
- 30 fps; use 60 only for fast pans or detailed chart motion.
- One message per scene, scenes of 2–4 seconds.
- Brand palette and two fonts maximum, defined up front.

## Core principle
Motion must carry meaning: things enter because they matter, move
because they change, and leave because they are done. Decorative
movement without a reason reads as noise and tires viewers.

## Workflow

### 1. Script to a word budget
At a comfortable pace, speech runs about 2.5 words per second.
A 30-second explainer holds roughly 75 words. Write the script,
then cut it by a quarter; visuals will carry the rest. Mark the
one sentence the viewer must remember.

### 2. Storyboard as a scene list
For each scene write: the spoken line, the single visual idea,
and the transition out. If a scene needs two visual ideas, split
it. Keep a consistent grid: margins, title zone, and footer zone
stay fixed so cuts feel calm.

### 3. Build a component kit in code
Reusable pieces: title block, icon badge, stat counter, progress
bar, chart, card, arrow, checkmark. Parameterize color and text.
With Remotion, Canvas, or SVG plus a timeline, components keep a
series visually consistent and fast to produce.

### 4. Animate with a shared motion language
Define standard durations (for example 0.4s entrances) and two or
three easing curves used everywhere. Stagger grouped items by
60–100 ms. Overshoot slightly on playful brands, none on serious
ones. Consistency is what separates designed from assembled.

### 5. Charts that tell one story
Animate bars growing or lines drawing, highlight the one data
point that matters, and label directly instead of using legends.
Start bar axes at zero. Round numbers for the screen; precision
belongs in a report, not a three-second scene.

### 6. Typography as hierarchy
Big claim, small support. Animate words in by line or phrase,
not letter by letter unless the word itself is the subject.
Ensure contrast ratios survive phone brightness outdoors, and
never set body text below a size readable at arm's length.

### 7. Audio bed and accents
A steady music loop at low volume, whooshes only on major
transitions, a soft tick on counters. Duck music under voice.
Confirm every track and effect is licensed for commercial use
if the video promotes anything.

### 8. Render and version
Render deterministically frame by frame, encode H.264 with
ffmpeg, and export both a captioned and clean version. Burned-in
captions help muted autoplay; keep them inside safe zones.

## Quality checks
- Muted viewing still delivers the main message.
- Every scene passes the one-idea test.
- Numbers on screen match the script exactly.
- No element enters without a reason or lingers after its point.
- Brand colors and fonts match the source guidelines.
- Text never collides with platform UI in vertical exports.

## Common pitfalls
- Cramming a full pitch deck into 30 seconds.
- Stock icons in five different styles.
- Charts animating so long the viewer forgets the question.
- Transitions fancier than the content they connect.
- Tiny legal text that is unreadable yet still required; plan
  its placement and duration honestly.
- Rendering text as images at low resolution, causing blur.

## Deliverable
The MP4 in required aspect ratios, the scene list, and the
component kit code ready for the next video in the series.
