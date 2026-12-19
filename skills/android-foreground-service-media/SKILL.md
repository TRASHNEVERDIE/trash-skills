---
name: android-foreground-service-media
description: Run Android foreground services for media playback, recording, and transfers with correct types and user-visible notifications.
---

# Android Foreground Service Media

Foreground services keep user-initiated work alive, but Android 14 requires a declared service type and matching permission for each use case.

## When to use

- Music or podcast playback that continues with the screen off
- Voice recording, call, or location tracking the user started
- Large uploads or downloads the user expects to finish

## Key concepts

- startForeground with FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK or MICROPHONE
- Manifest foregroundServiceType declaration and type-specific permissions
- MediaSession for lock-screen and headset controls
- stopForeground and service lifecycle tied to playback state

## Workflow

1. Confirm the work qualifies: user-initiated, noticeable, and harmed by interruption
2. Declare the service type in the manifest and request the matching runtime permissions first
3. Start the service from a visible activity or allowed exemption, never silently from the background
4. Call startForeground within seconds with a notification showing state and a stop action
5. Publish a MediaSession so system controls, Bluetooth, and lock screen stay in sync
6. Stop the service promptly when playback ends, is paused long-term, or the user dismisses it
7. Test on Android 14+ for type enforcement and on OEM devices with aggressive battery killing

## Quality checks

- Playback survives screen-off, app swipe-away behaviour matches platform expectations
- Notification always reflects real state and offers pause or stop
- No ForegroundServiceDidNotStartInTimeException in crash logs
- Permissions denied produce a clear message, not a silent failure

## Pitfalls

- Using a foreground service for deferrable sync that WorkManager should handle
- Mismatching declared type and actual work, which Android 14 rejects
- Holding the service after work ends, draining battery and inviting user distrust
- Starting from the background without an exemption and crashing on newer versions
