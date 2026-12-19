---
name: react-native-reanimated-gestures
description: Build 60fps React Native gestures and animations with Reanimated worklets and Gesture Handler.
---

# React Native Reanimated Gestures

Reanimated runs animation logic on the UI thread, so gestures stay smooth even when JavaScript is busy. Keep worklets pure and shared values minimal.

## When to use

- Swipe-to-dismiss cards, bottom sheets, and drag interactions
- Shared-element or scroll-driven animations
- Custom sliders, carousels, and pinch-to-zoom

## Key concepts

- useSharedValue and useAnimatedStyle worklets
- Gesture.Pan, Gesture.Tap, and composed gestures
- withSpring and withTiming animation functions
- runOnJS for calling back into React state

## Workflow

1. Install Reanimated and Gesture Handler with the Babel plugin last in the plugin list
2. Model gesture state in shared values, not React state, to avoid re-renders
3. Compose gestures deliberately: simultaneous, exclusive, or race
4. Clamp translations and snap to resting positions with springs on release
5. Use runOnJS sparingly for navigation or state updates at gesture end
6. Test with the JS thread artificially busy to prove UI-thread smoothness
7. Respect reduced-motion settings for non-essential animation

## Quality checks

- Gestures track the finger without lag or dropped frames
- Releasing mid-gesture settles naturally with no jump
- Taps, scrolls, and swipes do not fight each other
- No worklet errors from capturing non-serializable values

## Pitfalls

- Updating React state on every gesture frame and re-rendering constantly
- Forgetting the Babel plugin order and getting cryptic worklet errors
- Capturing large objects inside worklets
- Building gesture-only interactions with no accessible alternative
