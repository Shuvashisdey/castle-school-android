# Castle School (family version)

A preschool learning game where a child's own character teaches a baby toy letters, numbers, shapes and colors. The castle, Lilly Mouse and Santa are the same for every family. Families make their own teacher and baby toy. Everything stays on the device.

## What is in this folder

- `www/` the app itself (HTML, pictures, fonts). This is the only code.
- `android/` the Android project made by Capacitor 8.
- `ios/` the iPhone and iPad project made by Capacitor 8. It uses the same `www/`.
- `capacitor.config.json` app name and app id.
- `.github/workflows/android.yml` builds a test APK on GitHub.
- `.github/workflows/ios.yml` builds the iPhone app on a Mac at GitHub, opens it on a simulated iPhone and saves a screenshot.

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

## iPhone and iPad

The iPhone app is the same `www/` inside a Capacitor iOS shell, with the same app id `com.tinyteacher.kids`.

- On a Mac with Xcode 16 or newer: `npm install`, `npx cap sync ios`, `npx cap open ios`, pick a simulator or a plugged-in iPhone, press Run.
- Without a Mac: each push builds the app on GitHub. The run's Artifacts hold a screenshot and a simulator build.
- Putting it on a real iPhone (TestFlight) needs an Apple Developer account, a signing certificate and an App Store Connect app record. None of that is set up yet.
- iPhone notes: the teacher's voice plays even when the silent switch is on. Camera, microphone and photo prompts only appear when a grown-up picks a picture or clip in the grown-up corner.

## Changing the app

Edit `www/index.html`, then run `npx cap sync` again (updates Android and iPhone).

Fonts: Andika and Baloo 2, SIL Open Font License (licenses in `www/fonts/`).
