# JARVIS Assistant — Android starter project

This is a native Android Studio starter project with:
- Futuristic dark JARVIS-style screen
- Microphone permission and Android speech recognition
- Text-to-speech replies (selects a female-labelled installed voice if Android exposes one)
- Basic commands: battery, time, date, Wi-Fi settings, alarms, phone settings

## Open and build
1. Install Android Studio on a computer.
2. Extract this ZIP and open the `JarvisAssistant` folder in Android Studio.
3. Let Gradle sync. Install Android SDK 35 if Android Studio asks.
4. Connect your Android phone with USB debugging enabled, then press Run.
5. Allow microphone permission when prompted.

## Important limitations
- This is a starter source project, not a prebuilt APK.
- Speech recognition is provided by Android's speech service and may need internet or an installed offline language pack; offline availability varies by phone.
- Female TTS voice depends on a compatible female voice installed in Android's Text-to-Speech settings. If none is installed, Android uses its default voice.
- Online conversational AI is not connected yet. It needs a secure backend/API configuration; do not put a private API key directly in the Android app.
- Android restricts what apps can control. Wi-Fi opens system settings rather than silently toggling Wi-Fi.

## Next development step
Connect a secure AI backend for online chat, then add a proper offline command engine and language selection for Hindi/English.


## Build using only your phone (cloud build)
1. In your phone browser, sign in to GitHub and create a new **public or private** repository named `JarvisAssistant`.
2. Extract this ZIP with your phone's file manager.
3. Open the new repository on GitHub, choose **Add file → Upload files**, and upload the extracted project contents (including the hidden `.github/workflows/build-apk.yml` folder/file). If your file manager hides dot-folders, enable hidden files first.
4. Commit the upload to the `main` branch.
5. Open the repository's **Actions** tab. Select **Build JARVIS APK**, then **Run workflow** if it has not started automatically.
6. Wait for the workflow to finish. Open the completed run and download the **JARVIS-debug-APK** artifact.
7. Extract the downloaded artifact ZIP, tap `app-debug.apk`, and allow installation from your browser/files app if Android asks.

This cloud build uses GitHub Actions; it does not mean the APK is already built in this starter ZIP.
