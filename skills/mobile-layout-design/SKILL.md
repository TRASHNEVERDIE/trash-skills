---
name: mobile-layout-design
description: Design mobile-first layouts that fit small screens comfortably, with thumb-friendly targets, readable type, and no horizontal scrolling.
---

# Mobile Layout Design

## When to use

Use this skill when designing or fixing any interface that will be
used mainly on phones: websites, web apps, checkout flows, forms,
dashboards, and content pages. It is the right starting point even
if a desktop version also exists, because constraints discovered
on mobile usually improve the larger layout too.

## Core principle

Design for the smallest common screen, one thumb, bright sunlight,
and an interrupted user. If it works there, scaling up is easy.
If it only works on a large monitor, it does not work.

## Workflow

### 1. Set the constraints

- Design at 360-390 CSS pixels wide first; test at 320 as the
  stress case for older and smaller devices.
- Assume touch only: no hover states for essential actions, no
  tiny links packed together.
- Assume slow networks and mid-range hardware: budget images and
  scripts so the first screen appears quickly.

### 2. Prioritize ruthlessly

- One primary action per screen, placed where the thumb rests:
  the lower half, ideally a full-width button or bottom bar.
- Move secondary actions into menus, overflow, or below the fold
  rather than shrinking everything to fit.
- Stack content in a single column by default. Two columns only
  for small, equal items like stat pairs or thumbnail grids.
- Cut or defer anything that does not serve the screen's main job.

### 3. Type and spacing that fit

- Body text at least 16px, which also prevents automatic zoom on
  form inputs in some browsers.
- Line height around 1.4-1.6 for body copy; lines that are too
  tight feel cramped on small screens.
- Touch targets at least 44x44 pixels, with clear space between
  neighboring targets.
- Padding that breathes: 16-20px screen margins are a safe base;
  cramming to the edges looks cheap and causes mis-taps.
- Headings sized for the small screen first, not desktop sizes
  squeezed down.

### 4. Navigation and structure

- Bottom navigation for the 3-5 most important destinations in an
  app-like product; a simple top bar with a menu for content sites.
- Keep the current location obvious: highlighted tab, clear title.
- Sticky headers should be slim; every pixel they take is content
  the user cannot see. Consider hiding on scroll down, showing on
  scroll up.
- Forms: one field per row, labels above inputs, correct input
  types so the right keyboard appears, and inline errors that
  name the fix.

### 5. Media and tables

- Images scale to container width, keep aspect ratio, and never
  force horizontal scrolling.
- Tables: transform into stacked cards, or allow horizontal
  scroll inside the table area only, with a visible hint. Never
  let the whole page scroll sideways.
- Video and embeds use a 16:9 or 4:5 wrapper that shrinks with
  the screen.

### 6. Test on real conditions

- Test on an actual phone, one-handed, outdoors if possible.
- Rotate to landscape and check nothing breaks or traps the user.
- Increase system font size and confirm layout survives.
- Test with the keyboard open: the focused field and its submit
  button must remain reachable.

## Quality checks

- No horizontal scrollbar at any width from 320px upward.
- Primary action reachable by thumb without regripping the phone.
- All text readable without pinch-zooming.
- Tap targets pass the fat-finger test: no two actions so close
  that errors are routine.
- First screenful answers: where am I, what can I do, what next?
- Layout holds with long words, long names, and translated text
  that runs 30 percent longer.

## Common pitfalls

- Shrinking a desktop layout instead of redesigning priorities.
- Fixed pixel widths, absolute positioning, and elements that
  overflow when content changes.
- Hover-only menus and tooltips carrying essential information.
- Tiny gray text that vanishes in sunlight.
- Popups and banners covering most of the first screen.
- Bottom bars colliding with the phone's home indicator or
  browser chrome; respect safe-area insets.
- Testing only in a desktop browser's device emulator, which
  hides real touch, keyboard, and performance problems.
