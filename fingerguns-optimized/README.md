# 🎮 FingerGuns

**Computer-vision-powered FPS control** 

---

## 🚀 Quick Setup

### Prerequisites
- **Python 3.8+** (Python 3.12 recommended)
- **macOS** (10.15+)
- **Webcam**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/LouisY06/fingerguns.git
   cd fingerguns
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run FingerGuns**
   ```bash
   cd backend
   python leaning_control_system.py
   ```

That's it! 🎉

---

## 🎮 How to Use

1. **Launch the program** - A camera window will open showing your webcam feed
2. **Click on the camera window** (important for keyboard input to work!)
3. **Press `G`** to toggle gesture controls ON/OFF
4. **Start playing** your favorite FPS game!

### Controls

**Right Hand (Gun Gesture):**
- 👉 Index finger extended, other fingers curled = Aim mode active
- 👆 Move index finger = Control cursor/aim
- 👍 Thumb up = Ready
- 👎 Thumb down = Shoot

**Head Movement (WASD):**
- 🔺 Head forward = Move forward (W)
- 🔻 Head backward = Move backward (S)
- ◀️ Lean left = Strafe left (A)
- ▶️ Lean right = Strafe right (D)

**Left Hand Gestures:**
- ☝️ Index finger only = Jump (Space)
- 🤘 Pinky + Index + Thumb = Knife (Q)
- 👌 Pinky + Thumb = Interact (E)

**Keyboard Shortcuts:**
- `G` = Toggle controls ON/OFF
- `+`/`-` = Adjust mouse sensitivity
- `ESC` = Quit

---

## 🛠️ Building the App (macOS)

To create a standalone `.app` bundle:

```bash
cd backend
./build_app.sh
```

The app will be created in `backend/dist/FingerGuns.app`

---

## ⚙️ How It Works

FingerGuns uses a unique dual-threaded architecture:

- **Computer Vision Thread (30 FPS)**: MediaPipe processes hand and head tracking
- **Cursor Control Thread (120 Hz)**: High-frequency interpolation for smooth cursor movement

This architecture reduces latency to **8-10ms** and provides fluid, responsive control by continuously interpolating micro-movements between CV frames.

We use the macOS **Quartz** library to generate low-level mouse input, bypassing synthetic input filters that most FPS games use to block simulated controls.

The interpolation uses a **fractional drain model** (α=0.15), where each cursor update applies 15% of the remaining delta, creating exponentially smoothed motion.

---

## 🎯 Tips for Best Performance

- Position webcam at eye level
- Ensure good, even lighting
- Keep hands fully visible within camera frame
- Make clear, distinct gestures
- Calibrate sensitivity with `+`/`-` keys to match your preference
- For best results, use a 1080p webcam

---


## 🐛 Troubleshooting

**Controls not responding?**
→ Make sure to click on the camera window first!

**Camera not working?**
→ Grant camera permission in System Settings → Privacy & Security → Camera

**Laggy performance?**
→ Close other applications using the camera, ensure good lighting

**"Damaged app" error (macOS)?**
→ Run: `xattr -cr /Applications/FingerGuns.app`

---

**Enjoy gaming with FingerGuns!** 🎮👋
