# Castle School (family version)

A preschool learning game where a child's own character teaches a baby toy letters, numbers, shapes and colors. The castle, Lilly Mouse and Santa are the same for every family. Families make their own teacher and baby toy. Everything stays on the device.

## What is in this folder

- `www/` the app itself (HTML, pictures, fonts). This is the only code.
- `android/` the Android project made by Capacitor 8.
- `capacitor.config.json` app name and app id.
- `.github/workflows/android.yml` builds a test APK on GitHub.

## Build a test APK on your PC (Android Studio)

1. Install Node.js 22 and Android Studio.
2. In this folder run `npm install`, then `npx cap sync android`.
3. Run `npx cap open android`. Android Studio opens the project.
4. Plug in an Android phone or tablet with USB debugging on, and press Run.

## Build on GitHub instead

Put this folder in a private GitHub repository. Each push to `main` builds a test APK. Download it from the run's Artifacts.

## Before the first Play Store upload

- Pick the final app id in `capacitor.config.json` (now `com.castleschool.kids`). It can never change after the first upload.
- Make an upload key and build a signed release bundle (`./gradlew bundleRelease`).
- Write the privacy policy and the Data safety answers: the app collects no data and has no ads or analytics.

## Changing the app

Edit `www/index.html`, then run `npx cap sync android` again.

Fonts: Andika and Baloo 2, SIL Open Font License (licenses in `www/fonts/`).
