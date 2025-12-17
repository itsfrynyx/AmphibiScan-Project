# AmphibiScan - Testing Guide

## Overview
This guide covers manual testing procedures and automated test setup for AmphibiScan.

---

## 🧪 Testing Checklist

### 1. Setup & Initialization ✅

- [ ] **Firebase Initialization**
  - App starts without crashes
  - Anonymous authentication works
  - User ID is assigned
  - Firestore connection established

- [ ] **ML Model Loading**
  - Model loads from assets
  - Labels file reads correctly
  - No errors during initialization
  - Model ready for inference within 2 seconds

- [ ] **Permissions**
  - Camera permission request appears
  - Storage permission request appears
  - Permissions can be granted
  - App functions after granting permissions

### 2. Camera Screen Testing 📷

- [ ] **Camera Preview**
  - Camera preview displays correctly
  - Preview is responsive
  - Preview rotates with device
  - No camera freezing or lag

- [ ] **Image Capture**
  - Capture button responds to tap
  - Image captured successfully
  - No distortion in captured image
  - Appropriate file size (~1-3 MB)

- [ ] **Gallery Selection**
  - Gallery picker opens
  - Can select images from gallery
  - Works with various image formats (JPG, PNG)
  - Selected image displays correctly

- [ ] **Classification**
  - Inference completes within 500ms
  - Results show predicted species
  - Confidence score displays (0-100%)
  - Can classify multiple images sequentially

### 3. Result Screen Testing 📊

- [ ] **Display Elements**
  - Captured image displays clearly
  - Predicted species name visible
  - Scientific name shows
  - Confidence score displayed
  - Species information panel loads

- [ ] **Species Information**
  - Description displays correctly
  - Habitat information accurate
  - Conservation status shown
  - Fun facts display
  - All text wraps properly

- [ ] **Navigation**
  - "Back" button returns to camera
  - "Scan Again" resets and returns to camera
  - No loss of previous scan data

- [ ] **Firebase Integration**
  - Image uploads to Storage
  - Result saves to Firestore
  - Appropriate error messages on failure
  - Handles network errors gracefully

### 4. History Screen Testing 📈

- [ ] **Statistics Display**
  - Total scans count accurate
  - Most detected species correct
  - Average confidence calculated
  - Statistics update after new scan

- [ ] **Scan List**
  - Scans appear in reverse chronological order
  - Each scan shows label and confidence
  - Timestamp displays correctly
  - Scientific names show for known species

- [ ] **Time Formatting**
  - Today's scans show time only
  - Yesterday's scans labeled correctly
  - Older scans show full date
  - Format matches locale

- [ ] **Refresh Functionality**
  - Pull-to-refresh works
  - Refresh button updates data
  - Loading indicator appears during refresh
  - No data duplication

- [ ] **Empty State**
  - Appropriate message when no scans
  - Icon displays for empty history
  - Message is helpful and clear

### 5. Info Screen Testing 📚

- [ ] **Species List Display**
  - All 10 species visible
  - Correct alphabetical or logical order
  - Species cards formatted consistently
  - Expandable/collapsible functionality

- [ ] **Species Information**
  - Common name displays
  - Scientific name displays correctly
  - Description is readable
  - All information sections present:
    - Habitat
    - Conservation status
    - Fun facts

- [ ] **Educational Content**
  - Amphibian facts section loads
  - Facts display correctly
  - Conservation section informative
  - Text formatting readable

- [ ] **Navigation**
  - Can expand multiple species
  - Can collapse expanded species
  - Smooth animations
  - No information loss

### 6. UI/UX Testing 🎨

- [ ] **Design & Appearance**
  - Nature-inspired color scheme applied
  - Green primary color (#2E7D32)
  - Yellow accent color (#FFB300)
  - Consistent spacing and padding
  - Proper use of shadows and elevation

- [ ] **Typography**
  - Font size appropriate for readability
  - Font weights consistent
  - Line spacing adequate
  - Scientific names styled distinctly

- [ ] **Responsiveness**
  - Layout works on different screen sizes
  - Elements don't overflow
  - Buttons appropriately sized
  - Text doesn't get cut off

- [ ] **Bottom Navigation**
  - Tab icons display correctly
  - Active tab highlighted
  - Inactive tabs visible but dimmed
  - Navigation smooth between tabs

### 7. Performance Testing ⚡

- [ ] **App Performance**
  - App starts in < 3 seconds
  - No freezing during classification
  - Smooth scrolling in history
  - No memory leaks on extended use

- [ ] **ML Inference**
  - Classification completes in 200-500ms
  - Consistent inference time
  - No timeout errors
  - Handles edge cases (blank images, etc.)

- [ ] **Firebase Operations**
  - Image uploads complete in < 5 seconds
  - Firestore writes within 1-2 seconds
  - History loads within 3 seconds
  - No stalling on poor network

- [ ] **Battery Usage**
  - App doesn't drain battery excessively
  - Camera usage reasonable
  - No background processes consuming power
  - Inference GPU efficient

### 8. Error Handling 🛡️

- [ ] **Network Errors**
  - Graceful handling of offline state
  - Appropriate error messages
  - Retry functionality available
  - Cache used when possible

- [ ] **Camera Errors**
  - Permission denial handled gracefully
  - Camera unavailable message clear
  - Recovery options provided
  - No app crash

- [ ] **ML Errors**
  - Invalid image handled
  - Model loading failure message
  - Corruption detected
  - Clear error messages

- [ ] **Firebase Errors**
  - Authentication failure handled
  - Storage upload failures show message
  - Firestore errors logged
  - User notified appropriately

### 9. Data Persistence 💾

- [ ] **Firestore Data**
  - Scans persist after app close
  - Data correct after reopening
  - Timestamp preserved
  - Image URL accessible

- [ ] **Local Caching**
  - App functions offline briefly
  - Data syncs when reconnected
  - No duplication
  - Version conflicts resolved

### 10. Security Testing 🔒

- [ ] **Authentication**
  - Anonymous login works
  - User isolation verified
  - Cannot access other user's data
  - Session persists properly

- [ ] **Firebase Security Rules**
  - Firestore rules enforced
  - Storage rules enforced
  - Unauthorized access denied
  - User data protected

- [ ] **Permissions**
  - Only necessary permissions requested
  - Permissions verified
  - Data accessed appropriately
  - No overprivileging

---

## 🤖 Automated Testing (Setup)

### Unit Tests
```bash
# Create test file: test/services/classifier_test.dart
flutter test test/services/classifier_test.dart

# Run all unit tests
flutter test
```

### Example Unit Test
```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:amphibiscan/services/classifier.dart';

void main() {
  group('Classifier', () {
    late Classifier classifier;

    setUp(() {
      classifier = Classifier();
    });

    test('Classifier initializes correctly', () async {
      expect(classifier.isInitialized, false);
      await classifier.initialize();
      expect(classifier.isInitialized, true);
    });

    test('Labels loaded correctly', () async {
      await classifier.initialize();
      final labels = classifier.getLabels();
      expect(labels.length, 10);
      expect(labels.contains('Axolotl'), true);
    });
  });
}
```

### Integration Tests
```bash
# Create test file: integration_test/app_test.dart
flutter drive \
  --target=integration_test/app_test.dart \
  --profile
```

### Example Integration Test
```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:amphibiscan/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  group('AmphibiScan Integration Tests', () {
    testWidgets('App launches and displays home screen',
        (WidgetTester tester) async {
      app.main();
      await tester.pumpAndSettle();
      
      expect(find.text('Scan'), findsOneWidget);
      expect(find.text('History'), findsOneWidget);
      expect(find.text('Info'), findsOneWidget);
    });
  });
}
```

---

## 🧪 Manual Test Scenarios

### Scenario 1: First-Time User
1. Install app
2. Grant permissions when prompted
3. Navigate to each tab
4. Capture a test image
5. Verify classification works
6. Check history shows scan
7. Explore info section

**Expected Result:** All features work smoothly, no crashes

### Scenario 2: Multiple Classifications
1. Classify 5 different images
2. Check history shows all 5
3. Verify statistics updated
4. Close app and reopen
5. Verify history persisted

**Expected Result:** All scans saved and accessible

### Scenario 3: Network Failure
1. Enable airplane mode
2. Try to capture image
3. Observe offline behavior
4. Disable airplane mode
5. Retry classification

**Expected Result:** Graceful handling, eventual sync

### Scenario 4: Long Session
1. Use app continuously for 30 minutes
2. Switch between tabs frequently
3. Classify many images rapidly
4. Monitor for crashes or memory issues
5. Check battery drain

**Expected Result:** Stable, no crashes, reasonable battery usage

### Scenario 5: Permission Changes
1. Revoke camera permission
2. Try to use camera
3. Verify error handling
4. Grant permission again
5. Verify functionality restored

**Expected Result:** Proper permission handling and recovery

---

## 📱 Device Testing Matrix

| Device | OS Version | Result | Notes |
|--------|-----------|--------|-------|
| Pixel 5 | Android 13+ | ✓ | Reference device |
| Samsung A51 | Android 12 | ? | Test on mid-range |
| Emulator | Android 11 | ? | Development testing |
| Emulator | Android 8.0 | ? | Min SDK testing |
| Budget Phone | Android 9 | ? | Performance check |

---

## 🐛 Known Issues & Workarounds

### Issue: Model not found on first run
**Workaround:**
```bash
flutter clean
flutter pub get
flutter run
```

### Issue: Camera crashes on emulator
**Workaround:** Use physical device or emulator with camera support

### Issue: Slow inference on low-end devices
**Workaround:** Use quantized/pruned model variant

---

## 📊 Test Report Template

```markdown
# AmphibiScan Test Report

**Date:** [Date]
**Tester:** [Name]
**Device:** [Device Model]
**OS Version:** [Android Version]
**App Version:** [Version]

## Summary
- Total Tests: __
- Passed: __ ✓
- Failed: __ ✗
- Skipped: __

## Issues Found
1. [Issue 1]
   - Severity: [Low/Medium/High]
   - Steps to Reproduce: [Steps]
   - Expected: [Expected Behavior]
   - Actual: [Actual Behavior]

## Recommendations
- [Recommendation 1]
- [Recommendation 2]

## Sign-off
- [ ] Ready for Production
- [ ] Needs Fixes
- [ ] Needs Re-testing
```

---

## ✅ Pre-Release Checklist

- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] Manual testing complete
- [ ] No critical bugs
- [ ] Performance acceptable
- [ ] Security review complete
- [ ] Firebase rules verified
- [ ] App icons correct
- [ ] Version number updated
- [ ] Release notes prepared
- [ ] Privacy policy updated
- [ ] Tested on min SDK (21)
- [ ] Tested on latest SDK (34+)

---

## 📈 Metrics to Track

| Metric | Target | Actual |
|--------|--------|--------|
| Crash Rate | < 0.1% | __ |
| Inference Accuracy | > 85% | __ |
| Average Session Duration | > 2 min | __ |
| Feature Completion | 100% | __ |

---

## 🚀 Next Steps

1. Set up CI/CD pipeline for automated testing
2. Create performance baseline
3. Establish bug severity guidelines
4. Schedule regular testing cycles
5. Collect user feedback

---

For more information, see [SETUP_GUIDE.md](./SETUP_GUIDE.md) and [README.md](./README.md)
