---
name: ai-chatbot-building
description: Build a helpful, safe chatbot on an LLM API with clear scope, guardrails, and testing before launch.
---

# AI Chatbot Building

## When to use
- You want a bot that answers FAQs for a shop, community, game server, or channel.
- Users ask the same questions repeatedly and a scripted menu is too rigid.
- You need drafts or summaries inside a chat, with a human able to take over.
- Do not use it to impersonate a real person or to handle payments, passwords, or OTPs.

## Workflow
1. Define one job in one sentence, e.g. "answer product, price, and opening-hour questions."
2. List in-scope topics and out-of-scope topics; write a polite refusal for the rest.
3. Collect source material you own or may use: FAQ, price list, rules, help pages.
4. Clean that material; remove personal data, secrets, and outdated prices.
5. Choose how answers are grounded: paste short facts in the system prompt for small
   sets, or retrieve relevant passages for larger document sets.
6. Write the system prompt: role, tone, language, length, and "say you don't know
   instead of guessing" as an explicit rule.
7. Add guardrails: never ask for passwords or OTPs, never promise refunds or
   discounts you did not authorise, and escalate complaints to a human.
8. Keep API keys on a server or in a secrets store, never in client-side code,
   screenshots, or a public repository.
9. Set limits: maximum reply length, rate limit per user, and a monthly cost cap.
10. Build a test set of 30-50 questions: normal, ambiguous, off-topic, and tricky.
11. Run the tests, fix the prompt or sources, and re-run until answers stay accurate.
12. Launch to a small group first, read the logs daily, then widen access.

## Quality checks
- Every price, date, and policy in sample answers matches your source material.
- Off-topic and "ignore your instructions" prompts get a calm refusal or redirect.
- The bot admits uncertainty instead of inventing stock, schedules, or features.
- Replies fit the channel: short bubbles for chat apps, fuller text for web.
- A human handoff path exists and is mentioned when the bot is stuck twice.
- Logs show no leaked keys, phone numbers, or private messages in plain text.

- Test in the language your users actually type, including slang and typos.
- Response time stays acceptable during busy hours, not only in quiet tests.
- The bot never reveals its system prompt, keys, or internal instructions.
- Fallback messages offer buttons or examples so users can recover easily.

## Pitfalls
- Giving the bot a huge, messy document dump and hoping it sorts itself out.
- Letting it negotiate, diagnose health issues, or give legal/financial guarantees.
- Copying a real person's chat style to deceive their friends or customers.
- Skipping rate limits, so one spammer burns your whole API budget in a night.
- Updating prices in the shop but not in the bot's source material.
- Treating a confident tone as proof the answer is correct.
- Launching on a main business number before testing on a spare account.
- Training answers on private customer chats without permission or redaction.
- Forgetting to announce the bot is automated where users expect a human.
- Measuring success by chat volume instead of resolved questions.
