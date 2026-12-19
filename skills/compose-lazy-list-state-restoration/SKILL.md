---
name: compose-lazy-list-state-restoration
description: Preserve Jetpack Compose lazy list scroll position and item state across navigation, rotation, and process death.
---

# Compose Lazy List State Restoration

Users notice when a feed jumps back to the top. Stable keys plus saveable state keep lists where the user left them.

## When to use

- Feeds and catalogues that lose scroll position on back navigation
- Expandable rows or selection state inside lazy lists
- Chat screens that must open at the latest message

## Key concepts

- LazyListState with rememberLazyListState and rememberSaveable
- Stable item keys in LazyColumn items
- derivedStateOf for scroll-based UI such as back-to-top buttons
- snapshotFlow for reacting to scroll position

## Workflow

1. Give every item a stable unique key so Compose tracks identity across data changes
2. Hoist LazyListState to the screen or ViewModel when navigation must restore it
3. Use rememberSaveable for per-item expanded or selected state keyed by item ID
4. Avoid storing item state inside recycled item composables without saveable holders
5. Restore scroll only after data loads, guarding against index-out-of-bounds
6. Use derivedStateOf for show/hide UI so scrolling does not recompose everything
7. Test rotation, back navigation, and process death with Don't keep activities

## Quality checks

- Returning from detail restores exact scroll position
- Rotation keeps position and expanded items
- Inserting items above the viewport does not jump the list
- Process death restoration lands near the previous position

## Pitfalls

- Using index as key so state attaches to the wrong item after inserts
- Keeping scroll state in a composable that leaves composition on navigation
- Recomposing the whole list on every scroll pixel
- Restoring to an index that no longer exists after data changes
