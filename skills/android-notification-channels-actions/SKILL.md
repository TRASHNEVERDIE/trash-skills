---
name: android-notification-channels-actions
description: Build Android notifications with channels, actions, reply input, and permission handling that respect user control.
---

# Android Notification Channels Actions

Since Android 8 every notification belongs to a channel the user can tune. Since Android 13 posting also needs runtime permission, so design the ask and the fallback.

## When to use

- Chat message alerts with inline reply and mark-as-read actions
- Download, upload, or playback progress notifications
- Reminders where importance level must match urgency

## Key concepts

- NotificationChannel with importance, sound, and vibration settings
- NotificationCompat.Builder with BigTextStyle or MessagingStyle
- PendingIntent with FLAG_IMMUTABLE and distinct request codes
- POST_NOTIFICATIONS runtime permission on Android 13 and above

## Workflow

1. Create channels once at app start with user-visible names that describe purpose, not internal codes
2. Set importance honestly: high only for time-sensitive alerts the user opted into
3. Request POST_NOTIFICATIONS in context, after explaining value, not on first launch
4. Build actions with immutable PendingIntents and unique request codes per conversation
5. Use MessagingStyle for chats so grouped messages and replies render correctly
6. Update progress notifications by reusing the same ID and throttling updates to avoid rate limits
7. Cancel or update notifications when the underlying content is read inside the app

## Quality checks

- Denying permission leaves the app fully usable with an in-app indicator
- Each channel appears in system settings with a clear name and sensible defaults
- Tapping a notification or action lands on the correct screen after process death
- Grouped notifications collapse and expand without losing messages

## Pitfalls

- Creating many near-duplicate channels that overwhelm system settings
- Reusing one PendingIntent request code so actions open the wrong chat
- Posting high-importance alerts for marketing, training users to disable the channel
- Leaving stale notifications after content is deleted or read elsewhere
