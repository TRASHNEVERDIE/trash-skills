---
name: android-bluetooth-le-scanning
description: Scan, connect, and exchange data with Bluetooth Low Energy peripherals on Android with correct permissions per API level.
---

# Android Bluetooth Le Scanning

BLE behaviour varies by Android version and vendor. Permissions, scan filters, and connection parameters decide whether it feels reliable.

## When to use

- Pairing fitness bands, scales, beacons, or custom hardware
- Reading sensor characteristics and subscribing to notifications
- Background scanning for nearby devices within platform limits

## Key concepts

- BluetoothLeScanner with ScanFilter and ScanSettings
- BLUETOOTH_SCAN and BLUETOOTH_CONNECT permissions on Android 12+
- GATT services, characteristics, descriptors, and MTU negotiation
- Connection priority and PHY selection for throughput versus power

## Workflow

1. Declare the right permissions for each API level and request them with a rationale
2. Scan with service UUID filters instead of scanning everything and filtering later
3. Stop scans after a timeout or on success; continuous scanning drains battery and gets throttled
4. Connect with autoConnect false for user-initiated pairing and handle state callbacks on the main thread
5. Discover services, enable notifications via the client characteristic configuration descriptor, then read values
6. Negotiate MTU before sending payloads larger than 20 bytes and chunk writes accordingly
7. Implement reconnect with backoff and a clear disconnected state in the UI

## Quality checks

- Pairing works on Android 11, 12, and current versions with correct prompts
- Turning Bluetooth off mid-session shows a recoverable state
- Data notifications arrive reliably without duplicate subscriptions
- Scanning stops when leaving the screen, verified in battery stats

## Pitfalls

- Requesting location permission on new Android versions where it is no longer needed
- Scanning without filters in the background and hitting platform throttling
- Writing large payloads without MTU negotiation and losing bytes silently
- Assuming one vendor's BLE stack behaves like every other
