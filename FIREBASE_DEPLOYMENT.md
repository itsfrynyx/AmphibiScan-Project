# AmphibiScan - Firebase & Deployment Setup Wizard

## Quick Firebase Setup

### Step 1: Create Firebase Project (5 minutes)

1. Go to https://console.firebase.google.com/
2. Click "Add project"
3. Enter: `AmphibiScan`
4. Uncheck "Enable Google Analytics" (optional)
5. Click "Create project"
6. Wait for project creation

### Step 2: Register Android App (10 minutes)

1. In Firebase Console, click the Android icon
2. Package name: `com.amphibiscan.amphibiscan`
3. App nickname: `AmphibiScan` (optional)
4. Debug SHA-1: Leave blank for now
5. Click "Register app"
6. Download `google-services.json`
7. Save to: `android/app/google-services.json`

### Step 3: Enable Authentication (2 minutes)

1. In Firebase Console, go to **Authentication**
2. Click **Sign-in method** tab
3. Click on **Anonymous** provider
4. Toggle to **Enable**
5. Click **Save**

### Step 4: Create Firestore Database (5 minutes)

1. In Firebase Console, go to **Firestore Database**
2. Click **Create database**
3. Select **Start in test mode** (for development)
4. Choose region: **us-central1** (or closest to you)
5. Click **Create**
6. Database is now ready

**Note:** Update security rules for production!

### Step 5: Create Storage Bucket (2 minutes)

1. In Firebase Console, go to **Storage**
2. Click **Get started**
3. Accept default settings
4. Click **Done**
5. Storage bucket created

### Step 6: Get Firebase Credentials (10 minutes)

1. In Firebase Console, go to **Project Settings** (⚙️ icon, top right)
2. Click **Android** app listing
3. Scroll down to find your `google-services.json` download link (already downloaded in Step 2)
4. Go to **Project Settings** → **Service Accounts** tab
5. Click **Generate New Private Key** (for backend use if needed)
6. Copy these values:

```
API Key: [Your API Key]
App ID: [Your App ID]
Messaging Sender ID: [Your Messaging Sender ID]
Project ID: [Your Project ID]
Storage Bucket: [Your Storage Bucket]
```

### Step 7: Update firebase_options.dart

Open `lib/firebase_options.dart` and replace with your values:

```dart
import 'package:firebase_core/firebase_core.dart' show FirebaseOptions;

class DefaultFirebaseOptions {
  static const FirebaseOptions android = FirebaseOptions(
    apiKey: 'AIzaSyDxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
    appId: '1:123456789:android:abcdefghijklmnop',
    messagingSenderId: '123456789',
    projectId: 'amphibiscan-abc123',
    storageBucket: 'amphibiscan-abc123.appspot.com',
    databaseURL: 'https://amphibiscan-abc123.firebaseio.com',
  );

  static const FirebaseOptions currentPlatform = android;
}
```

### Step 8: Set Firebase Security Rules

Go to **Firestore Database** → **Rules** tab, replace with:

```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/scans/{document=**} {
      allow read, write: if request.auth.uid == userId;
    }
  }
}
```

Then click **Publish**.

Go to **Storage** → **Rules** tab, replace with:

```firebase
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /scans/{userId}/{allPaths=**} {
      allow read, write: if request.auth.uid == userId;
    }
  }
}
```

Then click **Publish**.

---

## Building for Release

### Step 1: Generate Signing Key

```bash
cd android/app
keytool -genkey -v -keystore ~/amphibiscan-key.jks \
  -keyalg RSA -keysize 2048 -validity 10000 -alias amphibiscan
cd ../..
```

**Remember the password!**

### Step 2: Create signing config

Create `android/key.properties`:

```properties
storePassword=YOUR_STORE_PASSWORD
keyPassword=YOUR_KEY_PASSWORD
keyAlias=amphibiscan
storeFile=/path/to/amphibiscan-key.jks
```

### Step 3: Build Release APK

```bash
flutter build apk --release
# Output: build/app/outputs/flutter-app.apk
```

### Step 4: Build App Bundle (for Google Play Store)

```bash
flutter build appbundle --release
# Output: build/app/outputs/bundle/release/app-release.aab
```

---

## Deploying to Google Play Store

### Step 1: Create Google Play Developer Account
- Go to https://play.google.com/console
- Create account ($25 USD one-time fee)
- Complete store setup

### Step 2: Create App Listing
1. Click "Create app"
2. Enter app name: "AmphibiScan"
3. Default language: English
4. App type: Application
5. Category: Education
6. Click "Create app"

### Step 3: Fill App Information
- Complete all required fields
- Add screenshots (min 2, max 8)
- Add app icon
- Write compelling description
- Add privacy policy URL

### Step 4: Upload Release Build
1. Go to **Release** section
2. Click **Create new release**
3. Upload `app-release.aab`
4. Fill in release notes
5. Review all information

### Step 5: Submit for Review
1. Click **Review and roll out to production**
2. Review all information
3. Confirm compliance
4. Click **Start rollout to production**
5. Wait 2-3 hours for review

---

## Post-Deployment Checklist

- [ ] Firebase project created and configured
- [ ] Android app registered with Firebase
- [ ] google-services.json placed correctly
- [ ] firebase_options.dart updated
- [ ] Security rules set for production
- [ ] APK/AAB built successfully
- [ ] App tested on device
- [ ] Release notes prepared
- [ ] Privacy policy ready
- [ ] Google Play Store listing complete
- [ ] App submitted for review
- [ ] Monitoring enabled (Firebase Console)

---

## Monitoring & Maintenance

### Firebase Console Monitoring
1. Check **Performance** metrics
2. Monitor **Crash Analytics**
3. Review **Performance**
4. Check **Storage usage**

### Google Play Console Monitoring
1. Monitor **Crashes & ANRs**
2. Check **User reviews**
3. Monitor **Installation stats**
4. Review **User feedback**

### Update App
```bash
# Version bump in pubspec.yaml
version: 1.0.1+2

# Rebuild
flutter build appbundle --release

# Upload new version to Play Store
```

---

## Troubleshooting Deployment

### Issue: APK build fails
```bash
flutter clean
flutter pub get
flutter build apk --release
```

### Issue: Firebase connection error
- Verify google-services.json location
- Check firebase_options.dart credentials
- Ensure Firebase APIs enabled in console

### Issue: Play Store rejection
- Check content policy compliance
- Add missing privacy policy
- Fix any policy violations
- Resubmit

### Issue: App crashes after deploy
- Check Firebase console for crash reports
- Review affected Android versions
- Roll back or fix issue
- Test thoroughly before redeploying

---

## Security Best Practices

### 1. Protect Credentials
- ✅ Never commit google-services.json to public repos
- ✅ Never commit firebase_options.dart with real keys
- ✅ Use environment variables for sensitive data
- ✅ Rotate Firebase keys regularly

### 2. Firebase Security Rules
- ✅ Use least privilege principle
- ✅ Authenticate before accessing data
- ✅ Validate user IDs
- ✅ Encrypt sensitive data

### 3. App Security
- ✅ Use ProGuard/R8 obfuscation
- ✅ Enable certificate pinning
- ✅ Validate SSL certificates
- ✅ Secure API calls with HTTPS

### 4. Data Protection
- ✅ Enable Firestore backups
- ✅ Monitor Storage usage
- ✅ Set spending limits
- ✅ Implement data retention policies

---

## Cost Estimation

### Firebase (Always Free Tier)
- Authentication: Up to 50K sign-ups/month free
- Firestore: 1GB storage free (~100K documents)
- Storage: 5GB free

### Beyond Free Tier (Pay-as-you-go)
- Firestore reads: $0.06 per 100K reads
- Firestore writes: $0.18 per 100K writes
- Storage: $0.18/GB after 5GB

### Typical Monthly Cost (100 active users)
- Reads: ~$2-5
- Writes: ~$1-2
- Storage: $0-5
- **Total: ~$5-12/month**

---

## Useful Links

- Firebase Console: https://console.firebase.google.com/
- Google Play Console: https://play.google.com/console
- Flutter Deployment: https://flutter.dev/docs/deployment/android
- Firebase Docs: https://firebase.google.com/docs/android/setup

---

## Support Resources

- **Firebase Help:** https://firebase.google.com/support
- **Google Play Support:** https://support.google.com/googleplay/
- **Flutter Community:** https://flutter.dev/community
- **Stack Overflow:** `flutter`, `firebase`, `android` tags

---

## Next Steps

1. ✅ Complete Firebase setup above
2. ✅ Update firebase_options.dart
3. ✅ Place google-services.json
4. ✅ Get TensorFlow Lite model
5. ✅ Run `flutter pub get`
6. ✅ Test on device
7. ✅ Build APK for testing
8. ✅ Submit to Play Store

**Estimated Time: 1-2 hours**

Good luck! 🚀🐸
