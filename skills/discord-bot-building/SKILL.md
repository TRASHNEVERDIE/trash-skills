---
name: discord-bot-building
description: Build your own Discord bot with slash commands and helpful moderation tools.
---

# Discord Bot Building

Discord bots can welcome members, run polls, and help moderate your own server. Use the
official API, slash commands, and least-privilege permissions.

## When to use

- A welcome, roles, or info bot for your server
- Polls, reminders, or game-night organisers
- Moderation helpers like slowmode or filters you control
- Learning event-driven programming

## Workflow

1. **Create the app in the developer portal.**
   Add a bot user, copy the token into an environment variable, never into code.
2. **Enable only needed intents.**
   Message content intent only if truly required; justify privileged intents.
3. **Invite with minimal permissions.**
   Generate an invite URL with just the permissions your features use.
4. **Use slash commands.**
   Register commands, validate options, reply ephemerally for errors.
5. **Handle permissions in code.**
   Check the member's roles before moderation actions; log every action taken.
6. **Design moderation carefully.**
   Warnings before kicks, clear reasons, appeal path; humans make final calls.
7. **Store config per server.**
   Database keyed by guild ID; clean up when the bot leaves a server.
8. **Test in a private server.**
   Second account, edge cases, permission-denied paths, rate-limit handling.
9. **Follow Discord policy.**
   No self-bots, no scraping members, no automated mass DMs.

## Quality checks

- [ ] Bot works without Administrator permission
- [ ] Moderation actions are logged with who, whom, and why
- [ ] Errors reply politely instead of crashing the process
- [ ] Token is rotatable and stored outside the repo

## Pitfalls

- Using a user token or self-bot, which violates Discord terms
- Giving the bot Administrator just to make it work
- Auto-banning based on fragile keyword matches
- DMing server members who never opted in
