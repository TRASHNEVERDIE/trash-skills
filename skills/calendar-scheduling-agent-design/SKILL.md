---
name: calendar-scheduling-agent-design
description: Design a scheduling agent that proposes times across timezones, respects buffers and preferences, and confirms before booking.
---

# Calendar Scheduling Agent Design

Design a scheduling agent that proposes times across timezones, respects buffers and preferences, and confirms before booking.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Meeting coordination eats hours
- Timezone errors recur
- Double-bookings slip through

## Workflow
1. **Capture preferences.** Working hours, buffers, focus blocks, meeting length defaults, locations/video links.
   - Note the inputs and assumptions used here before moving on.
2. **Normalize timezones.** Store instants in UTC, display in each participant's zone, handle DST transitions explicitly.
   - Save the evidence for this step where a reviewer can find it.
3. **Propose ranked options.** Offer few slots scored by preference fit, not a wall of availability.
   - If this step fails, stop and fix it rather than working around it.
4. **Hold then confirm.** Tentative hold with expiry while awaiting replies; confirm only on acceptance.
   - Compare the output against the previous step for unexplained jumps.
5. **Handle reschedules.** Detect conflicts on change, propose alternatives, notify all parties once.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Respect privacy.** Free/busy only for external parties; never expose event titles by default.
   - Flag anything surprising here instead of smoothing it over.
7. **Log decisions.** Record why a slot was chosen and who approved, for dispute resolution.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] No double-booking under concurrent requests.
- [ ] Times display correctly across DST.
- [ ] External parties see free/busy only.
- [ ] Holds expire and release slots.

## Pitfalls
- Booking without confirmation.
- Assuming everyone's timezone.
- Ignoring buffers between meetings.
- Exposing private calendar details.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
