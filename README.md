# FitPulse — AI Fitness Coach (Android)

100% free, offline-first, ad-free Android fitness coach built with **Kotlin, Jetpack Compose (Material 3), Room, CameraX, and MediaPipe Pose Landmarker**.

- **No INTERNET permission** — nothing ever leaves your phone.
- **No saved or uploaded camera footage** — pose detection runs purely in memory.
- **Five tabs**: Home, Workout, AI Camera, Progress, Profile.
- **Custom dark obsidian theme** with neon green (`#39FF14`) accents and custom FitPulse logo.

## How to Get Your Installable APK Using Only an Android Phone (No Computer Needed)

This project includes a ready-to-run **GitHub Actions workflow** (`.github/workflows/build-apk.yml`) that automatically downloads the free MediaPipe `pose_landmarker_lite.task` model, installs Gradle + Android SDK on GitHub's cloud runner, compiles `app-debug.apk`, and gives you a direct download link.

1. Unzip `FitPulse-Android-Project.zip` on your Android phone (Files app or ZArchiver).
2. Create a free account at [github.com](https://github.com) and create a new **public or private repository** named `FitPulse`.
3. Upload the extracted files from the `FitPulse/` folder into your repository (make sure `.github/workflows/build-apk.yml` is included — in mobile Chrome, switch to **Desktop site** if you want to drag/upload folders easily, or use the GitHub mobile app / Termux).
4. Once pushed to `main` (or manually triggered under the **Actions** tab → **Build FitPulse APK** → **Run workflow**), wait ~4–6 minutes for the green checkmark.
5. Open the completed workflow run → scroll to **Artifacts** → tap **FitPulse-debug-apk** to download the ZIP containing `app-debug.apk`.
6. Unzip it, tap `app-debug.apk`, allow **Install from this source** if Android asks, and install **FitPulse**!

## Important Disclosures

- This source package was created in a sandbox environment without the Android SDK, Gradle, `javac`, or outbound internet access, so **compilation, emulator/device testing, and live MediaPipe camera testing could not be executed in this sandbox**.
- On-device pose estimation on a single phone camera is approximate and may miss reps in poor lighting, cluttered backgrounds, or when joints leave the frame.
- `pose_landmarker_lite.task` is downloaded automatically by GitHub Actions during the build so the ZIP stays lightweight. If you build locally in Android Studio instead, download `pose_landmarker_lite.task` into `app/src/main/assets/`.
