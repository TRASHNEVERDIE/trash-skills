---
name: roblox-game-health
description: Diagnose retention, session, and performance problems in a live Roblox game using analytics and structured checks.
---

# Roblox Game Health

## When to use
- Player counts falling without an obvious cause.
- Good click-through on the thumbnail but short sessions.
- Reviews or comments mentioning lag, bugs, or boredom.
- Before and after a big update, to measure what it changed.
- Deciding whether to fix, pivot, or sunset a game.

## Core principle
A live game is a funnel: discover, join, understand, enjoy, return,
spend. Find the narrowest stage first and fix that; polishing a
later stage while new players bounce in minute one wastes effort.

## Workflow

### 1. Establish the baseline
From Creator Hub analytics, record for the last 28 days: visits,
unique players, average session length, day-1 and day-7 retention,
and revenue per player if monetized. Compare against the previous
28 days, not against yesterday; weekends and holidays distort
single-day reads.

### 2. Read the funnel stage by stage
- Discovery: impressions versus joins tells you if the thumbnail
  and title still promise something players want.
- First minute: if median session is under three minutes, the
  problem is onboarding or a broken first impression.
- Core loop: sessions that end mid-loop suggest grind walls or
  confusion about the next goal.
- Return: healthy sessions but weak day-1 retention means no
  reason to come back tomorrow.

### 3. Segment before concluding
Split by platform (phone, tablet, PC, console), new versus
returning players, and country or language where available.
Averages hide the story: a game can be thriving on PC while its
mobile controls quietly kill half its audience.

### 4. Check performance like a player
- Join on the weakest device you can, on a fresh account.
- Watch memory, frame rate, and load time in the developer console.
- Look for runaway scripts, unanchored part physics, and effects
  that spawn without cleanup.
- Test in a full server; many problems only appear at capacity.

### 5. Audit the first ninety seconds
Play as a stranger: How long until the first fun action? Is the
goal visible without reading paragraphs? Does anything block,
lag, or demand payment before value is shown? Record the session
and watch it back at double speed; friction becomes obvious.

### 6. Correlate changes with outcomes
Keep a simple changelog with dates of updates, price changes, and
ad campaigns. Overlay it on the metrics. A retention drop that
starts the day a tutorial changed is a clue, not a coincidence.
Change one major variable at a time when you can afford to.

### 7. Listen, then verify
Mine comments and community posts for repeated themes, then check
each theme against data. Players report symptoms ("boring after
level 10"); data locates the cause (a tenfold cost jump at level
10). Fix causes, announce symptoms addressed.

### 8. Prioritize fixes by leverage
Rank candidate fixes by players affected, severity, and build cost.
A crash on join for one phone model outranks a new cosmetic. Ship
the top fix, measure for several days, then move to the next.
Resist bundling five fixes and learning nothing.

### 9. Set health thresholds
Decide in advance what numbers trigger action: for example,
day-1 retention below a chosen floor for a week, or session length
down 20 percent after an update. Thresholds turn panic into a
routine check.

## Quality checks
- Every conclusion cites a metric, a segment, and a date range.
- At least one check was done on a real low-end device.
- Fixes were measured after release, not assumed to work.
- The changelog is updated so the next diagnosis starts informed.

## Common pitfalls
- Reacting to a single bad day caused by platform outages or
  school schedules.
- Copying a competitor's update to fix a problem you do not have.
- Adding content when the real issue is that new players never
  reach the existing content.
- Trusting your own play sessions; you know where everything is.
- Ignoring exploiters and broken economies, which quietly drive
  honest players away.
- Measuring only total players while retention rots underneath.

## Deliverable
A short health report: baseline numbers, the weakest funnel stage,
top three fixes ranked by leverage, and the date you will re-check.
