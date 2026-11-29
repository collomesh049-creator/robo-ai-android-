# ROBO AI Android wrapper

This project wraps the existing ROBO AI Lovable website in Android WebView.

## Camera and microphone
The app declares `CAMERA` and `RECORD_AUDIO`, then handles WebView's `onPermissionRequest` callback. Android runtime permission approval is still required. Requests are restricted to `robo-heartbeat-host.lovable.app`.

## Build APK in GitHub
1. Upload all files and folders in this project to the root of your GitHub repository.
2. Open the repository's **Actions** tab.
3. Select **Build ROBO AI APK** and tap **Run workflow** (or push a commit to `main`).
4. When the workflow finishes, open its run and download the `robo-ai-debug-apk` artifact.
5. Extract the ZIP to get `app-debug.apk`, then install it.

This is a debug APK for testing, not a Play Store release. A release build should be signed securely before distribution.
