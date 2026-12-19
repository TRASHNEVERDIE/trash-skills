---
name: email-template-design
description: Design responsive email templates that render across clients, load fast, and drive one clear action.
---

# Email Template Design

## When to use
- Building newsletters, promotions, receipts, or onboarding emails.
- Fixing emails that break in Outlook or on mobile phones.
- Creating a reusable template system for a marketing team.
- Designing transactional emails such as password resets.

## Workflow
1. Define the email's one primary action: read, buy, confirm, reply.
   Secondary links must not compete with the main button.
2. Design at 600-640 px wide for desktop, stacking to a single column
   on mobile. Most opens happen on phones; design mobile first.
3. Write the subject line and preheader together, under about 50 and
   90 characters respectively, without clickbait or spam trigger words.
4. Build hierarchy: logo, headline, short intro, image or content
   blocks, call-to-action button, footer with legal details.
5. Use live text for headlines and body, not text baked into images.
   Many clients block images by default; the message must survive that.
6. Style buttons as real HTML buttons with padding, at least 44 px tall,
   full-width on mobile, with contrast of 4.5:1 or better.
7. Use web-safe font stacks (Arial, Helvetica, Georgia) with fallbacks;
   custom fonts fail in several major email clients.
8. Compress images, set explicit width and height, write alt text,
   and keep total email weight lean, ideally under about 100 KB of HTML.
9. Include a plain-text version, physical address where required,
   and a clear unsubscribe link that works in one click.
10. Test in real clients or a rendering tool: Gmail, Apple Mail,
    Outlook, dark mode, and images-off mode.
11. Check links, tracking parameters, personalization fallbacks such
    as "there" when a first name is missing, and merge-tag spelling.
12. Send a seed test to the team, click every link, and verify the
    landing page matches the email's promise.

## Quality checks
- Message is clear with images blocked and in dark mode.
- Layout stacks correctly at 320-375 px wide without horizontal scroll.
- One primary button, obvious above and below the fold.
- Alt text describes images meaningfully for screen readers.
- Unsubscribe, address, and sender identity are present and honest.
- No broken links, placeholder text, or unfilled merge tags remain.

## Pitfalls
- One giant image email that is blank when images are blocked.
- Tiny 12 px body text and tap targets too small for thumbs.
- Designing only in a browser preview, never testing Outlook.
- White text on transparent images that vanish in dark mode.
- Multiple competing calls to action with equal visual weight.
- Copying another brand's email design, copy, or imagery.
