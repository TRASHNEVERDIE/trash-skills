---
name: react-native-push-notifications-setup
description: Set up React Native push notifications with FCM and APNs, permission timing, token lifecycle, and deep-link handling.
---

# React Native Push Notifications Setup

Push involves two platform services, certificates, and user permission. Most failures are configuration, so verify each layer in order.

## When to use

- Message, order-status, or reminder notifications
- Re-engagement campaigns within platform and store rules
- Handling notification taps that deep-link into the app

## Key concepts

- Firebase Cloud Messaging and Apple Push Notification service
- APNs authentication key and provisioning profiles
- Notification permission request timing and provisional authorization on iOS
- Foreground, background, and quit-state message handlers

## Workflow

1. Create the Firebase project and add both platform apps with correct bundle IDs
2. Upload the APNs key to Firebase and enable push capability in Xcode
3. Request permission after explaining value, not on first launch
4. Register the device token with your server and refresh it on rotation
5. Handle all three states: foreground display, background tap, and quit-state launch
6. Route taps through the same deep-link parser as universal links
7. Test with real devices; simulators and emulators hide APNs and FCM issues

## Quality checks

- A test push arrives and opens the correct screen in all app states
- Token refresh updates the server without duplicate registrations
- Denied permission degrades gracefully with an in-app alternative
- Notification content contains no sensitive data on the lock screen

## Pitfalls

- Requesting permission before the user understands why
- Testing only in the foreground and missing quit-state handling
- Hardcoding one device token during development and shipping it
- Sending marketing pushes without consent or an opt-out path
