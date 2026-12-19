# AuraVis 120 — 120 Hz GLSL Music Visualizer for Android

Custom Android OpenGL ES 3.0 music visualizer built with **zero third-party dependencies** so it compiles cleanly in GitHub Actions or Android Studio in minutes.

## Build Your APK (No PC / Android Studio Needed)
1. Unzip `AuraVis120-Android.zip` and create a new repository on https://github.com/new (e.g. `AuraVis120`).
2. Upload everything inside `AuraVis120/` — confirm `.github/workflows/build-apk.yml` is present in the repo (if mobile browser upload skips dotfiles, use **Add file -> Create new file** and paste `.github/workflows/build-apk.yml`).
3. Open the **Actions** tab -> run/wait ~2-3 min for **Build AuraVis 120 APK** to turn green.
4. Click the completed run -> **Artifacts** -> download `AuraVis120-debug-apk.zip`.
5. Unzip and install `app-debug.apk` on Android 10+ (API 29+).

## Using With YouTube Music or Other Apps
1. Start playing music in **YouTube Music** (or Spotify, VLC, etc.).
2. Open **AuraVis 120** and tap **Apps (YT)** -> grant audio permission and confirm capture prompt. (Or try **Mix** for legacy `Visualizer(0)` output-mix mode without the capture prompt.)
3. Swipe left/right to switch shaders, double-tap to cycle color palettes, single-tap to hide/show the glass dock.
