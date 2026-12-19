---
name: discord-bot-slash-commands
description: Build a Discord bot with slash commands, permissions checks, and interaction responses within Discord's developer terms.
---

# Discord Bot Slash Commands

Slash commands are Discord's supported interface: discoverable, typed, and permission-aware. Design commands around what server admins allow.

## When to use

- Utility, moderation-assist, or game-info bots for servers you manage
- Slash commands with options, choices, and autocomplete
- Buttons, select menus, and modals for multi-step flows

## Key concepts

- Discord application, bot token, and privileged intents
- Application command registration, global versus guild scope
- Interaction responses: reply, deferReply, followUp
- Permission checks for both the bot and the invoking user

## Workflow

1. Register the application and request only the intents and permissions the bot needs
2. Define slash commands with clear names, descriptions, and typed options
3. Register commands to a test guild first for instant updates during development
4. Defer replies for slow work so interactions do not time out at three seconds
5. Check the invoking user's permissions before moderation-style actions
6. Handle rate limits and reconnects through the library, not manual retries
7. Publish a privacy note if the bot stores any user or server data

## Quality checks

- Commands appear and work in a test guild before global rollout
- Permission-denied paths explain what is missing
- Slow operations defer and complete without interaction errors
- The bot requests no privileged intent it does not use

## Pitfalls

- Requesting administrator permission by default
- Storing message content without need or disclosure
- Automating user accounts, which violates Discord terms; bots only
- Hardcoding the token in source shared with others
