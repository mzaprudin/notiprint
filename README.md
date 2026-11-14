<p align="center"><strong>English</strong> · <a href="README.RU.md">Русский</a></p>

<h1><img src="assets/readme/hero-en.svg" width="100%" alt="NotiPrint — phone notifications on paper"></h1>

Android app that prints **SMS, missed calls and calendar notifications** on a Bluetooth thermal printer. A printed notification draws more attention and stays in view.

Events are **saved before printing**. The local queue survives an app restart, holds messages overnight and retries after printer connection failures. The app stores data on the phone and requires no Internet connection.

[Quick start](#quick-start) · [Engineering decisions](#engineering-decisions) · [Verification](#verification)

## Engineering decisions

- **Recover interrupted work.** [Room](app/src/main/java/ru/notiprint/data/PrintJobDao.kt) stores each event and its print status. Unfinished jobs return to the queue; WorkManager schedules printing, delayed retries and the morning run.
- **Serialize printer access.** A shared [coroutine lock](app/src/main/java/ru/notiprint/printer/PrinterConnectionGate.kt) covers queue recovery, job selection, sending and failure updates. Queue workers and the manual test share it, so one worker cannot reclaim a job another is still sending.
- **Print Cyrillic as an image.** Android renders text into a [384-dot bitmap](app/src/main/java/ru/notiprint/printer/NotificationBitmapRenderer.kt), independent of the printer's code page. [ESC/POS raster bands](app/src/main/java/ru/notiprint/printer/EscPosRasterEncoder.kt) travel over one Bluetooth Classic Serial Port Profile (SPP) connection per batch, without pauses between bands. Each receipt ends with a flush and an estimated wait for printing to finish.

The app also includes a configurable night interval, a local sender blacklist, an option to ignore SMS from unknown numeric senders, and a diagnostic print page. Alphabetic Sender IDs such as `МЧС` remain eligible when the unknown-number filter is enabled.

## Quick start

Requirements: JDK 17, Android SDK Platform 35, an Android 8.0+ phone, and a paired 58 mm Bluetooth Classic SPP printer with 384-dot ESC/POS raster support (`GS v 0`), such as the MUNBYN IMP006.

```bash
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

On Windows, the build command is `.\gradlew.bat :app:assembleDebug`. An APK can also be copied to the phone and opened from its file manager.

On first launch:

1. Select an already paired printer.
2. Grant the requested permissions and notification access.
3. Run **Тестовая печать** (Test print) to check the connection and output.

The interface and printed headings are in Russian. Background operation and autostart settings depend on the phone manufacturer. The default night interval is **22:00–08:00**.

## Verification

```bash
./gradlew :app:testDebugUnitTest :app:lintDebug :app:assembleDebug :app:assembleRelease
./gradlew :app:connectedDebugAndroidTest
```

Local verification passed **21 JVM tests**, Android lint, and both debug and optimized release builds. The tests cover notification classification, printer timing, night intervals, retry backoff, and queue scenarios.

The Android test APK also builds locally. Its **five instrumented tests** cover Room persistence and WorkManager scheduling, including 120 queued events drained by three workers. The API 35 CI job runs these tests; the second command above requires a running emulator or connected phone.

[GitHub Actions](https://github.com/mzaprudin/notiprint/actions) provides build reports and APK artifacts. Both build variants use the local debug keystore; installing an update requires the same signing key. [Signing and installation details](docs/DEVELOPMENT.md#apk-signing-and-installation) explain how this affects local and CI builds.

## Documentation

- [Architecture](docs/ARCHITECTURE.md): event handling, queue recovery, retry scheduling, and raster printing.
- [Development and operation](docs/DEVELOPMENT.md): builds, permissions, installation, printer diagnostics, and device checks.

Licensed under [MIT](LICENSE).
