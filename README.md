# Character Vault Android v0.1

Android packaging of the Character Vault prototype.

## What this Android build adds

- Native Android launcher / APK target.
- Character data persists inside Android WebView storage on the phone.
- Internet permission for the live 5etools structured-data provider.
- Android system file picker for Character Vault JSON imports.
- Android system Save dialog for character JSON exports.
- Android Back closes dialogs, steps backward through character creation, or returns to the Vault before exiting.
- Responsive phone UI and safe-area handling.

## Android project

- Package: `com.charactervault.app`
- Min Android: API 23
- Target / compile SDK: API 35
- Java 17
- No third-party runtime dependencies.

## Build

Open the folder in Android Studio and choose **Build > Build APK(s)**, or with Android SDK + Gradle installed:

```bash
gradle assembleDebug
```

The APK is produced at:

`app/build/outputs/apk/debug/app-debug.apk`

A GitHub Actions workflow is included at `.github/workflows/build-apk.yml` and produces the same debug APK as a downloadable workflow artifact.

## Architecture note

v0.1 intentionally keeps the proven Character Vault HTML/JS rules engine in a native WebView shell. This makes the current prototype immediately phone-native while preserving the clean separation between the shared vault/dice UI and future D&D/PF2e rules engines. We can progressively replace individual screens with native Android UI later without changing the saved character format.
