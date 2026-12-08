# DOLP Android Companion

A visual floating companion panel intended to appear only while Subway Surfers is foregrounded.

## What it does
- Draggable red floating bubble.
- Tap the bubble to open/close a dark panel.
- Uses Android Usage Access to detect the foreground app.
- Hides the panel when another app is foregrounded.

## Limitations
- This is a companion overlay only. It does not modify Subway Surfers, game memory, coins, score, speed, or gameplay.
- The app package check currently targets `com.kiloo.subwaysurf`. If your installed Subway Surfers build uses a different package ID, the overlay will not detect it.
- Android may restrict overlays or background services depending on device settings.

## Build
GitHub Actions builds a debug APK on every push to `main`, or manually from Actions > Build DOLP APK > Run workflow.

Download the artifact named `DOLP-Android-debug`.
