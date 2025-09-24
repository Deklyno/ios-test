# SM$H Flutter (MVP v2)

Improvements:
- Permission handling (Bluetooth/Location).
- Toggle auto-upload + "Upload now".
- Settings screen for API base URL (saved in SharedPreferences).

## Firebase Setup

This app uses Firebase Core and Auth. Add platform config files:

- Android
	- In Firebase Console, add an Android app with package name `com.example.smsh_app` (or your chosen `applicationId`).
	- Download `google-services.json` and place it at `android/app/google-services.json`.
	- The Google Services Gradle plugin is already configured.

- iOS
	- In Firebase Console, add an iOS app with your bundle identifier (from Xcode Runner target).
	- Download `GoogleService-Info.plist` and place it at `ios/Runner/GoogleService-Info.plist`.
	- Ensure the plist is included in Runner target’s Copy Bundle Resources in Xcode.

After adding files, rebuild:

```powershell
flutter clean
flutter pub get
flutter run
```
