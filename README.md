# Impostor Game

An offline pass-and-play Impostor word game wrapped with Capacitor 8 for Android.

## Play in a Browser

Open `www/index.html` directly in any modern web browser. No server or internet connection is required.

## Download the Android APK

1. Open the **Actions** tab in this repository.
2. Select the latest successful **Build Android APK** workflow run.
3. Under **Artifacts**, download `impostor-debug-apk` (retained for 30 days).
4. Extract the zip to get `app-debug.apk` and install it on your Android device.

## Local Capacitor Setup

```bash
npm install
npx cap add android
npm run sync
```

## Repository Structure

```text
.
├── .github/workflows/build-apk.yml  # GitHub Actions workflow to build the Android APK
├── www/                             # Web game files (entry point: www/index.html)
├── capacitor.config.json            # Capacitor configuration
└── package.json                     # Dependencies and npm scripts
```
