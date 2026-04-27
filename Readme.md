# 🖐️ Gesture-Based Volume Control (Computer Vision)

A real-time computer vision project that allows users to control system volume using hand gestures via a webcam.

---

## 🚀 Features

* 🎥 Real-time hand tracking using webcam
* ✋ Detects hand landmarks (21 key points)
* 🔊 Controls system volume using finger distance
* ⚡ Lightweight and fast (no heavy model training required)
* 🍎 macOS compatible (uses AppleScript for volume control)

---

## 🧠 How It Works

1. Capture video frames using OpenCV
2. Detect hand landmarks using MediaPipe
3. Track thumb and index finger positions
4. Calculate distance between fingers
5. Map distance to system volume
6. Update volume dynamically

---

## 🛠️ Tech Stack

* Python
* OpenCV
* MediaPipe
* NumPy
* AppleScript (for macOS volume control)

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/gesture-volume-control.git
cd gesture-volume-control
```

### 2. Create virtual environment

```bash
python3 -m venv cv_env
source cv_env/bin/activate
```

### 3. Install dependencies

```bash
pip install mediapipe==0.10.9 opencv-python numpy
```

---

## ▶️ Run the Project

```bash
python volume_control.py
```

---

## ⚠️ Important Notes

* On macOS, allow camera access:

  * System Settings → Privacy & Security → Camera
* Make sure no other app (Zoom, Meet, etc.) is using the camera
* Good lighting improves detection accuracy

---

## 📸 Demo

*(Add screenshots or GIF here)*

---


## 💡 Learnings

* Real-time CV system design
* Debugging OS-level issues (camera permissions)
* Working with pre-trained models (MediaPipe)
* Performance optimization for live applications

---
