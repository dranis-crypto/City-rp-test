# CITY RP Android wrapper

This package wraps the existing CITY RP V14 HTML game in an Android application using Capacitor 8.

## Included
- `www/index.html`: an unchanged copy of CITY_RP_V14.html.
- `package.json`: pinned Capacitor 8.6.3 dependencies.
- `capacitor.config.json`: Android app identity and web asset directory.
- `.github/workflows/android-apk.yml`: cloud build workflow for a debug APK.

## Build from a phone using GitHub
1. Create a **private** GitHub repository named `CITY-RP-ANDROID`.
2. Extract this ZIP and upload its contents to the repository root (not the ZIP itself).
3. Open the repository's **Actions** tab.
4. If prompted, enable GitHub Actions.
5. Run **Build CITY RP Android APK** using **Run workflow**, or push a commit to `main`.
6. Open the completed workflow run and download the `CITY-RP-debug-APK` artifact.
7. Extract the downloaded artifact ZIP; install `app-debug.apk` on your Android phone.

## Important
- The original uploaded HTML is not edited; the copy inside `www/index.html` is the app's web entry point.
- This is an Android packaging wrapper, not a 3D conversion.
- The workflow creates a debug APK for testing. A signed release APK/AAB requires a signing key and a separate release configuration.
- The workflow needs GitHub Actions enabled and available minutes.
- No Android APK has been built or device-tested yet.
