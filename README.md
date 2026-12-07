# CITY RP V15 — Android build

This repository packages the CITY RP V15 HTML game as an Android application using Capacitor 8.

## Included
- `index.html`: browser entry point for CITY RP V15.
- `www/index.html`: Android WebView entry point, kept identical to `index.html`.
- `package.json`: pinned Capacitor 8.6.3 dependencies.
- `capacitor.config.json`: Android app identity and web asset directory.
- `.github/workflows/android-apk.yml`: cloud build workflow for a landscape debug APK.

## Build
A push to `main` or `city-rp-3d` that changes the game or build files automatically starts **Build CITY RP V15 Android APK**. You can also run it manually from the Actions tab using **Run workflow**.

When the workflow completes, open its run and download the `CITY-RP-V15-debug-APK` artifact. Extract the ZIP and install `app-debug.apk` on an Android phone.

## Notes
- The game uses local browser storage for its save data; no login or account system is required.
- The Android build forces landscape orientation.
- This workflow creates a debug APK for testing. A signed release APK/AAB requires a signing key and separate release configuration.
- A successful cloud build confirms packaging, not full gameplay/device QA. Test touch controls, save migration, and interiors on the target phone.
