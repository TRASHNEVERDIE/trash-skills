---
name: unreal-gameplay-tags-queries
description: Organize Unreal state and abilities with Gameplay Tags and tag queries instead of booleans and enums.
---

# Unreal Gameplay Tags Queries

Hierarchical tags like State.Stunned or Damage.Fire let systems ask flexible questions without hard-coded references between them.

## When to use

- Status effects, damage types, and states keep multiplying
- Abilities need blocking and cancel rules
- Designers need to query combinations without code changes

## Workflow

1. **Design the tag hierarchy**
   Group by domain: State, Damage, Ability, Item, Faction; keep depth shallow and names consistent.

2. **Store tags in components**
   Actors expose a tag container via an interface or component so any system can query them uniformly.

3. **Gate abilities with tags**
   Activation blocked by State.Stunned, cancelled by State.Dead; express rules as tag requirements, not if-chains.

4. **Query with expressions**
   Use tag queries (all, any, none) for targeting rules like enemies that are not stealthed and not immune.

5. **Grant and remove with counts**
   Use counted tag containers so two stun sources do not clear each other when one expires.

6. **Audit tag usage**
   Periodically list unused and duplicate tags; rename through the tag manager, never by string edits.

## Quality checks

- New status effect added without touching ability code
- Stun from two sources ends only when both expire
- Targeting query matches designer intent in test scenarios
- No gameplay logic depends on raw string comparisons

## Pitfalls

- Tag explosion: hundreds of one-off tags nobody queries
- Using tags for continuous values like health percentage
- Removing a tag another system still expects to own
- Renaming tags in code but not in data assets
