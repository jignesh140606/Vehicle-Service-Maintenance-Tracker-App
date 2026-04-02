# 🚀 Quick Start Guide

## Getting Started in 5 Minutes

### Prerequisites
- Flutter SDK 3.8.0 or higher
- Android Studio / Xcode
- Firebase account
- Git

### 1. Clone & Setup

```bash
# Clone the repository
git clone <repository-url>
cd vehicle_service_tracker

# Get dependencies
flutter pub get

# Run code generation (if needed)
flutter pub run build_runner build
```

### 2. Firebase Configuration

#### For Android:
1. Download `google-services.json` from Firebase Console
2. Place in: `android/app/google-services.json`

#### For iOS:
1. Download `GoogleService-Info.plist` from Firebase Console
2. Open `ios/Runner.xcworkspace` in Xcode
3. Drag `GoogleService-Info.plist` into the project

### 3. Run the App

```bash
# Run on emulator/device
flutter run

# Run specific device
flutter devices                    # List devices
flutter run -d <device_id>        # Run on specific device

# Run with debug output
flutter run -v
```

### 4. First Time Setup

- **Create Account**: Use email/password signup
- **Add Vehicle**: Tap FAB (+) button to add first vehicle
- **Track Service**: Navigate to add service records
- **View Analytics**: Check analytics tab for charts

---

## Common Commands

```bash
# Clean build
flutter clean
flutter pub get

# Run tests
flutter test

# Build APK (Android)
flutter build apk --release

# Build App Bundle (Android)
flutter build appbundle --release

# Build iOS
flutter build ios --release

# Check for issues
flutter analyze

# Format code
dart format .

# Upgrade packages
flutter pub upgrade
```

---

## Project Structure Quick Reference

| Folder | Purpose |
|--------|---------|
| `lib/models/` | Data models |
| `lib/services/` | Firebase, Database, Notifications |
| `lib/providers/` | State management |
| `lib/screens/` | UI screens |
| `lib/widgets/` | Reusable UI components |
| `lib/utils/` | Theme, colors, constants |
| `android/` | Android platform code |
| `ios/` | iOS platform code |
| `test/` | Unit tests |

---

## Key Features Overview

### 📱 Home Screen (Dashboard)
- List of all vehicles
- Add new vehicle with FAB
- Bottom navigation to other screens

### 🚗 Add Vehicle Screen
- Enter vehicle details
- Select fuel type
- Choose purchase date
- Save to Firebase

### 🔧 Service Tracking
- Record service date
- Select service type
- Enter cost
- Add notes

### 📊 Analytics
- Expense pie chart
- Service bar chart
- Monthly summaries

### 🏢 Service Centers
- Search nearby centers
- Filter by location
- Book services

### 👤 Profile
- View user info
- App details
- Sign out

---

## Troubleshooting

### Flutter Won't Run
```bash
flutter doctor              # Check all requirements
flutter doctor --verbose   # Detailed information
flutter clean             # Clean build cache
flutter pub get           # Reinstall dependencies
```

### Firebase Errors
- Check `google-services.json` location
- Verify Firebase project ID matches
- Ensure Android/iOS apps created in Firebase Console
- Check internet connection

### Build Errors
- Run: `flutter clean && flutter pub get`
- Check Flutter version: `flutter --version`
- Update: `flutter upgrade`
- Check Dart: `dart --version`

### Hot Reload Not Working
- Stop app and restart: `flutter run`
- Use: `flutter run -v` for verbose output
- Check file paths for errors

---

## Testing

```bash
# Run all tests
flutter test

# Run specific test
flutter test test/models_test.dart

# Run with coverage
flutter test --coverage

# View coverage (Linux/Mac)
lcov -l coverage/lcov.info
```

---

## Useful Tips

### 1. Use Dev Simulator
```bash
flutter emulators --launch android_emulator
# or
open -a Simulator
```

### 2. Hot Reload
- Press `r` in terminal to hot reload
- Press `R` to hot restart
- Press `q` to quit

### 3. Debug Mode
- Run: `flutter run -d all` on all devices
- Use `print()` or `logger.d()` for debugging
- Check Android Logcat: `adb logcat`

### 4. Performance Testing
- Run: `flutter run --profile`
- Use DevTools: `flutter pub global activate devtools`

### 5. App Icons & Splash
- Update icons in `assets/` folder
- Regenerate with `flutter_launcher_icons`

---

## File Editing Guide

### Adding a New Screen
1. Create `lib/screens/new_screen.dart`
2. Add to `lib/screens/index.dart`
3. Add route in `lib/utils/app_constants.dart`
4. Add route in `lib/main.dart`

### Adding a New Model
1. Create `lib/models/new_model.dart`
2. Implement `toMap()` and `fromMap()`
3. Add to `lib/models/index.dart`

### Adding a New Provider
1. Create `lib/providers/new_provider.dart`
2. Extend `ChangeNotifier`
3. Add to `MultiProvider` in `main.dart`

### Adding a New Service
1. Create `lib/services/new_service.dart`
2. Implement required methods
3. Use in providers as needed

---

## Performance Tips

1. Use `const` constructors where possible
2. Avoid rebuilds with `Consumer` widgets
3. Cache images with `CachedNetworkImage`
4. Use `ListView.builder()` for large lists
5. Dispose resources in `dispose()` method

---

## Firebase Tips

### Enable Offline Support
- Already configured with Hive
- Data automatically cached locally

### Monitor Usage
- Go to Firebase Console
- Check "Usage" tab
- Monitor Firestore read/write operations

### Enable Notifications
- Configure Firebase Cloud Messaging
- Update Android `build.gradle`
- Update iOS `Podfile`

---

## Debugging Tools

### Flutter DevTools
```bash
flutter pub global activate devtools
devtools
```

### Logcat (Android)
```bash
adb logcat | grep flutter
```

### Device Logs (iOS)
- Open Xcode Organizer
- Select device
- View console logs

### Logger Package
```dart
import 'package:logger/logger.dart';
final logger = Logger();
logger.d('Debug message');
logger.e('Error message');
```

---

## Next Steps

1. ✅ Complete Firebase setup
2. ✅ Test on physical device
3. ✅ Configure push notifications
4. ✅ Add user profile pictures
5. ✅ Customize app theme
6. ✅ Prepare app store listings
7. ✅ Submit to app stores

---

## Useful Resources

- **Flutter Docs**: https://flutter.dev/docs
- **Firebase Setup**: https://firebase.google.com/docs/flutter/setup
- **Pub Packages**: https://pub.dev
- **Stack Overflow**: Tag with `flutter`
- **GitHub Issues**: https://github.com/flutter/flutter/issues

---

## Support

For issues or questions:
1. Check documentation files
2. Review test files for examples
3. Check Flutter documentation
4. Search Stack Overflow
5. Create GitHub issue

---

**Happy Coding! 🎉**

*Last Updated: 2024*  
*For detailed setup, see FIREBASE_SETUP.md and DEVELOPMENT.md*
