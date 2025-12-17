# AmphibiScan - TensorFlow Lite Model Training Guide

## Overview
This guide explains how to train or obtain a TensorFlow Lite model for the 10 amphibian species classifier.

---

## 🎯 Option 1: Using Google Teachable Machine (EASIEST - RECOMMENDED)

### Step 1: Access Teachable Machine
1. Visit: https://teachablemachine.withgoogle.com/
2. Click "Get Started"
3. Select "Image Project"
4. Choose "Standard Image Model"

### Step 2: Create Classes
Create 10 different classes with these names:
1. Axolotl
2. Red-eyed Tree Frog
3. Purple Frog
4. Glass Frog
5. Tiger Salamander
6. Panamanian Golden Frog
7. Chinese Giant Salamander
8. Cane Toad
9. Fire Salamander
10. Blue Poison Dart Frog

### Step 3: Collect Training Images
For each class:
- Upload 20-50 images (minimum)
- Use diverse angles and lighting
- Include different life stages if possible
- Ensure images are clear and focused

**Image sources:**
- Google Images (filtered for reuse rights)
- iNaturalist (https://www.inaturalist.org/)
- Wikimedia Commons
- Scientific paper images (with permission)
- Your own photographs

### Step 4: Train Model
1. Click "Train Model"
2. Wait for training to complete (2-10 minutes)
3. Review accuracy metrics

### Step 5: Export Model
1. Click "Export Model"
2. Choose "TensorFlow Lite"
3. Select "Download" (model.zip will download)

### Step 6: Extract Files
1. Unzip the downloaded file
2. Locate:
   - `converted_model.tflite` (approximately 4-8 MB)
   - `labels.txt`

### Step 7: Add to Project
1. Rename `converted_model.tflite` to `amphibian_model.tflite`
2. Place files in: `lib/ml/`
3. Verify labels match our 10 species

---

## 🔧 Option 2: Using TensorFlow/PyTorch (ADVANCED)

### Prerequisites
```bash
pip install tensorflow tf-keras
pip install tensorflow-lite-converter
pip install pillow numpy
```

### A. Prepare Dataset Structure
```
amphibian_dataset/
├── Axolotl/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
├── Red-eyed Tree Frog/
│   ├── image1.jpg
│   └── ...
└── ... (other species)
```

### B. Training Script Example (Python)
```python
import tensorflow as tf
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.applications import MobileNetV2
from tensorflow.keras.layers import Dense, GlobalAveragePooling2D
from tensorflow.keras.models import Model
import os

# Dataset path
dataset_path = 'amphibian_dataset'

# Image preprocessing
train_datagen = ImageDataGenerator(
    rescale=1./255,
    rotation_range=20,
    width_shift_range=0.2,
    height_shift_range=0.2,
    shear_range=0.2,
    zoom_range=0.2,
    horizontal_flip=True,
    fill_mode='nearest'
)

train_generator = train_datagen.flow_from_directory(
    dataset_path,
    target_size=(224, 224),
    batch_size=32,
    class_mode='categorical'
)

# Load pre-trained MobileNetV2
base_model = MobileNetV2(
    input_shape=(224, 224, 3),
    include_top=False,
    weights='imagenet'
)
base_model.trainable = False

# Add custom layers
inputs = tf.keras.Input(shape=(224, 224, 3))
x = base_model(inputs, training=False)
x = GlobalAveragePooling2D()(x)
x = Dense(256, activation='relu')(x)
outputs = Dense(10, activation='softmax')(x)

model = Model(inputs, outputs)

# Compile
model.compile(
    optimizer=tf.keras.optimizers.Adam(learning_rate=0.001),
    loss='categorical_crossentropy',
    metrics=['accuracy']
)

# Train
history = model.fit(
    train_generator,
    epochs=50,
    steps_per_epoch=len(train_generator)
)

# Save model
model.save('amphibian_model_keras.h5')
```

### C. Convert to TFLite
```python
import tensorflow as tf

# Convert Keras model to TFLite
converter = tf.lite.TFLiteConverter.from_saved_model('amphibian_model_saved')
converter.optimizations = [tf.lite.Optimize.DEFAULT]
converter.target_spec.supported_ops = [
    tf.lite.OpsSet.TFLITE_BUILTINS,
    tf.lite.OpsSet.SELECT_TF_OPS
]
converter.inference_input_type = tf.uint8
converter.inference_output_type = tf.uint8

tflite_model = converter.convert()

# Save TFLite model
with open('amphibian_model.tflite', 'wb') as f:
    f.write(tflite_model)
```

---

## 📋 Labels File Format

Create `labels.txt` with one label per line, in this exact order:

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

**Important:** The order must match the order of classes in your model's output layer.

---

## ✅ Model Requirements

### Size & Performance
- Model file: ~4-8 MB (MobileNetV2-based)
- Inference time: ~200-500ms (on mid-range Android)
- Input: 224×224 RGB image
- Output: 10 class probabilities

### Quality Metrics
- Target accuracy: ≥ 80% on test set
- Precision per class: ≥ 75%
- F1 score: ≥ 0.75

### Optimization
- Quantized model (recommended): reduces size by ~4x
- Pruned model: removes unnecessary weights
- Knowledge distillation: transfer learning

---

## 🚀 Deployment Checklist

- [ ] Model file: `lib/ml/amphibian_model.tflite` exists
- [ ] Labels file: `lib/ml/labels.txt` exists
- [ ] Labels in correct order
- [ ] Model accuracy tested
- [ ] File size under 20 MB
- [ ] pubspec.yaml includes `lib/ml/` in assets
- [ ] `flutter pub get` runs without errors
- [ ] Model loads without errors in app

---

## 🔍 Testing the Model Locally

### Using TensorFlow Lite Model Maker
```bash
tflite_support -m amphibian_model.tflite -i test_image.jpg
```

### Using Python Script
```python
import tensorflow as tf
import numpy as np
from PIL import Image

# Load model
interpreter = tf.lite.Interpreter(model_path="amphibian_model.tflite")
interpreter.allocate_tensors()

# Load image
img = Image.open("test_image.jpg").resize((224, 224))
input_data = np.array(img, dtype=np.float32) / 255.0

# Inference
input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()

interpreter.set_tensor(input_details[0]['index'], input_data[np.newaxis, ...])
interpreter.invoke()

output = interpreter.get_tensor(output_details[0]['index'])
prediction = np.argmax(output)
confidence = output[0][prediction]

print(f"Predicted class: {prediction}")
print(f"Confidence: {confidence}")
```

---

## 📊 Performance Benchmarks

Expected performance on different devices:

| Device | Model Size | Inference Time | Accuracy |
|--------|-----------|----------------|----------|
| Pixel 6 | 6 MB | 150ms | ≥90% |
| Mid-range (SD 730G) | 6 MB | 250ms | ≥85% |
| Budget (<$200) | 6 MB | 400ms | ≥80% |
| Emulator | 6 MB | 800-1200ms | ≥85% |

---

## ⚠️ Troubleshooting Model Issues

### Issue: Model too large
**Solution:** Enable quantization or use a smaller base model (MobileNetV2 Lite)

### Issue: Low accuracy
**Solution:** 
- Collect more training images (target: 50+ per class)
- Use data augmentation
- Train for more epochs
- Adjust learning rate

### Issue: Inference too slow
**Solution:**
- Use quantized model
- Reduce input size (if possible)
- Use GPU delegate (Android GPU support)

### Issue: Model not loading in app
**Solution:**
- Check file path: `lib/ml/amphibian_model.tflite`
- Verify pubspec.yaml includes assets
- Rebuild: `flutter clean && flutter pub get`

---

## 📚 Additional Resources

- TensorFlow Lite Guide: https://www.tensorflow.org/lite/guide
- Teachable Machine: https://teachablemachine.withgoogle.com/
- MobileNet Documentation: https://github.com/tensorflow/models/tree/master/research/slim/nets/mobilenet
- TF Lite Conversion: https://www.tensorflow.org/lite/convert
- Model Optimization: https://www.tensorflow.org/lite/performance/optimization

---

## Next Steps

1. **Prepare dataset** - Collect or download training images
2. **Train model** - Use Teachable Machine or custom Python script
3. **Export to TFLite** - Download converted model
4. **Test locally** - Verify accuracy and performance
5. **Integrate into app** - Place in `lib/ml/` directory
6. **Deploy** - Build APK and test on device

Happy training! 🐸🤖
