# InkEye releases

Firmware downloads for the **Waveshare ESP32-S3-Touch-AMOLED-1.75C** and the InkEye Android app.

[Download the InkEye 1409 / Android 1.28 preview](https://github.com/yun0st/inkeye-releases/releases/tag/build-2026121409)

## Preview status

**This is a manual preview, not a signed automatic update.** The firmware BIN is an application image, not a full-flash image. First installation from stock firmware has not been verified. The Android app requires Android 14 or newer.

### Known issues

- **Lyrics sync over Wi-Fi:** the phone and board may fail to discover each other on the same router. Using the phone's hotspot worked in one reported setup.
- **Animation performance:** opening the quick settings panel and expanding or collapsing the eyes can stutter. Stable 50–60 FPS in normal mode and 30 FPS in power-saving mode have not been verified.

### Still being tested

- **Bluetooth remote:** startup and reconnection stability, especially at very low battery. Board restarts were reported during testing.
- **QR transfers:** connection and photo or music transfer reliability across different phones and Wi-Fi setups.
- **Power saving and sleep:** battery drain with the clock screensaver and sleep/wake behavior on battery.
- **Automatic updates:** recovery and rollback after a failed update still need end-to-end testing on hardware. The public preview is distributed manually.

## Feedback and board requests

[Share feedback or suggest a board](https://github.com/yun0st/inkeye-releases/issues/1). Please include the exact board model. A Boosty subscription is not required.
