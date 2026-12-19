---
name: roblox-simulator-design
description: Design a simulator loop with pets, eggs, and progression balance for your own Roblox game.
---

# Roblox Simulator Design

## When to use

- You are building a clicker or simulator: train, earn, hatch, unlock areas.
- Progression stalls or explodes and numbers stop meaning anything.
- Pets and eggs need rarity, odds, and balance design.
- Players ask what to do after the first area.

## The loop

- Do an action, gain stat or currency, buy upgrade, unlock area, repeat bigger.
- Pets multiply earnings and give collection goals.
- Eggs convert currency into chance, so odds must be honest and visible.
- Rebirth or prestige resets numbers while keeping collection pride.

## Workflow

1. Pick a theme you can build assets for: mining, lifting, racing, cooking.
2. Define the core action and make it satisfying with animation, sound, and numbers.
3. Price the first upgrade within the first minute of play.
4. Build areas gated by stat or currency, each visually distinct.
5. Design pet tiers with clear multipliers and a collection index UI.
6. Set egg odds that sum to 100 percent and display them in game.
7. Roll eggs on the server; the client only plays the hatch animation.
8. Cap equipped pets and total multiplier so balance stays predictable.
9. Add quests and achievements to guide players between areas.
10. Design rebirth: requirement, permanent bonus, and what is kept.
11. Spreadsheet earnings per minute at each stage to find stalls.
12. Add trading only with strong duplication defenses and clear warnings.
13. Make idle gains modest and capped so active play still matters.
14. Test a fresh account run and time each area unlock.
15. Plan updates as new areas and pet sets, not just bigger numbers.

## Balance habits

- Use multipliers sparingly; five small bonuses beat one huge one.
- Rarity should mean something: common pets still useful early.
- Pity or guaranteed progress softens bad luck without removing excitement.
- Show exact odds and never change them silently.

## Quality checks

- [ ] Egg odds displayed and match server rolls.
- [ ] First upgrade and first pet come quickly.
- [ ] Area gates match realistic earnings.
- [ ] Rebirth keeps paid items and collection progress as promised.
- [ ] Numbers stay readable with abbreviations like K, M, B.

## Pitfalls

- Copying another simulator's pets, map, and UI.
- Hidden odds or misleading rarity colors.
- Selling overpowered pets that make free pets pointless.
- Areas that are recolors with bigger price tags only.
- Infinite stacking multipliers that break every future update.
