# Sizes

| What | Size | Notes |
|---|---|---|
| Play Store icon | 512 x 512 px PNG | Full square; Google Play applies the rounded mask |
| Adaptive icon (Android 8+) | 108 x 108 dp per layer | Foreground + background; keep the logo inside the 66 dp circle |
| Feature graphic | 1024 x 500 px | Needed for the store listing |
| Phone screenshots | 2-8 images; 16:9 or 9:16; each side 320-3840 px | Take them from the emulator or a phone |

Generators
- Flutter: the flutter_launcher_icons and flutter_native_splash packages create all sizes from one image.
- Expo: set `icon`, `android.adaptiveIcon` and `splash` in app.json; EAS Build makes the sizes.
- Android Studio: right-click res > New > Image Asset (launcher icons, including adaptive).
