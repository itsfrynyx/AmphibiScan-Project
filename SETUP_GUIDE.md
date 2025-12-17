# AmphibiScan - Amphibian Image Classifier
## Complete Setup & Configuration Guide

### Project Overview
AmphibiScan is a Flutter-based mobile application that classifies 10 specific amphibian species using TensorFlow Lite and Firebase integration. The app combines real-time camera capture, machine learning inference, and cloud storage to create an engaging amphibian identification experience.

---

## ✅ Prerequisites

Before starting, ensure you have:

1. **Flutter SDK** (3.0.0+)
   - Download from: https://flutter.dev/docs/get-started/install
   
2. **Android SDK** (minimum API 21)
   - Android Studio recommended for SDK management
   
3. **Firebase Project**
   - Create at: https://console.firebase.google.com/
   
4. **TensorFlow Lite Model**
   - Pre-trained model or custom trained model (see instructions below)

---

## 📦 Installation Steps

### 1. Set Up Firebase Project

#### A. Create Firebase Project
1. Go to https://console.firebase.google.com/
2. Click "Create a Project" or "Add Project"
3. Enter project name: `AmphibiScan`
4. Enable Google Analytics (optional)
5. Click "Create Project"

#### B. Add Android App
1. In Firebase Console, click Android icon
2. Register app with package name: `com.amphibiscan.amphibiscan`
3. Download `google-services.json`
4. Place in: `android/app/google-services.json`

#### C. Enable Required Services
1. Go to Authentication → Sign-in method
2. Enable "Anonymous"
3. Go to Firestore Database
4. Create in "Native mode"
5. Set location (recommended: us-central1)
6. Go to Storage
7. Create bucket (default location is fine)

#### D. Update Firebase Rules (for testing)
**Firestore Rules:**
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

**Storage Rules:**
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

#### E. Update firebase_options.dart
1. In Firebase Console, go to Project Settings
2. Copy your Firebase credentials:
   - API Key
   - App ID
   - Messaging Sender ID
   - Project ID
   - Storage Bucket
   - Database URL (if applicable)

3. Update `lib/firebase_options.dart`:

```dart
static const FirebaseOptions android = FirebaseOptions(
  apiKey: 'YOUR_API_KEY',
  appId: 'YOUR_APP_ID',
  messagingSenderId: 'YOUR_MESSAGING_SENDER_ID',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_STORAGE_BUCKET.appspot.com',
  databaseURL: 'https://YOUR_PROJECT_ID.firebaseio.com',
);
```

### 2. Obtain TensorFlow Lite Model

#### Option A: Use Google's Teachable Machine (Recommended)

1. Go to https://teachablemachine.withgoogle.com/
2. Click "Image Project" → "Standard Image Model"
3. Create 10 classes for each amphibian species
4. Upload training images (20-30 images per species)
5. Train the model
6. Export → Download TensorFlow Lite model
7. Extract the downloaded zip file

#### Option B: Convert Existing Model

If you have a trained model:
```bash
tflite_convert --output_file=model.tflite \
  --saved_model_dir=/path/to/saved_model
```

#### Place Model Files

1. Extract model zip file
2. You'll find:
   - `converted_model.tflite` (or similar)
   - `labels.txt`

3. Place in your project:
   - `lib/ml/amphibian_model.tflite` (model file)
   - `lib/ml/labels.txt` (labels file)

**Labels file format (one label per line):**
```
Axolotl
Red-eyed Tree Frog
Purple Frog
Glass Frog
Tiger Salamander
Panamanian Golden Frog
Chinese Giant Salamander
Cane Toad
Fire Salamander
Blue Poison Dart Frog
```

### 3. Project Setup

```bash
# Clone/Navigate to project directory
cd path/to/amphibiscan

# Get Flutter dependencies
flutter pub get

# Run the app
flutter run

# Build for release
flutter build apk --release
```

---

## 🔧 Configuration Files

### pubspec.yaml
All dependencies are pre-configured. Key packages:
- `firebase_core`, `firebase_auth`, `firebase_storage`, `cloud_firestore` - Firebase
- `tflite_flutter` - ML inference
- `camera` - Camera access
- `image_picker` - Gallery selection
- `provider` - State management

### android/app/build.gradle
- Configured with Firebase dependencies
- TensorFlow Lite dependencies included
- Minimum SDK: 21
- Target SDK: Latest (33+)

### android/app/src/main/AndroidManifest.xml
- Camera permissions included
- Storage permissions included
- Internet permissions for Firebase

---

## 🧠 Model Architecture

### Input
- Image size: 224x224 pixels
- Channels: RGB (3 channels)
- Range: Normalized to [0, 1]

### Output
- 10 class probabilities (one per amphibian species)
- Confidence scores sum to 1.0

### Inference Pipeline
1. Capture/Load image
2. Resize to 224x224
3. Normalize pixel values
4. Run through TFLite model
5. Get prediction (highest confidence)

---

## 📱 App Structure

```
lib/
├── main.dart                 # App entry point
├── firebase_options.dart     # Firebase config (UPDATE THIS!)
├── screens/
│   ├── home_screen.dart      # Bottom nav hub
│   ├── camera_screen.dart    # Real-time camera & classification
│   ├── result_screen.dart    # Results display
│   ├── history_screen.dart   # Scan history & stats
│   └── info_screen.dart      # Amphibian info database
├── services/
│   ├── firebase_service.dart # Firebase operations
│   └── classifier.dart       # TFLite inference
├── models/
│   ├── amphibian_species.dart # Species data
│   └── classification_result.dart # Result model
├── widgets/
│   └── custom_widgets.dart   # Reusable UI components
└── ml/
    ├── amphibian_model.tflite # Model file (download)
    └── labels.txt            # Labels file (create)
```

---

## 🚀 Running the App

### Development
```bash
# Connect Android device or start emulator
adb devices

# Run app in debug mode
flutter run

# Enable debug logs
flutter run -v
```

### Testing
```bash
# Run tests (if available)
flutter test

# Build APK for distribution
flutter build apk --release
```

### Troubleshooting

**Issue: "TensorFlow Lite model not found"**
- Ensure model file is in `lib/ml/amphibian_model.tflite`
- Check `pubspec.yaml` includes `lib/ml/` in assets
- Run `flutter pub get`

**Issue: "Firebase not initialized"**
- Update `firebase_options.dart` with correct credentials
- Ensure `google-services.json` is in `android/app/`
- Check Firebase rules allow anonymous auth

**Issue: "Camera not working"**
- Check camera permissions are granted
- Try on physical device (emulator camera support varies)
- Verify `AndroidManifest.xml` has camera permissions

**Issue: "Image classification slow"**
- Confirm model file is optimized (quantized)
- Use release build: `flutter build apk --release`
- Test on higher-end device if possible

---

## 📊 Firestore Database Structure

```
users/
└── {userId}/
    └── scans/
        └── {docId}/
            ├── label: string (e.g., "Axolotl")
            ├── confidence: number (0.0-1.0)
            ├── timestamp: string (ISO 8601)
            ├── imageUrl: string (Firebase Storage URL)
            └── createdAt: timestamp (server timestamp)
```

---

## 🌐 Firebase Storage Structure

```
scans/
└── {userId}/
    ├── {timestamp}.jpg
    ├── {timestamp}.jpg
    └── ...
```

---

## 🎨 App Features

### 1. Camera Screen
- Real-time camera preview
- Capture button for image classification
- Gallery picker option
- Loading overlay during classification

### 2. Result Screen
- Displays captured image
- Shows predicted amphibian with scientific name
- Confidence score visualization
- Detailed species information
- Options to scan again or go back

### 3. History Screen
- Lists all previous scans
- Shows statistics (total scans, most detected, avg confidence)
- Displays timestamp and confidence for each scan
- Pull-to-refresh functionality

### 4. Info Screen
- Database of all 10 amphibian species
- Expandable species cards with:
  - Common name
  - Scientific name
  - Description
  - Habitat info
  - Conservation status
  - Fun facts
- Educational facts about amphibians
- Conservation awareness section

---

## 📝 Amphibian Species Reference

1. **Axolotl** - Ambystoma mexicanum
2. **Red-eyed Tree Frog** - Agalychnis callidryas
3. **Purple Frog** - Nasikabatrachus sahyadrensis
4. **Glass Frog** - Centrolenidae family
5. **Tiger Salamander** - Ambystoma tigrinum
6. **Panamanian Golden Frog** - Atelopus zeteki
7. **Chinese Giant Salamander** - Andrias davidianus
8. **Cane Toad** - Rhinella marina
9. **Fire Salamander** - Salamandra salamandra
10. **Blue Poison Dart Frog** - Dendrobates tinctorius "azureus"

---

## 🔒 Security Best Practices

1. **Keep google-services.json private** - Never commit to public repos
2. **Update Firebase Rules** - Adjust for production security
3. **Enable HTTPS only** - Firebase provides this by default
4. **Limit API keys** - Restrict API key usage in Firebase Console
5. **Monitor Firestore usage** - Set spending limits in Firebase

---

## 📈 Performance Optimization

1. **Model Optimization**
   - Use quantized TFLite models (reduced size and inference time)
   - Optimize layer architecture for mobile

2. **Image Processing**
   - Resize images before inference
   - Use appropriate quality for gallery images

3. **Firebase Operations**
   - Batch writes when possible
   - Use offline persistence
   - Paginate history results for large datasets

4. **App Performance**
   - Use Flutter's build modes correctly
   - Profile with DevTools
   - Monitor memory usage

---

## 🧪 Testing Checklist

- [ ] Firebase authentication works (anonymous login)
- [ ] Camera captures images correctly
- [ ] Gallery image selection works
- [ ] ML model classifies images with reasonable accuracy
- [ ] Results display correctly with species info
- [ ] History saves to Firestore
- [ ] Images upload to Firebase Storage
- [ ] Statistics calculate correctly
- [ ] Info screen displays all species
- [ ] App works offline (after model download)
- [ ] Permissions requested appropriately
- [ ] No crashes on rapid classification
- [ ] Release APK builds without errors

---

## 📄 License & Attribution

This project uses:
- Flutter (BSD License)
- TensorFlow Lite (Apache 2.0)
- Firebase (Google Terms)
- Various open-source packages (see pubspec.yaml)

---

## 🤝 Support & Contact

For issues or questions:
1. Check troubleshooting section above
2. Review Flutter documentation: https://flutter.dev/docs
3. Check Firebase docs: https://firebase.google.com/docs
4. Review TensorFlow Lite docs: https://www.tensorflow.org/lite

---

## ✨ Next Steps

1. **Complete Firebase Setup** ← START HERE
2. **Get TensorFlow Lite Model** (Teachable Machine or custom)
3. **Update firebase_options.dart**
4. **Place model files in lib/ml/**
5. **Run `flutter pub get`**
6. **Connect device/emulator**
7. **Run `flutter run`**
8. **Test classification on real images**

Good luck with AmphibiScan! 🐸
