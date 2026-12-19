---
name: roblox-daily-rewards
description: Implement daily login rewards for your own Roblox Studio game with streaks, server time, and safe claiming.
---

# Roblox Daily Rewards

Daily rewards should reward returning, not punish missing a day harshly. Use server time, save the streak, and make claiming idempotent.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding daily login rewards, streaks, or calendar rewards
- Fixing timezone, duplicate claim, or streak-reset issues
- Balancing a 7-day or 30-day reward track

## Workflow

1. Define track: 7 or 30 days, escalating value, best at end; day 1 already useful.
2. Server time only: os.time() on server (UTC) or defined reset hour; never trust client clock/date.
3. Save lastClaimDay (integer), streakCount, totalClaims; day = math.floor((os.time() - resetOffset) / 86400).
4. Claim flow: on join server checks eligibility, client shows UI; claim RemoteEvent re-checks, grants, updates streak, saves, then confirms.
5. Streak rules: claimed yesterday = streak+1; missed day = reset or grace/freeze; communicate clearly in UI.
6. Idempotency: double-click/lag/rejoin cannot grant twice same day; mark claimed and save promptly.
7. UI: calendar grid (claimed/today/upcoming), countdown to reset, reward preview; do not auto-claim silently.
8. Balance: dailies supplement gameplay, should not out-earn playing; avoid pay-to-repair-streak pressure.
9. Edge cases: new player, returning after months, DataStore failure (never reset streak on failed load), timezones.

### Day number and eligibility (server sketch)

```luau
local DAY = 86400
local function todayNumber()
  return math.floor(os.time() / DAY) -- UTC; add offset for custom reset
end
local function canClaim(data)
  return data.lastClaimDay ~= todayNumber()
end
```

## Quality checks

- [ ] Claiming twice in one day impossible, even with lag/rejoin
- [ ] Streak logic matches UI text exactly (reset vs grace)
- [ ] Server time decides day; device clock changes do nothing
- [ ] Failed load does not erase streak or grant free claim
- [ ] Countdown to next reward shown and roughly accurate
- [ ] Reward saved before player is told they claimed

## Pitfalls

- Using client os.time()/tick() for eligibility
- Resetting streak on missed day with no UI warning
- Granting before updating lastClaimDay, allowing duplicates
- Auto-claiming silently so players never see the track
- Daily reward worth more than an hour of gameplay
- Forgetting players joining minutes before reset
