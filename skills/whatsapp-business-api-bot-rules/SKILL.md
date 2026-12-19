---
name: whatsapp-business-api-bot-rules
description: Design WhatsApp customer messaging with the official Business Platform: templates, 24-hour windows, and opt-in consent.
---

# Whatsapp Business Api Bot Rules

WhatsApp business messaging runs on consent and templates outside the 24-hour service window. Unofficial automation risks number bans.

## When to use

- Order updates, appointment reminders, and support replies for a business
- Catalogue and click-to-WhatsApp ad follow-ups
- Migrating from manual replies to the official API or a BSP

## Key concepts

- WhatsApp Business Platform and Business Solution Providers
- Message templates with categories: marketing, utility, authentication
- 24-hour customer service window rules
- Opt-in, opt-out, and quality rating monitoring

## Workflow

1. Confirm the use case fits official channels; never automate a personal number with unofficial libraries
2. Collect explicit opt-in before marketing messages and honour opt-out immediately
3. Design templates for outside-window messages and get them approved before launch
4. Use free-form replies only inside the 24-hour window after a user message
5. Handle webhooks for delivery, read, and failure statuses
6. Monitor quality rating and block rates; pause campaigns that draw complaints
7. Keep a human handoff path for conversations the bot cannot resolve

## Quality checks

- Every marketing recipient has recorded opt-in
- Template messages match their approved category and content
- Opt-out stops messages immediately and permanently
- Quality rating stays healthy with low block and report rates

## Pitfalls

- Using unofficial WhatsApp automation libraries that risk a permanent ban
- Sending marketing templates to users who never opted in
- Disguising marketing as utility templates to dodge rules
- No human fallback, trapping customers in bot loops
