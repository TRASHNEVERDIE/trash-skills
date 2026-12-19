---
name: whatsapp-bot-basics
description: Set up official WhatsApp Business API auto-replies within Meta's rules.
---

# WhatsApp Bot Basics

Businesses can automate greetings, catalogues, and order updates through the official
WhatsApp Business Platform. Stay within policy: opt-in contacts, approved templates, no
spam.

## When to use

- Answering common questions for your own business number
- Sending order updates customers requested
- A catalogue and hours menu for your shop
- Routing chats to a human when needed

## Workflow

1. **Use the official platform.**
   Register via Meta Business with a number you control; avoid unofficial libraries.
2. **Verify your business.**
   Complete display name and verification steps; keep profile info accurate.
3. **Collect opt-in first.**
   Only message people who agreed; record when and how they opted in.
4. **Design template messages.**
   Use approved templates outside the 24-hour window; keep them useful, not promotional
   spam.
5. **Build a simple menu flow.**
   Greeting, options, FAQ answers, and an easy talk-to-admin escape to a human.
6. **Handle webhooks securely.**
   Verify signatures, respond fast, process messages idempotently to avoid double
   replies.
7. **Respect quality limits.**
   Watch your quality rating; too many blocks or reports restricts your number.
8. **Protect customer data.**
   Store chats minimally, restrict staff access, never sell contact lists.
9. **Test with your own number.**
   Full flow, opt-out keyword, after-hours message, human handover.

## Quality checks

- [ ] Every recipient opted in and can stop messages easily
- [ ] Templates approved and free of misleading claims
- [ ] A human can take over any conversation quickly
- [ ] Number quality rating stays healthy

## Pitfalls

- Using unofficial automation that risks a permanent number ban
- Blasting promotions to bought or scraped contact lists
- Messaging people who never contacted your business
- Pretending the bot is a human when asked
