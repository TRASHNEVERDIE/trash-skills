---
name: chat-interface-ui-design
description: Design chat interfaces: message bubbles, composer, reactions, and conversation states.
---

# Chat Interface Ui Design

Design chat interfaces: message bubbles, composer, reactions, and conversation states.

## When to use
- A product needs messaging that feels familiar and fast.
- Long messages, media, and links break the layout.
- Read receipts, typing, and errors need clear states.

## Inputs to gather first
- Message types: text, media, files, system notices.
- Platform conventions for iOS, Android, or web.
- Moderation, blocking, and reporting needs.

## Workflow
1. Design bubble grouping for consecutive messages.
2. Handle long words, links, and code without overflow.
3. Make composer grow gracefully and keep send reachable.
4. Define states: sending, sent, read, failed, retry.
5. Place timestamps and reactions without clutter.
6. Test with screen readers and large text settings.

## Quality checks
- [ ] Failed messages are obvious and retryable.
- [ ] Media keeps aspect ratio and loads progressively.
- [ ] Composer never hides the latest message.
- [ ] System notices look different from user messages.

## Pitfalls
- Copying a chat look without its states.
- Timestamps on every single bubble.
- No plan for blocked or reported users.

## Deliverable
Chat component set, state matrix, and accessibility notes.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.
