# Neuma

**An Android ear-training app built around serious games, on-device audio processing, and adaptive difficulty.**

Neuma is my undergraduate thesis project in Software Engineering at **Universidad Nacional de Mar del Plata, Argentina**. It brings musical memory, timbre recognition, singing, rhythm, and score reading into a shared practice environment, with a botanical storybook visual identity called *Music Garden*.

The app runs offline. Game sessions and progress stay on the device, with JSON export and a recovery archive for local data.

## Preview

<p>
  <img src="docs/portfolio/music-garden.png" alt="Music Garden book menu with the Defender activity" width="280" />
  <img src="docs/portfolio/rhythm-exercise.png" alt="Rhythm exercise with structured musical notation" width="280" />
</p>

Existing Android development screenshots from the published development branch: the Music Garden activity menu and a Rhythm Tap exercise. These illustrate the research prototype; they do not establish learning effectiveness or a released production version.

## Explore the project

Active development is on [`trabajo/integracion-v0.12.15`](https://github.com/SaladinoJC/Neuma-Thesis/tree/trabajo/integracion-v0.12.15). The branch name is historical; it does not indicate the current app version.

| Location | Status as of November 30, 2026 |
| --- | --- |
| `main` | Early prototype source; switch to the development branch for the broader application. |
| Published development branch | Version **0.12.27**, with five musical activities and the complementary tuner. |
| Local work in progress | Version **0.12.32**, expanding Defender's piano mode, independent progression, and data compatibility checks. These changes are not yet published. |

This is a research prototype. Device testing and evaluation are ongoing; functional tests do not establish learning effectiveness.

## Musical activities

| Activity | Practice |
| --- | --- |
| **Musical Simon** | Listen to a growing sequence and reproduce it on a touch piano. |
| **Instrument recognition** | Identify instruments from recorded examples. |
| **Vocal intervals** | Sing intervals with pitch feedback from microphone input. |
| **Rhythm Tap** | Read generated rhythmic exercises and reproduce their timing. |
| **Defender** | Read notes and chords while targets approach; the local expansion adds piano-key responses. |
| **Guitar tuner** | Complementary free, guided, and ear-training modes. |

Mamdani fuzzy logic supports dynamic difficulty adjustment and progression in several activities. Progress is tracked by the relevant skill and practice conditions. The rules and thresholds are experimental and remain subject to evaluation.

## Engineering

| Area | Approach |
| --- | --- |
| Android UI | Kotlin, Jetpack Compose, Material 3 |
| Session state | ViewModel, coroutines, game rules separated from Compose |
| Voice processing | Local audio capture and YIN pitch estimation |
| Musical audio | Bundled samples and local playback |
| Adaptive difficulty | Explainable Mamdani fuzzy inference with inspectable decisions |
| Persistence | Versioned JSON, local history, export, and recovery copies |
| Verification | JVM tests, Android instrumented tests, and Android Lint |

Audio provenance and usage terms are recorded in the project documentation. For example, see [piano audio sources and preparation](https://github.com/SaladinoJC/Neuma-Thesis/blob/trabajo/integracion-v0.12.15/docs/Audio-piano-Simon.md).

## Build and run

Use Android Studio with **Android SDK 36**, a compatible **JDK 17 or 21**, and an emulator or device running **Android 8.0 / API 26 or later**. The first build needs internet access to download dependencies.

```sh
git clone --branch trabajo/integracion-v0.12.15 https://github.com/SaladinoJC/Neuma-Thesis.git
cd Neuma-Thesis/Plataforma
```

Open `Plataforma/` in Android Studio, configure the SDK, and run the `app` configuration. For the command line, configure `ANDROID_HOME` or `local.properties`, then:

```powershell
# Windows PowerShell, from Plataforma/
.\gradlew.bat :app:testDebugUnitTest :app:lintDebug :app:assembleDebug
```

On macOS/Linux, use `./gradlew` instead of `.\gradlew.bat`.

The APK is generated at `Plataforma/app/build/outputs/apk/debug/app-debug.apk`. With a running emulator or a dedicated test device, instrumented tests use `:app:connectedDebugAndroidTest`. Use a separate test profile: these tests may reset app data.

## Repository guide

Browse these directories on the [development branch](https://github.com/SaladinoJC/Neuma-Thesis/tree/trabajo/integracion-v0.12.15):

| Path | Contents |
| --- | --- |
| `Plataforma/` | Android source, build scripts, tests, and development instructions |
| `Informe/` | Thesis report in LaTeX and writing records |
| `docs/` | Research, game specifications, demonstrations, and verification evidence |
| `docs/adr/` | Architecture decisions |
| `assets/` | Asset inventory and editable sources |
| `CONTEXT.md` | Domain terminology |

Most research and implementation documentation is in Spanish. The application interface is also in Spanish.

Developed by **Juan Cruz Saladino**, supervised by **Leonel Guccione**.
