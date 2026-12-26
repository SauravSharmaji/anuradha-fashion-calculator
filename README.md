# Anuradha Fashion Calculator (100% Offline Android APK)

This Android app bundles your cleaned HTML/CSS/JS directly inside the APK (`app/src/main/assets/index.html`).
- **No website needed** (works even if you delete your website).
- **No internet permission** in `AndroidManifest.xml` (100% offline).
- **No external CDN / Bootstrap downloads needed.**

## How to Get the `.apk` (Without Installing Android Studio)

1. Create a new repository on [GitHub](https://github.com/new) (e.g., `anuradha-fashion-calculator`).
2. Upload all files from this folder (including `.github/workflows/build-apk.yml`) or push via Git.
3. Open the **Actions** tab in your GitHub repo -> wait ~2 minutes -> click the completed **Build Offline Android APK** run -> download **`AnuradhaFashion-Offline-APK`**.
4. Unzip it, copy **`AnuradhaFashion-Offline.apk`** to your mobile, and install it.

## Optional: Build Locally with Android Studio

1. Open this folder in **Android Studio**.
2. Wait for Gradle sync to finish.
3. Click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
4. Find the `.apk` at `app/build/outputs/apk/debug/app-debug.apk`.

## Updating the Calculator

Edit `app/src/main/assets/index.html` and push again to generate a new APK.
