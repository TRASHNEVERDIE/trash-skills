---
name: screen-reader-testing-protocol
description: Test with screen readers (NVDA, JAWS, VoiceOver, TalkBack) using task-based protocols and defect reporting.
---

# Screen Reader Testing Protocol

Test with screen readers (NVDA, JAWS, VoiceOver, TalkBack) using task-based protocols and defect reporting.

## When to use

- Verifying a flow works without sight
- Accessibility audit findings need reproduction steps
- Designers/developers have never heard their product

## Workflow

1. **Set up real combinations** — NVDA+Chrome/Firefox, VoiceOver+Safari, TalkBack+Chrome; note versions in every report.
2. **Navigate three ways** — by headings/landmarks, by tab order, and by reading order — each exposes different defects.
3. **Run core tasks end-to-end** — complete the top user goals by ear only; log where announcements mislead or go silent.
4. **Check names, roles, values** — every control announces purpose and state; images have meaningful or null alt appropriately.
5. **Test dynamic changes** — errors, toasts, modals, and live regions announce without stealing focus inappropriately.
6. **Write reproducible defects** — steps, expected vs actual announcement, severity by task impact, suggested fix pattern.
7. **Involve blind users** — expert testing finds defects; users who rely on screen readers daily judge real usability.

## Quality checks

- [ ] Tested on at least two screen reader/browser pairs
- [ ] Heading, tab, and reading order all checked
- [ ] Core tasks completed by ear
- [ ] Dynamic content announcements verified
- [ ] Defects include expected vs actual speech

## Pitfalls

- **Testing with monitor on and mouse in hand:**
- **Alt text reading 'image of image':**
- **Focus jumping to top after every action:**
- **Treating automated checker output as sufficient:**

## Deliverable

A screen-reader test report with task results, defects, and fix patterns.


## Notes

- Version artifacts with dates so teams know which guidance is current.
- Keep raw evidence linked from every claim so a skeptic can audit the reasoning.
- Prefer the smallest test that could change your mind over a comprehensive study.
