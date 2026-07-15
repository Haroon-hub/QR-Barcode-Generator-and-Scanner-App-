# QR Code Generator & Scanner

A premium, single-screen Flutter app for generating and scanning QR codes.

## Features
- Instant QR code generation from any text or URL
- Live camera QR scanning (with flash toggle & camera switch)
- Copy to clipboard / share results
- In-memory history (last 5 items) — tap to regenerate, long-press to delete
- Material 3 light theme with rounded cards, soft shadows and smooth animations

## Getting Started

These are the **customization files** (`lib/`, `pubspec.yaml`) for a standard
Flutter project. To run the app:

1. Create a fresh Flutter project (if you don't already have the native
   `android/` and `ios/` folders):
   ```bash
   flutter create qr_generator_scanner
   ```
2. Copy `lib/` and `pubspec.yaml` from this delivery into the generated
   project, overwriting the defaults.
3. Install dependencies:
   ```bash
   flutter pub get
   ```
4. Add the camera permission declarations below.
5. Run the app:
   ```bash
   flutter run
   ```

## Required Native Permissions

### Android — `android/app/src/main/AndroidManifest.xml`
Add inside the `<manifest>` tag, above `<application>`:
```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera" android:required="false" />
```

Also ensure `minSdkVersion` is at least `21` in `android/app/build.gradle`.

### iOS — `ios/Runner/Info.plist`
Add inside the top-level `<dict>`:
```xml
<key>NSCameraUsageDescription</key>
<string>This app needs camera access to scan QR codes.</string>
```

## Project Structure
```
lib/
  main.dart              # App entry point
  home_screen.dart        # The single "QR Code Generator & Scanner" screen
  widgets/
    gradient_button.dart      # Primary gradient CTA button
    secondary_button.dart     # Outlined secondary button
    premium_card.dart         # Reusable elevated rounded card
    qr_display_card.dart      # Animated QR code preview
    result_card.dart          # Result text, copy/share, char count, timestamp
    history_list.dart         # Recent history (max 5)
    qr_scanner_view.dart      # Full-screen camera scanner
  utils/
    app_colors.dart
    app_theme.dart
    scan_history_item.dart
```

## Packages Used
- `qr_flutter` — QR code rendering
- `mobile_scanner` — camera-based QR scanning
- `share_plus` — native share sheet
- `flutter/services.dart` — clipboard access
