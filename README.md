# 🎬 KinoX: Local Video Player for Android

A modern local video player for Android built with **Kotlin, Jetpack Compose and Media3 (ExoPlayer)**.
It offers gesture controls, subtitle support, selectable decoders, background playback
and a sleep timer.

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-3DDC84?logo=android)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin)
[![Build](https://github.com/nasir-007/My-Video-Player/actions/workflows/build.yml/badge.svg)](https://github.com/nasir-007/My-Video-Player/actions/workflows/build.yml)

<!-- Add screenshots here, e.g. ![Library](docs/screenshots/library.png) -->

---

## ✨ Features

**Library**
- Link device folders (Storage Access Framework) or open a single video file
- Folders and videos tabs, pinned folders, playlists
- *Continue watching* with saved playback position

**Player**
- Gestures: brightness (left side), volume (right side), horizontal seek, pinch-to-zoom
- ±10 s skip, previous/next video, playback speed, aspect-ratio cycling, orientation toggle
- Screen lock to prevent accidental touches
- Picture-in-Picture
- Embedded and external **SRT / VTT** subtitles with subtitle settings
- Audio-track selection
- Decoder modes: **HW**, **HW+**, **SW**, with codec telemetry

**Background & power**
- Background playback via `MediaSessionService` with media notification
- Battery optimization
- Sleep timer (auto-close)

## 🧱 Tech Stack

| Area | Library |
|---|---|
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Playback | AndroidX Media3 (ExoPlayer, Session, UI) |
| Storage | Room, DataStore Preferences, DocumentFile |
| Images | Coil (with video thumbnails) |
| Architecture | MVVM (ViewModel + Repository) |

## 📂 Project Structure

```
app/src/main/java/com/example/
├── data/
│   ├── local/        Room database, DAO, entities, preferences store
│   ├── model/        Player data models
│   └── repository/   MediaRepository (file scanning, library)
├── player/           Playback service, player holder, decoders, PiP, subtitles, battery
├── ui/
│   ├── library/      Library screen, components, settings
│   ├── player/       Player screen, gestures, HUD overlays, bottom sheets
│   ├── navigation/   Routes
│   ├── common/       Formatting utilities
│   └── theme/        Colors, typography, theme
└── MainActivity.kt
```

## 🚀 Build & Run

**Requirements:** Android Studio (recent version), JDK 21, Android SDK 36.

```bash
git clone https://github.com/nasir-007/My-Video-Player.git
cd My-Video-Player
./gradlew :app:assembleDebug          # APK -> app/build/outputs/apk/debug/
./gradlew :app:testDebugUnitTest      # unit tests
```

Or open the project in Android Studio and run the `app` configuration.

### CI
Every push and pull request runs the [Build workflow](.github/workflows/build.yml): unit tests
and a debug APK, downloadable from the run's **Artifacts** (`KinoX-debug-apk`).

## 📱 Requirements
- Android 7.0 (API 24) or higher

## 👤 Author
[@nasir-007](https://github.com/nasir-007)
