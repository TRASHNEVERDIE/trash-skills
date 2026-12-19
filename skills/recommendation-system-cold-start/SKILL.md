---
name: recommendation-system-cold-start
description: Handle recommendation cold start for new users and items with onboarding signals, popularity fallbacks, and exploration.
---

# Recommendation System Cold Start

Handle recommendation cold start for new users and items with onboarding signals, popularity fallbacks, and exploration.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- New users see irrelevant recommendations
- New products never surface
- Popularity bias dominates

## Workflow
1. **Identify cold segments.** New user, new item, new user-item pair; each needs different fallback.
   - Note the inputs and assumptions used here before moving on.
2. **Collect onboarding signals.** Few high-value preference questions or category picks; keep friction low.
   - Save the evidence for this step where a reviewer can find it.
3. **Use content features.** Item attributes, text, images to recommend similar to known likes before interactions exist.
   - If this step fails, stop and fix it rather than working around it.
4. **Blend popularity carefully.** Popular-within-segment beats global popularity; decay stale bestsellers.
   - Compare the output against the previous step for unexplained jumps.
5. **Explore deliberately.** Reserve small slot share for uncertain items; measure learning value.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Set graduation criteria.** When interaction count suffices, shift weight from content/popularity to collaborative signals.
   - Flag anything surprising here instead of smoothing it over.
7. **Measure cold cohorts separately.** Click/conversion for new users and new items, not blended averages.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] New users get relevant first screen.
- [ ] New items receive measured exposure.
- [ ] Exploration share is capped and tracked.
- [ ] Cold-cohort metrics reported separately.

## Pitfalls
- Global top-10 for everyone.
- Long onboarding questionnaires.
- Never exploring, so new items starve.
- Blended metrics hiding cold failure.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
