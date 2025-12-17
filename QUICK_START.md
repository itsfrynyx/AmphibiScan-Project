# 🚀 AmphibiScan - Quick Start (15 Minutes)

## ⏱️ Get Running in 15 Minutes

### Prerequisites (Check First)
```bash
flutter doctor
# Should show: Flutter SDK ✓, Android SDK ✓, Android Studio ✓
```

---

## Step 1: Firebase Setup (5 min)

### 1a. Create Firebase Project
- Go to: https://console.firebase.google.com/
- Click: "Create project"
- Name: `AmphibiScan`
- Click: "Create project"

### 1b. Register Android App
- Click: Android icon
- Package: `com.amphibiscan.amphibiscan`
- Click: "Register app"
- Download: `google-services.json`
- Move to: `android/app/google-services.json`

### 1c. Enable Services (1 click each)
1. **Authentication** → Sign-in method → Anonymous → **Enable**
2. **Firestore Database** → Create database → Test mode
3. **Storage** → Get started → Done

### 1d. Copy Credentials
In Project Settings (⚙️):
- Copy: API Key
- Copy: App ID
- Copy: Messaging Sender ID
- Copy: Project ID
- Copy: Storage Bucket URL

---

## Step 2: Configure App (3 min)

### 2a. Update firebase_options.dart
Open: `lib/firebase_options.dart`

Replace the credentials:
```dart
static const FirebaseOptions android = FirebaseOptions(
  apiKey: 'YOUR_API_KEY_HERE',
  appId: 'YOUR_APP_ID_HERE',
  messagingSenderId: 'YOUR_SENDER_ID_HERE',
  projectId: 'YOUR_PROJECT_ID_HERE',
  storageBucket: 'YOUR_BUCKET.appspot.com',
  databaseURL: 'https://YOUR_PROJECT_ID.firebaseio.com',
);
```

### 2b. Verify google-services.json
```bash
ls -la android/app/google-services.json
# Should exist and be ~50KB
```

---

## Step 3: Get TensorFlow Model (5 min)

### 3a. Quick Option: Use Pre-trained Model
If you have a model file already:
```bash
# Place in:
# lib/ml/amphibian_model.tflite
```

### 3b. Train Option: Google Teachable Machine
1. Go to: https://teachablemachine.withgoogle.com/
2. New image project → Standard
3. Create 10 classes (copy names from `lib/ml/labels.txt`)
4. Upload images (20+ per class)
5. Train model
6. Export as TensorFlow Lite
7. Download, extract, move model file to `lib/ml/amphibian_model.tflite`

### 3c. Verify Setup
```bash
ls -la lib/ml/
# Should show:
# - amphibian_model.tflite (4-8 MB)
# - labels.txt (small)
```

---

## Step 4: Dependencies (2 min)

```bash
cd path/to/amphibiscan
flutter pub get
```

---

## Step 5: Run App (1 min)

### Option A: Physical Device
```bash
adb devices  # Should list your device
flutter run
```

### Option B: Emulator
```bash
flutter emulators --launch emulator_name
flutter run
```

---

## ✅ You're Done! 🎉

App should now:
- ✅ Launch without crashes
- ✅ Show 3-tab bottom navigation (Scan, History, Info)
- ✅ Open camera on Scan tab
- ✅ Capture and classify images
- ✅ Save to Firebase
- ✅ Show history

---

## 🧪 Quick Test (2 min)

1. Open app → **Scan** tab
2. Tap camera icon → Capture photo
3. Wait for classification
4. See results with species info
5. Go to **History** tab → See scan saved
6. Go to **Info** tab → Browse amphibians

---

## ❌ If It Crashes

### Error: "Model not found"
```bash
# Did you add amphibian_model.tflite?
ls lib/ml/amphibian_model.tflite
# If not, add it first (Step 3)
```

### Error: "Firebase not initialized"
```bash
# Check firebase_options.dart has real credentials
# Check google-services.json exists
flutter clean && flutter pub get && flutter run
```

### Error: "Camera permission denied"
```bash
adb shell pm grant com.amphibiscan.amphibiscan android.permission.CAMERA
flutter run
```

---

## 📚 Next: Full Setup

Once working, read for more details:
- `SETUP_GUIDE.md` - Complete setup
- `FIREBASE_DEPLOYMENT.md` - Deploy to Play Store
- `TESTING_GUIDE.md` - Full testing

---

## 🎯 Build for Release

When ready to deploy:

```bash
# Build APK
flutter build apk --release

# Build app bundle (for Play Store)
flutter build appbundle --release
```

---

## 🔗 Links

- Firebase: https://console.firebase.google.com/
- Teachable Machine: https://teachablemachine.withgoogle.com/
- Google Play: https://play.google.com/console

---

**Time to First Run: ~15 minutes** ⏱️

**Let's go! 🐸**
