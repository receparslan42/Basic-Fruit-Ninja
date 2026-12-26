# Basic Fruit Ninja (Java • libGDX)

A lightweight Fruit Ninja–style slicing game built with libGDX. This repo is organized as a typical
libGDX multi-module project:

- `core`: cross-platform game logic, assets usage, and rendering
- `android`: Android launcher and packaging

The Android app id is `com.recep.basicfruitninja` with minSdk 21 and target/compile SDK 37.

## Features

- Fast, touch-driven slice mechanics
- libGDX rendering and input handling
- TrueType font rendering using gdx-freetype
- ARM/x86 native libraries packaged automatically for Android

## Gameplay

Swipe on the start screen to begin. You start with 4 lives, and items appear faster as your score
grows.

| Item   | When sliced | When missed  |
|--------|-------------|--------------|
| Pear   | +1 point    | Lose 1 life  |
| Cherry | +3 points   | No effect    |
| Apple  | Gain 1 life | No effect    |
| Bomb   | Lose 1 life | No effect    |

- When a pear is missed, the other items already on the screen no longer cost a life if they fall.
- The game ends when no lives are left. After one second, touch the screen again
  to return to the start screen.

## Screenshots

| Start                                                                                                  | Game Over                                                                                              |
|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
|                      <img src="screenshots/start_screen.jpg" alt="Start Screen">                       |                 <img src="screenshots/game_over_screen.jpg" alt="Game Over Screen">                    |

| Gameplay                                                                                                                                                                                                        |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                                                          <img src="screenshots/game_screen.jpg" alt="Gameplay Screen">                                                                          |

## Tech stack

- Java: the `core` module is compiled with a Java 21 toolchain, the `android` module targets Java 17
- libGDX 1.14.2: `gdx`, `gdx-freetype`
- Android Gradle Plugin 9.5.3 and Gradle 9.9.4
- Gradle build with tasks for asset indexing and packaging natives

## Project structure

```
BasicFruitNinja/
├─ android/            # Android application module
│  ├─ src/main/AndroidManifest.xml
│  ├─ res/             # Android resources (icons, values, etc.)
│  ├─ libs/            # Extracted native .so files (generated)
│  └─ build.gradle
├─ core/               # Shared game code (libGDX)
│  └─ build.gradle
├─ assets/             # Game assets (referenced by libGDX)
│  └─ assets.txt       # Auto-generated at build
├─ build.gradle        # Root Gradle config
├─ settings.gradle     # Includes :android and :core modules
└─ gradle.properties   # Version and libGDX settings
```

## Requirements

- Android Studio (latest stable) with Android SDK
- JDK 21 (Gradle downloads one for the `core` module if it is not installed)
- Android SDK 37 (compile/target); device/emulator with API 21+ (minSdk)

## Getting started

### Option A: Android Studio (recommended)

1. Open the project folder in Android Studio.
2. Let Gradle sync finish (downloads dependencies like libGDX).
3. Connect a device or start an emulator (API 21+).
4. Run the `android` configuration.

### Option B: Command line (Windows PowerShell)

From the repo root:

```pwsh
# Build debug APK
.\gradlew.bat :android:assembleDebug

# Install on connected device/emulator
.\gradlew.bat :android:installDebug

# Start the app using the provided Gradle task
.\gradlew.bat :android:run
```

Notes:

- The `:android:run` task uses ADB to start `com.recep.basicfruitninja/.android.AndroidLauncher`.
- If you see SDK path issues, ensure `local.properties` contains `sdk.dir=...` or that
  `ANDROID_SDK_ROOT` is set.

## Assets

- Place game assets in the top-level `assets/` folder.
- A small Gradle task generates `assets/assets.txt` listing all assets at build time (used by some
  libGDX workflows).

## Build details

- Android module
    - namespace/appId: `com.recep.basicfruitninja`
    - compileSdk: 37, targetSdk: 37, minSdk: 21
    - Java compatibility: 17 (with desugaring)
    - R8 code and resource shrinking enabled for release builds
- Packaging
    - Native libraries for ARMv7, ARM64, x86, x86_64 are extracted into `android/libs/`
      automatically via the `copyAndroidNatives` task.

## Troubleshooting

- Gradle sync errors: Update Android Studio/Gradle, check network access to Maven repositories.
- SDK not found: Set `sdk.dir` in `local.properties` or define `ANDROID_SDK_ROOT`.
- ADB/device not found: Verify `adb devices` lists your device; enable USB debugging; for emulator,
  ensure it’s running.
- Java version mismatch: Gradle needs JDK 17 or newer to run. In Android Studio, set it under
  Settings > Build, Execution, Deployment > Build Tools > Gradle.

## Contributing

- Issues and PRs are welcome. For larger changes, please open an issue first to discuss the
  approach.

## License

The source code is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

The MIT License covers only the code. The original source of the images in `assets/` and of the
launcher icons is unknown, so they are not covered by it. Check their rights before reusing them.
The Roboto font is copyright Google and is not covered by it either.

## Acknowledgments

- Built with the excellent [libGDX](https://libgdx.com/) game framework.
