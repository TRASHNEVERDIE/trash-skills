---
name: vertical-video-export-settings
description: Export vertical video with resolution, bitrate, frame rate, and color settings that survive platform compression.
---

# Vertical Video Export Settings

## When to use

Use when uploads look soft, washed out, or stutter despite sharp originals.

## Workflow

1. Export 1080x1920 for standard vertical; avoid upscaling low-res sources and expecting sharpness.
2. Match frame rate to source, typically 30fps for talking, 60 only if motion needs it.
3. Use a high bitrate H.264 export so platform re-compression starts from quality.
4. Export in SDR Rec.709 unless you have tested HDR handling on target platforms.
5. Keep audio at consistent loudness with no clipping peaks.
6. Upload over stable connection and wait for HD processing before judging quality or sharing.

## Quality checks

- Export matches source frame rate and aspect ratio.
- Text edges stay sharp after platform processing.
- Colors match the edit on a phone screen.
- Audio loudness matches feed neighbors.

## Pitfalls

- Exporting 4K vertical that platforms crush unpredictably with huge files.
- Frame-rate conversion causing judder on pans.
- HDR exports looking washed out on SDR feeds.
- Judging quality seconds after upload before processing finishes.

## Notes

- Judge the result on a phone at normal brightness and volume, in the feed context where viewers will meet it.
- Keep one variable changing at a time when testing, and record what you changed with the date.
- If a platform feature or limit differs from this playbook, follow the current in-app guidance and update your notes.


## Quick start
- Start with the smallest version: one video, one audience, one clear payoff.
- Film or draft it today rather than perfecting the plan; review the result against the quality checks above.
- Note the single biggest weakness you see, fix only that in the next attempt, and compare.
- Keep examples that worked in a swipe file with dates so patterns are easy to spot later.
