---
name: react-native-list-performance-flashlist
description: Fix React Native list jank with FlashList, memoised rows, stable keys, and measured item sizes.
---

# React Native List Performance Flashlist

List performance is mostly about recycling views and avoiding re-renders. Measure with real data volumes before and after each change.

## When to use

- Feeds, chats, or catalogues with hundreds of rows
- Scroll jank, blank cells, or memory growth in FlatList
- Image-heavy lists on low-end Android devices

## Key concepts

- Shopify FlashList with estimatedItemSize
- React.memo rows and stable renderItem callbacks
- keyExtractor with stable IDs, never array index for dynamic data
- getItemType for heterogeneous row layouts

## Workflow

1. Profile first: record frame drops and blank areas with realistic data
2. Replace FlatList with FlashList and set a measured estimatedItemSize
3. Memoise row components and pass primitive props instead of whole objects
4. Stabilise callbacks with useCallback and data references with useMemo
5. Declare getItemType for headers, ads, and content rows so recycling pools stay clean
6. Size images to their display dimensions and use a caching image component
7. Test fast flings on a low-end device, not only a flagship

## Quality checks

- Fast scrolling shows no blank cells or visible pop-in
- Frame rate stays near refresh rate during flings
- Memory plateaus instead of growing with scroll distance
- Row interactions still work after recycling, with no stale state

## Pitfalls

- Using array index as key in a list that inserts or reorders
- Inline arrow functions and object props defeating memoisation
- Estimating item size wildly wrong and causing jumpy scroll
- Loading full-resolution images into thumbnail-sized cells
