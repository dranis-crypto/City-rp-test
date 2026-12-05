# CITY RP Android wrapper

This package wraps the existing CITY RP V14 HTML game in an Android application using Capacitor 8.

## Included
- `www/index.html`: a copy of the original repository `index.html`.
- `package.json`: pinned Capacitor 8.6.3 dependencies.
- `capacitor.config.json`: Android app identity and web asset directory.
- `.github/workflows/android-apk.yml`: cloud build workflow for a debug APK.

## Build
1. Open the repository's Actions tab.
2. Run **Build CITY RP Android APK** using **Run workflow**, or push a commit to `main`.
3. Open the completed workflow run and download the `CITY-RP-debug-APK` artifact.
4. Extract the downloaded artifact ZIP and install `app-debug.apk` on an Android phone.

## Important
- The root `index.html` remains unchanged; `www/index.html` is the Android app's web entry point.
- This is an Android packaging wrapper, not a 3D conversion.
- The workflow creates a debug APK for testing. A signed release APK/AAB requires a signing key and separate release configuration.
- No Android APK has been built or device-tested yet.
