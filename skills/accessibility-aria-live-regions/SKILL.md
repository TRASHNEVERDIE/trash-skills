---
name: accessibility-aria-live-regions
description: Announce dynamic updates to screen readers with aria-live regions, roles status/alert, and timing discipline.
---

# Accessibility Aria Live Regions

Announce dynamic updates to screen readers with aria-live regions, roles status/alert, and timing discipline.

## When to use

- Toast/search results/cart updates not announced
- Screen reader users miss async changes
- Live region announcements are noisy or duplicated

## Workflow

1. Add persistent live region in DOM from page load (empty), update its textContent when announcement needed — inserting region+content together often missed
2. Use role=status (polite) for confirmations/results count, role=alert (assertive) sparingly for errors needing immediate attention
3. Clear then set text (or alternate) so repeated same message re-announces; keep messages concise
4. Do not move focus for status updates; focus only for modal/errors requiring action
5. Avoid aria-live on rapidly changing content (timers, typing) — announce summaries on pause/completion
6. Test with NVDA/JAWS/VoiceOver: message announced once, at right priority

### Example: Live region

```
<div class='sr-only' role='status' aria-live='polite' id='announcer'></div>
// JS: announcer.textContent=''; requestAnimationFrame(()=>announcer.textContent='3 results found');
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Async updates announced once politely
- [ ] Errors assertive but not duplicated
- [ ] Focus not stolen by status messages

## Pitfalls

- Creating live region dynamically with content already inside
- aria-live=assertive for routine updates interrupting user
- Announcing every keystroke/result churn

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
