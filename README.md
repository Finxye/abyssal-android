# ABYSSAL — Android APK build

This project packages the ABYSSAL game as an Android app using Capacitor. The game assets are bundled locally, so gameplay does not require an internet connection.

## Build a downloadable APK with GitHub Actions

1. Sign in to GitHub and create a **new empty repository** named `abyssal-android`.
2. Extract this ZIP on your computer.
3. Upload **the contents** of the extracted folder to the repository (including the hidden `.github` folder). The workflow file must be at `.github/workflows/build-apk.yml`.
4. Open the repository's **Actions** tab. If GitHub asks, enable Actions.
5. Select **Build APK** in the left sidebar, then choose **Run workflow**.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run. Under **Artifacts**, download `abyssal-apk`.
8. Extract the downloaded artifact. It contains `app-debug.apk`.
9. Transfer `app-debug.apk` to your Android phone and tap it to install. If Android asks, allow your file manager/browser to install apps from that source.

The workflow also builds automatically whenever you push changes to the `main` or `master` branch.

## Build locally

Requirements: Node.js, Java 17, Android Studio and Android SDK.

```bash
npm install
npx cap add android
npx cap sync android
```

Then open the `android` folder in Android Studio and build the debug APK, or run:

```bash
cd android
./gradlew assembleDebug
```

The APK is created at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Important

The generated `app-debug.apk` is suitable for testing and direct installation. It is not a Play Store release-signed APK. A Play Store release requires a separately signed release build.
