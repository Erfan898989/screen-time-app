# Screen Time — Android App

A dark, glassy screen-time dashboard for Android, built with **Kotlin** and **Jetpack Compose**.

![Screen Time dashboard](https://raw.githubusercontent.com/Erfan898989/screen-time-app/main/screenshot.jpg)

## Features

- **Real usage data** from the phone via `UsageStatsManager` (needs Usage Access in Settings)
- **Live clock** card with seconds
- **Weekly bar chart** — tap any day to see that day's total
- **Top 8 apps today** with real app names, icons and progress bars
- **Changeable background** — built-in gradients (Sunset Peaks, Midnight Blue, Forest, Solid Black) or a photo from the gallery
- Fully offline — no account, no network, no ads

## Screenshots

![Dashboard — weekly calendar](screenshot.jpg)

![View all — full app list](screenshot-view-all.jpg)

Weekly calendar dashboard and the full per-day app list, with real usage data from the phone.

## Build

The full source tree is in `screen-time-app-source.zip` in this repo — unzip it first.

Requires Android SDK 34 and JDK 17:

```bash
./gradlew assembleDebug
```

The APK is at `app/build/outputs/apk/debug/app-debug.apk`.

## Download

Get the latest APK from the [Releases](../../releases) page.

## Usage Access

On first launch the app shows sample data. Tap **Open Settings**, find **Screen Time**, and allow usage access — then it shows your real screen time.

## Tech

- Kotlin + Jetpack Compose (Material 3)
- `UsageStatsManager` for real usage stats
- DataStore for preferences
- minSdk 26, targetSdk 34
