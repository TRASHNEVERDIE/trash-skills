---
name: android-camera2-capture-pipeline
description: Build an Android Camera2 capture flow with preview, still capture, orientation handling, and permission recovery.
---

# Android Camera2 Capture Pipeline

Camera2 is powerful and unforgiving: sessions, surfaces, and state callbacks must be sequenced correctly or the preview freezes.

## When to use

- In-app photo capture for documents, receipts, or profile pictures
- Barcode or QR scanning with a custom overlay
- Recording short video clips with controlled resolution

## Key concepts

- CameraManager, CameraDevice, and CameraCaptureSession
- ImageReader for JPEG stills and TextureView or SurfaceView preview
- CaptureRequest templates: preview, still capture, video record
- EXIF orientation correction from sensor and device rotation

## Workflow

1. Check CAMERA permission and handle denial with an explanation and settings link
2. Choose a camera and sizes from StreamConfigurationMap, preferring supported aspect ratios
3. Open the device on a background HandlerThread and create a session with preview plus ImageReader surfaces
4. Run repeating preview requests, then a still-capture request with autofocus and auto-exposure triggers
5. Read the JPEG from ImageReader, fix orientation from EXIF, and save via MediaStore
6. Close session, device, and reader in the right order on pause to free the camera
7. Handle disconnect and error callbacks by showing a retry state, not a black screen

## Quality checks

- Preview is upright and undistorted in portrait and landscape
- Captured photos match preview framing and orientation in the gallery
- Leaving and returning to the screen reopens the camera reliably
- Denying permission or another app holding the camera shows a recoverable message

## Pitfalls

- Doing camera work on the main thread and janking or deadlocking the UI
- Picking arbitrary resolutions the device does not support
- Leaking the camera device so other apps cannot use it
- Ignoring EXIF rotation and shipping sideways photos
