# CodePad - Vivek Guha (Android APK Project)

A native Android WebView wrapper for **CodePad - Vivek Guha**, featuring offline HTML/CSS/JS live editing, monochrome Dark/Light mode synced with the Android status bar, mobile symbol bar, live console drawer, and native Android file-picker export.

## Option 1: Build the APK on GitHub (No Android Studio Needed)
1. Unzip this archive and upload all files (including the `.github` folder) to a new GitHub repository.
2. Open the repository's **Actions** tab and click the **Build CodePad APK** workflow (it runs automatically on push to `main`/`master`, or click **Run workflow**).
3. Wait ~2 minutes, then download **CodePad-Vivek-Guha-APK** from the Artifacts section, unzip it, and install `CodePad-Vivek-Guha.apk` on your Android phone.

## Option 2: Build Locally in Android Studio
1. Unzip this folder and open it in **Android Studio**.
2. Wait for Gradle Sync to finish.
3. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find the compiled APK at `app/build/outputs/apk/debug/app-debug.apk`.
