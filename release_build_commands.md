# Release builds

Flutter
```
flutter build apk --release          # build/app/outputs/flutter-apk/app-release.apk
flutter build appbundle --release    # .aab for the Play Store
flutter install                      # or: adb install build/app/outputs/flutter-apk/app-release.apk
```

Expo (React Native) with EAS
```
npm install -g eas-cli
eas build -p android --profile preview      # set "buildType": "apk" in eas.json for the preview profile
```

Android Studio (Kotlin)
- Build > Generate Signed App Bundle / APK > APK > create a new keystore (keep it safe, never commit it) > release.
- Install: `adb install app-release.apk` or drag the APK onto the emulator.

Before you share the APK: bump the version, test it on two screen sizes, and check the app name and icon.
