# Slowly · Android

**English** · [简体中文](README_zh.md)

A student-built Android app for breathing exercises, focus sessions and sleep routines.

[Download the v1.0 APK](https://github.com/zhaoyiming/Slowly/releases/download/1.0/slowly-release.apk)　·　[Release page](https://github.com/zhaoyiming/Slowly/releases)　·　[App module](app/)

## Try guest mode

Choose **Guest** on the sign-in screen to explore the exercises. The separate account service is unavailable, so registration, account sign-in and activity recording are unavailable.

## Android project

Open the project root in Android Studio. The [module configuration](app/build.gradle) targets API 28 and requires API 26 or later. Start with the [main activity](app/src/main/java/com/ming/slowly/MainActivity.java), [layouts](app/src/main/res/layout/) and [image resources](app/src/main/res/drawable-xxhdpi/).

## Build the archived app

Use JDK 8, Gradle 4.6, Android Gradle Plugin 3.2.1 and Android SDK 28.
From the project root, run `sh gradlew :app:assembleDebug` on Linux or macOS,
or `gradlew.bat :app:assembleDebug` on Windows. The debug build needs no release signing key. Older dependencies may require a local
Gradle cache if their original repositories are offline.
