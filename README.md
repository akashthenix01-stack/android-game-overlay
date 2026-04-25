# Game Tools Overlay

A lightweight Android "game booster" style overlay app that provides quick access to:

- Screenshot (via MediaProjection)
- Screen Recorder with **internal device audio** (start/stop toggle)
- Live Stats Panel (network up/down, ping, FPS)

via a draggable, system-wide floating icon.

---

## Build & Install

### Requirements

- Android Studio Hedgehog (2023.1) or newer
- JDK 17
- Android SDK Platform 34 + Build Tools 34
- A real Android device (Android 7.0 / API 24 or newer)
  *Recommended: Android 10+ (API 29) for internal audio recording in screen capture.*

### Steps

1. Open Android Studio → **Open** → select the `android-game-overlay` folder.
2. Let Gradle sync (first sync downloads dependencies).
3. Plug in your Android device with USB debugging enabled, or start an emulator (note: emulators cannot capture system audio).
4. Click **Run ▶** (or `Build ➜ Build Bundle(s) / APK(s) ➜ Build APK(s)` to produce a sideloadable APK).
5. On first launch, tap **START**. The app will request:
   - "Display over other apps" (overlay permission)
   - Screen capture consent (Media Projection)
   - Notification permission (Android 13+)

After granting, the floating icon appears system-wide.

---

## Features

| Area | Implementation |
|------|----------------|
| Floating icon | `WindowManager` + `TYPE_APPLICATION_OVERLAY` (or `TYPE_PHONE` on API < 26), drag handler, snap-to-edge |
| Floating menu | Animated popup (`ScaleAnimation`) with 3 actions |
| Screenshot | `MediaProjection` → `ImageReader` → `Bitmap` → `MediaStore` (Pictures/GameOverlay) |
| Screen recording | `MediaProjection` + `MediaRecorder` (H.264 video + AAC audio) → `MediaStore` (Movies/GameOverlay) |
| Internal audio | `AudioPlaybackCaptureConfiguration` (Android 10+); on Android 7–9 video is recorded silently with a toast notice |
| Live stats | `TrafficStats` for net speed, ICMP-style TCP connect ping to 8.8.8.8:53, `Choreographer` frame callback for FPS |
| Foreground service | `OverlayService` (type `mediaProjection`) with persistent notification & STOP action |
| Settings | Color pickers (icon, panel bg, panel text), icon size slider, preset icon picker, custom icon image picker |
| Compatibility | minSdk 24 (Android 7), targetSdk 34 (with runtime checks for 10/13/14) |
| Crash safety | All overlay add/remove operations wrapped in try/catch; service self-stops on critical failure |

---

## Permissions Used

```xml
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
<uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="28"/>
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES"/>
```

---

## Notes

- **Internal audio only**: per your spec, the `RECORD_AUDIO` permission is used solely with `AudioPlaybackCaptureConfiguration` to capture *device playback*, not the microphone. On Android 9 or older this isn't supported by the OS, so video is recorded without audio (the app shows a toast).
- **Files saved to**:
  - Screenshots → `Pictures/GameOverlay/`
  - Recordings → `Movies/GameOverlay/`
- **Stop the service** from the floating menu, the persistent notification's STOP action, or the in-app STOP button.
