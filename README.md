# ShiftMate — Local Android Roster & Wage App

This package contains both:
1. **A complete, ready-to-compile Android Studio APK project** (`app/`, `build.gradle.kts`, `MainActivity.kt`, etc.) with native Android Downloads integration for CSV/JSON backups and offline persistence.
2. **`ShiftMate-Offline.html`** — a standalone single-file version you can copy directly to your phone and open immediately in Chrome without compiling anything.

---

## Option 1: Build the `.apk` in Android Studio (Local PC/Mac)
1. Unzip this folder and open it in **Android Studio** (`File > Open`).
2. Wait ~1 minute for Gradle to sync dependencies.
3. Click **Build > Build App Bundle(s) / APK(s) > Build APK(s)** (or run `gradle assembleDebug` in the terminal).
4. Locate your APK at:
   `app/build/outputs/apk/debug/app-debug.apk`
5. Transfer `app-debug.apk` to your Android phone and tap it to install.

---

## Option 2: Build the `.apk` Online via GitHub Actions (No Software Install Needed)
1. Create a free repository on GitHub and upload all files from this unzipped folder.
2. Open the **Actions** tab in your GitHub repository and run **Build Android APK**.
3. Once finished (~2 minutes), download **ShiftMate-APK** (`app-debug.apk`) from the Artifacts section and install it on your phone.

---

## Option 3: Instant Offline App on Your Phone (Zero Build Required)
1. Copy `ShiftMate-Offline.html` to your phone's `Downloads` folder.
2. Open it in **Google Chrome** on your phone.
3. Tap the **⋮** menu > **Add to Home screen** to place an app icon directly on your home screen. It runs 100% offline.
