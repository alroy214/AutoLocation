# AutoLocation

A native Android utility experiment for automatically toggling device location when entering or exiting car mode.

## Features

- Listens for Android car-mode broadcasts.
- Attempts to enable location on entering car mode and disable it on exiting.
- Manual on, off and toggle controls with location status feedback.

## Tech stack

Kotlin · Android SDK · AndroidX · Gradle

## Requirements and limitations

Open the project in Android Studio and sync Gradle. Changing secure location settings requires elevated privileges; this is not an ordinary Android permission. The original implementation uses shell commands and may not work on modern Android versions or unmodified devices.

## Project status

Historical Android automation prototype from 2022. See [AutoLocationLegacy](https://github.com/alroy214/AutoLocationLegacy) for the earlier implementation. Current compatibility has not been tested.
