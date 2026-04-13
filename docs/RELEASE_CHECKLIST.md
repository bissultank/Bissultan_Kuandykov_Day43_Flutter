# Android Release Checklist

## 1. Versioning
- Current Flutter version in `pubspec.yaml`: `1.1.0+2`
- Format:
  - `versionName` = `1.1.0`
  - `versionCode` = `2`
- Before each release, increment at least `+versionCode`.

## 2. Signing (keystore)
- Build config is ready in `android/app/build.gradle.kts`:
  - Reads `android/key.properties`
  - Uses `release` signing config when file exists
- Create keystore once:
```powershell
keytool -genkey -v -keystore android/app/upload-keystore.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
```
- Copy template and fill secrets:
```powershell
Copy-Item android/key.properties.example android/key.properties
```
- `android/key.properties` and `android/app/upload-keystore.jks` are ignored in git.

## 3. Launcher icon and splash
- Configured in `pubspec.yaml`:
  - `flutter_launcher_icons`
  - `flutter_native_splash`
- Regenerate:
```powershell
flutter pub get
dart run flutter_launcher_icons
dart run flutter_native_splash:create
```

## 4. Permissions and privacy
- App does not request camera/photo/notification permissions in `AndroidManifest.xml`.
- No runtime prompts for sensitive permissions.
- If later added:
  - Update Play Console Data safety
  - Add in-app/privacy policy text
  - Add runtime permission rationale.

## 5. Build and smoke test
- Build release AAB:
```powershell
flutter build appbundle --release
```
- Build release APK (optional):
```powershell
flutter build apk --release
```
- Install and verify on device:
  - Launch app
  - Login
  - Load tasks
  - Add/delete task
  - Logout

