# WiFi Reliability Fix

## Problem

The indoor station would occasionally get stuck after weeks of operation — most likely due to a WiFi drop it couldn't recover from. Three root causes were identified:

1. **No hardware watchdog** — any hang anywhere in the firmware (sensor read, display update, BLE, WiFi) left the device stuck indefinitely with no automatic recovery.
2. **Blocking config portal on reconnect** — `checkConnection()` called `startConfigPortalIfNeeded()` on every reconnect failure, which blocked the main loop for up to 3 minutes waiting for someone to connect to the AP. If nobody did, it looped back and tried again.
3. **No reconnect cooldown** — WiFi reconnection was attempted on every single loop iteration with no delay between attempts.

## Changes

### `src/main.cpp`
- Added `#include <esp_task_wdt.h>`
- Initialized a **60-second hardware watchdog** in `setup()` — if the main loop stalls for any reason, the ESP32 automatically reboots
- Added `esp_task_wdt_reset()` at the top of `loop()` to feed the watchdog on every iteration

### `src/wifi_manager.h`
- Added `lastReconnectAttempt` (unsigned long) and `reconnectFailCount` (int) private members to track reconnect state

### `src/wifi_manager.cpp` — rewrote `checkConnection()`
- Reconnect is attempted at most **once every 30 seconds** instead of every loop iteration
- Uses `WiFi.reconnect()` (fast path) instead of the full `connectToWiFi()` which had a 10-second blocking loop
- **Config portal is no longer triggered during reconnect** — it is only appropriate for initial setup, not automatic recovery
- After **20 consecutive failures (~10 minutes)**, calls `ESP.restart()` — a clean reboot re-runs `setup()` and re-establishes the connection from scratch

## Behavior After Fix

| Scenario | Before | After |
|---|---|---|
| Firmware hang anywhere | Stuck forever | Reboots within 60 seconds |
| WiFi drops briefly | Blocks 3+ min in config portal | Retries quietly every 30s |
| WiFi unreachable for 10+ min | Stuck in portal loop | Clean reboot, reconnects on startup |
| WiFi recovers | Eventually reconnects | Reconnects on next 30s check |
