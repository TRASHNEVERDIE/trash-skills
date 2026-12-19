---
name: android-accessibility-talkback-testing
description: Test Android screens with TalkBack, switch access, and large fonts so every flow works without sight or precise touch.
---

# Android Accessibility Talkback Testing

Accessibility is a release quality bar, not a polish step. Test with the actual assistive tech, in order, without looking at the screen.

## When to use

- Auditing a new screen or flow before release
- Fixing unlabeled buttons, tiny touch targets, or confusing focus order
- Responding to accessibility feedback from users or store review

## Key concepts

- contentDescription and importantForAccessibility
- Accessibility Scanner and Layout Inspector checks
- Touch target minimum 48dp and text scaling to 200 percent
- Live regions and state descriptions for dynamic content

## Workflow

1. Enable TalkBack and swipe through the screen in reading order, noting every stop
2. Give icon-only buttons a contentDescription that states the action, not the icon name
3. Merge related text into one focusable element where separate stops add noise
4. Announce async results such as saved or error through live regions
5. Test at largest font size and display size for clipped or overlapping text
6. Check colour contrast for text and essential icons against WCAG ratios
7. Repeat key flows with switch access or keyboard-only navigation

## Quality checks

- Every interactive element is reachable, labeled, and operable via TalkBack
- Focus order matches visual order and never traps or skips content
- Text remains readable and tappable at maximum font scale
- Errors are announced and associated with the field that caused them

## Pitfalls

- Putting contentDescription on decorative images, creating meaningless stops
- Relying on colour alone to show errors or selected state
- Custom views that draw text but expose nothing to accessibility services
- Testing only with the scanner and never with TalkBack itself
