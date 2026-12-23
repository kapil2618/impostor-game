# Impostor — Android APK Build Kit (Capacitor 8 + GitHub Actions)

Builds a standalone offline Android APK (`app-debug.apk`) in GitHub Actions without installing Android Studio locally.

## Quick Steps

1. Create a new GitHub repository (public or private).
2. Extract this zip and push its contents to the repo:
   ```bash
   cd impostor-android-apk-kit
   git init
   git add .
   git commit -m "Initial Impostor Android kit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. Open your repo on GitHub -> **Actions** tab -> click the **Build Android APK** run.
4. Once it turns green (~2-3 minutes), scroll down to **Artifacts** and download **impostor-debug-apk**.
5. Unzip it to get `app-debug.apk`, send it to your friend's Android phone (WhatsApp, Telegram, or Quick Share), and tap to install (enable **Install unknown apps** if prompted).

## Editing the Game Later
Edit `www/index.html`, commit, and push to `main`—GitHub Actions will automatically build a fresh APK.
