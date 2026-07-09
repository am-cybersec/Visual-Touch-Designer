A browser-based creative tool that uses **real-time hand tracking** to control visual effects — no mouse, no touch, just your hands in front of the camera.

Built with MediaPipe Hands and vanilla JavaScript.

## 🎮 Live Demo

Open `hand_vj.html` in any browser — allow camera access and show your hands!

## ✨ Effects / Modes

| Mode | Description |
|---|---|
| **Particles** | Glowing particles burst from your fingertips |
| **Paint** | Draw on screen using your index finger |
| **Web** | Fingertips connect with glowing energy lines |
| **Ripple** | Ripple waves expand from each fingertip |
| **Explode** | Massive particle explosions from all fingers |

## 🖐️ How It Works

- Show your hand to the webcam
- Move your fingers to control visuals
- Switch effects using "Next Effect" button
- Adjust color, glow, particle count in real time

## 🛠️ Tech Stack

- HTML5 Canvas (dual canvas — overlay + effects)
- Vanilla JavaScript
- MediaPipe Hands (real-time hand landmark detection)
- CSS3

## 🎛️ Controls

| Control | Function |
|---|---|
| Start Camera | Enable webcam |
| Next Effect | Cycle through 5 visual modes |
| Cam Opacity | Show/hide webcam feed |
| Particle Count | Control particle density |
| Color (Hue) | Change effect color |
| Glow | Adjust glow intensity |

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/am-cybersec/Visual-Touch-Designer

# Open in browser
open hand_vj.html
```

> ⚠️ Requires camera access. Works best in Chrome or Edge.

## 📸 Screenshot

![Visual Touch Designer](screenshot.png)

## 💡 Project Context

Built as a creative AI + computer vision project demonstrating real-time hand tracking, canvas rendering, and gesture-based interaction — combining MediaPipe ML models with browser graphics APIs.

| Detail | Info |
|---|---|
| Type | Creative Tech / AI Vision |
| Course | Visual Computing / AI |
| Institution | COMSATS University Islamabad |