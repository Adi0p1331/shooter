# 🔫 AR Gesture Shooter

> A browser-based **Augmented Reality shooting game** powered by your webcam and hand gestures — no controllers, no clicks. Just your hand.

![AR Shooter Demo](https://img.shields.io/badge/Tech-MediaPipe%20%2B%20Three.js-00ffb4?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Browser%20(Chrome%2FEdge)-blue?style=for-the-badge)
![Input](https://img.shields.io/badge/Input-Webcam%20%2B%20Hand%20Gestures-orange?style=for-the-badge)

---

## 🎮 How to Play

### Step 1 — Open the Game
Open `index.html` in **Google Chrome** or **Microsoft Edge**.  
> ⚠️ Firefox is **not** supported (WebGL + MediaPipe compatibility).

### Step 2 — Allow Camera Access
When prompted, click **Allow** to grant webcam access.  
Your live camera feed becomes the **AR background** of the game.

### Step 3 — Click START GAME

### Step 4 — Use Hand Gestures to Play

---

## 🤌 Gesture Controls

| Gesture | What to Do | Effect |
|---|---|---|
| ☝️ **Pistol / Aim** | Extend your **index finger**, curl all others | Activates aiming — crosshair appears |
| 👇 **Shoot** | While aiming, **curl your thumb down** | Fires a shot at the crosshair position |
| 🤚 **Idle** | Open or relaxed hand | No action |

### Tips for Best Gesture Detection
- Keep your hand **well-lit** and clearly visible to the camera
- Hold your hand **at least 30cm from the camera** for best tracking
- Make gestures **deliberately** — slow, clean movements work best
- Face your **palm slightly toward the camera** when aiming

---

## 🎯 Game Rules

1. **4 Flying Discs** are always on screen, flying in from the edges toward the center
2. **Aim** your index finger at a disc — the crosshair automatically **snaps magnetically** to nearby targets
3. **Shoot** by curling your thumb down — the trigger fires on the **downward snap** (not hold)
4. **Hit a disc** → it shatters into fragments and a new disc immediately spawns
5. **Miss** → you lose 1 ammo and hear a different sound
6. **Ammo** — you have **8 shots** before auto-reload (1.8 second reload delay)
7. **Build combos** — hit 3+ discs in a row for a **score multiplier**!

---

## ⚡ Features

- 🧲 **Magnetic Aim Assist** — crosshair smoothly attracts toward nearest disc
- 🔴 **Laser Sight** — a red beam traces from your fingertip in the aim direction
- 💥 **Shatter Physics** — discs explode into 8 spinning 3D shards with gravity
- 🔊 **Synthesized Sounds** — shoot, hit, and miss have distinct Web Audio API sounds
- 📝 **Floating VFX Text** — "HIT!" and "MISS" pop up at the impact point
- 🔢 **Combo Multiplier** — chain hits to multiply your score
- 🔋 **Ammo Bar** — 8-pip visual indicator with auto-reload

---

## 🏆 Scoring

| Action | Points |
|---|---|
| Hit a disc | 100 pts |
| Combo x3 | 300 pts per hit |
| Combo x4 | 400 pts per hit |
| Combo xN | N × 100 pts |
| Miss | 0 pts |

> Combo resets if you don't hit within **3 seconds** of your last hit.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| [MediaPipe Hands](https://mediapipe.dev/) | Real-time 21-point hand landmark detection |
| [Three.js](https://threejs.org/) | 3D rendering of disc enemies and shard particles |
| Web Audio API | Procedural synthesized sound effects |
| HTML5 Canvas 2D | Crosshair, laser line, and VFX text overlay |
| WebRTC (getUserMedia) | Webcam feed as AR background |

---

## 🚀 Running Locally

No server needed — it's a **pure frontend** single file:

```bash
# Just open the file directly in Chrome/Edge
start index.html
```

Or serve it locally (optional, for stricter browser environments):

```bash
npx serve .
# Then open http://localhost:3000
```

---

## ⌨️ Keyboard Shortcut

| Key | Action |
|---|---|
| `Space` | Fire a shot (fallback if no camera/hand detected) |

---

## 📋 Requirements

- ✅ Google Chrome or Microsoft Edge (latest)
- ✅ Webcam / front-facing camera
- ✅ Good lighting for hand detection
- ✅ Internet connection (CDN libraries load on first open)

---

## 📁 Project Structure

```
SHOOT/
└── index.html    ← Everything. Single file. Zero dependencies to install.
```

---

*Built with ❤️ using MediaPipe + Three.js + pure JavaScript*
