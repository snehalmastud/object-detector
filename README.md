# 👁 ObjectEye — Real-Time Object Detector

A browser-based real-time object detection app using TensorFlow.js and the COCO-SSD model. No server required!

## 🚀 Features
- Live camera feed with object detection
- Detects 80+ object categories (person, car, phone, chair, etc.)
- Shows bounding boxes with confidence scores
- FPS counter, object count, average confidence stats
- Front/back camera toggle (mobile support)
- Fully offline after initial model load

## 📂 Files
```
object-detector/
└── index.html   ← Single file app, open this in browser
```

## ▶️ How to Run

### Option 1 — Direct Open
Just double-click `index.html` in your file manager.

### Option 2 — Local Server (recommended for camera permissions)
```bash
# Python 3
cd object-detector
python -m http.server 8000
# Open: http://localhost:8000
```

## 📱 Mobile
Works on Android and iPhone — tap "Start Camera" and it uses the rear camera by default. Use "Switch Camera" to toggle front.

## 🧠 How It Works
Uses **COCO-SSD** (Common Objects in Context — Single Shot MultiBox Detector) loaded via TensorFlow.js CDN. The model runs entirely in your browser — no data is sent to any server.

## ⚠️ Requirements
- Modern browser (Chrome, Firefox, Edge, Safari)
- Camera permission must be granted
- Internet connection needed on first load (to download TF.js + model ~8MB)
