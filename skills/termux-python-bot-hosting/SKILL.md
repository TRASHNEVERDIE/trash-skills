---
name: termux-python-bot-hosting
description: Run a small personal Python bot or script service in Termux with process supervision, logging, and restart behaviour.
---

# Termux Python Bot Hosting

A phone can host a lightweight bot for personal use if you respect battery, network, and platform rules. Supervision matters more than the bot code.

## When to use

- Personal Telegram or Discord bots within platform terms
- Home automation helpers or notification relays
- Learning projects that need an always-on small script

## Key concepts

- Python in Termux with venv and pinned requirements
- nohup, tmux, or termux-services for supervision
- Rotating logs and health checks
- Wake locks and battery optimisation trade-offs

## Workflow

1. Create a venv and pin dependencies; Termux Python differs from desktop builds
2. Keep tokens in environment variables or a private file outside shared storage
3. Run under tmux or a service supervisor so crashes restart with backoff
4. Log to a rotating file and add a simple health or heartbeat check
5. Handle network loss with reconnect backoff instead of busy loops
6. Respect the platform's bot rules: rate limits, no spam, no fake engagement
7. Plan for phone restarts: a boot script or documented manual start

## Quality checks

- Bot survives app restarts and reconnects after network loss
- Logs show restarts, errors, and rate-limit responses
- Tokens never appear in logs, screenshots, or shared folders
- Battery and data usage are known and acceptable

## Pitfalls

- Hardcoding bot tokens in code that gets shared or backed up publicly
- Ignoring rate limits until the bot is banned
- Assuming the phone is a server with guaranteed uptime
- Running bots that violate platform rules, such as spam or fake engagement
