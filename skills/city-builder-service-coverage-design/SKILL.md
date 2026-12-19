---
name: city-builder-service-coverage-design
description: Design city-builder service coverage for fire, health, and education that shapes how players lay out districts.
---

# City Builder Service Coverage Design

Coverage radii turn building placement into a spatial puzzle. Overlap waste and road access decide whether districts thrive.

## When to use

- Players plop services randomly with no planning
- Coverage overlays confuse more than they help
- Districts fail for reasons players cannot diagnose

## Workflow

1. **Define coverage by road distance**
   Services reach along roads, not as circles, so layout and traffic matter.

2. **Show coverage honestly**
   Overlay colors buildings served, underserved, and unserved; update live while placing.

3. **Scale capacity, not just radius**
   A clinic serves N citizens; dense districts need bigger facilities, not just nearer ones.

4. **Price overlap as waste**
   Upkeep costs make double-covering the same blocks a real budget decision.

5. **Chain service tiers**
   Basic clinic, hospital, research center unlock with population, each with wider reach.

6. **Diagnose failures in UI**
   Clicking an unhappy building lists missing services by name and distance.

## Quality checks

- Players plan districts around service hubs
- Overlay predicts served status accurately
- Dense areas need capacity upgrades, not just more clinics
- Budget pressure prevents covering everything maximally

## Pitfalls

- Circular radii ignoring rivers and road layout
- Coverage shown but capacity hidden, causing mystery failures
- Services so cheap placement never matters
- Failure messages that blame citizens instead of missing services
