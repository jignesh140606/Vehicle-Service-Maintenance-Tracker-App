# Firebase Setup Guide

## Project Configuration

### Firebase Project ID
- **Project ID**: madexam-5f186

## Prerequisites

1. Firebase Project already created
2. Flutter SDK installed
3. Dart SDK installed
4. Android SDK (for Android build)
5. Xcode (for iOS build)

## Android Setup

### 1. Download google-services.json
- Go to Firebase Console
- Select your project
- Click on Settings (gear icon)
- Click on "Your apps"
- Select or create your Android app
- Download `google-services.json`
- Place it in: `android/app/`

### 2. Update build files

**android/build.gradle.kts**
```kotlin
plugins {
    id "com.android.application" version "8.1.0" apply false
    id "com.google.gms.google-services" version "4.4.1" apply false
}
```

**android/app/build.gradle.kts**
```kotlin
plugins {
    id "com.android.application"
    id "com.google.gms.google-services"
}
```

### 3. Enable Firebase in Android

Make sure the following permissions are in `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

## iOS Setup

### 1. Download GoogleService-Info.plist
- Go to Firebase Console
- Select your project
- Click on Settings (gear icon)
- Click on "Your apps"
- Select or create your iOS app
- Download `GoogleService-Info.plist`

### 2. Add to Xcode
- Open `ios/Runner.xcworkspace` in Xcode
- Drag `GoogleService-Info.plist` into the project
- Make sure it's added to the Runner target

### 3. Enable Firebase in iOS

In `ios/Runner/Info.plist`, make sure you have:

```xml
<key>FirebaseAppDelegateProxyEnabled</key>
<false/>
```

## Environment Setup

### 1. Create Environment File (Optional)

Create `.env` file in project root:

```
FIREBASE_PROJECT_ID=madexam-5f186
FIREBASE_API_KEY=YOUR_API_KEY
FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
FIREBASE_DATABASE_URL=YOUR_DATABASE_URL
FIREBASE_STORAGE_BUCKET=YOUR_STORAGE_BUCKET
```

### 2. Initialize Hive Database

The app automatically initializes Hive on startup. Local data is stored in:
- **Android**: `app_data/hive/`
- **iOS**: `Documents/hive/`

## Firestore Security Rules

Add these security rules to your Firestore database:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow read/write only for authenticated users
    match /users/{userId} {
      allow read, write: if request.auth.uid == userId;
      
      match /vehicles/{vehicleId} {
        allow read, write: if request.auth.uid == userId;
        
        match /{document=**} {
          allow read, write: if request.auth.uid == userId;
        }
      }
    }
  }
}
```

## Authentication Configuration

### Email/Password Authentication

1. Go to Firebase Console
2. Select Authentication
3. Click "Sign-in method"
4. Enable "Email/Password"

### Optional: Social Authentication

To add Google Sign-in:

1. Enable Google sign-in in Firebase Console
2. Set up OAuth consent screen
3. Add platform-specific credentials

## Cloud Messaging Setup (Optional)

For push notifications:

1. Enable Cloud Messaging in Firebase
2. Generate server keys
3. Configure in app settings

## First Run

```bash
# Clean previous builds
flutter clean

# Get dependencies
flutter pub get

# Run the app
flutter run
```

## Testing

### Test Account (for development)

Create a test account:
- Email: `test@example.com`
- Password: `Test@123456`

This account can be used for testing the app features.

## Troubleshooting

### Issue: Firebase initialization fails

**Solution**:
- Verify `google-services.json` is in `android/app/`
- Verify `GoogleService-Info.plist` is in Xcode project
- Run `flutter clean && flutter pub get`

### Issue: Notifications not working

**Solution**:
- Enable notifications in app settings
- Check Android manifest permissions
- Ensure Firebase Cloud Messaging is enabled

### Issue: Firestore connection fails

**Solution**:
- Check security rules
- Verify internet connectivity
- Check Firebase project is active

## Production Deployment

### Before deploying:

1. ✅ Test all features thoroughly
2. ✅ Update security rules for production
3. ✅ Enable proper error logging
4. ✅ Review and update API keys
5. ✅ Test offline functionality
6. ✅ Update app version in `pubspec.yaml`

### Release Build

**Android**:
```bash
flutter build apk --release
flutter build appbundle --release
```

**iOS**:
```bash
flutter build ios --release
```

## Support

For issues or questions:
1. Check Firebase documentation
2. Review Flutter Firebase plugins docs
3. Check GitHub issues
4. Create a new issue in the repository

---

**Last Updated**: 2026-04-02
