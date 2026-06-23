# Doctor Strange - Sling Ring Engine

An interactive browser-based hand-tracking experience inspired by Doctor Strange's mystical abilities. Using MediaPipe Hands, real-time webcam tracking, particle systems, and canvas rendering, users can cast magical effects through hand gestures.

# Features

### 🛡 Mystic Shield

Open your palm to summon an animated magical shield featuring:

* Sacred geometry patterns
* Rotating runes
* Multiple energy rings
* Dynamic pulse effects
* Glowing magical core

### 🌀 Sling Ring Portal

Bring two index fingers close together to create:

* Expanding portal effect
* Rotating dimensional rings
* Animated portal sparks
* Energy distortion visuals

### ☄ Energy Trail

Point with a single index finger to draw:

* Smooth magical trails
* Multi-layer glow effects
* Dynamic fading animation
* Catmull-Rom spline smoothing

### 🌫 Mystic Smoke

Hold an open flat hand to generate:

* Cyan magical smoke
* Floating particle effects
* Palm-wide emission system
* Soft additive blending

### ⚡Eldritch Sparks

Make a fist to release:

* Explosive spark bursts
* Physics-based particles
* Gravity simulation
* Glowing spark trails

# Immersive background featuring:

* 3D-style moving stars
* Depth simulation
* Infinite cosmic environment

# 🎮 Gesture Controls

| Gesture | Effect | Description |
|----------|----------|-------------|
| ☝️ Index Finger Only | ☄ Energy Trail | Draw smooth glowing mystical trails by moving your index finger. |
| ✋ Open Palm | 🛡 Mystic Shield | Summon a rotating magical shield with runes and sacred geometry. |
| 🖐️ Flat Open Hand | 🌫 Mystic Smoke | Generate magical smoke particles from your palm and fingertips. |
| ✊ Closed Fist | ⚡ Eldritch Sparks | Release a burst of glowing sparks with realistic physics. |
| 👆👆 Two Index Fingers Together | 🌀 Sling Ring Portal | Create an expanding dimensional portal between both hands. |
| ✋ Any Hand Detected | 🔹 Hand Skeleton Overlay | Display real-time hand landmarks and tracking points. |
🛠 Technologies Used
HTML5
CSS3
Vanilla JavaScript
Canvas API
MediaPipe Hands
MediaPipe Camera Utils
WebRTC Camera Access
🚀 Getting Started
1. Clone Repository
git clone https://github.com/yourusername/mystic-arts-engine.git
cd mystic-arts-engine
2. Run Locally

Because MediaPipe and camera APIs require a secure context, serve the file using a local web server.

Python:

python -m http.server 8000

Then open:

http://localhost:8000
3. Allow Camera Access

Click:

⟐ AWAKEN ⟐

Grant webcam permission when prompted.

📁 Project Structure
project/
│
├── drstrange.html
└── README.md
⚙ How It Works
Hand Tracking

MediaPipe Hands detects up to two hands simultaneously and provides:

21 landmark points per hand
Real-time tracking
Gesture recognition
Gesture Detection

The system analyzes:

Finger extension states
Palm orientation
Distance between hands
Finger combinations

to trigger different magical effects.

Rendering Pipeline
Webcam
   ↓
MediaPipe Hands
   ↓
Gesture Detection
   ↓
Particle Systems
   ↓
Canvas Rendering
   ↓
Visual Effects
🎨 Visual Effects System

The engine combines multiple particle systems:

Trail particles
Smoke particles
Portal sparks
Energy sparks
Shield geometry

using additive blending and layered rendering for cinematic magical visuals.

🔮 Future Improvements
Voice spell activation
Gesture customization
Multiple shield styles
Reality distortion shaders
WebGL acceleration
Multiplayer spell battles
Sound effects and ambient music
Mobile optimization
📸 Demo Ideas

Try recording:

Spell casting videos
Virtual cosplay effects
Interactive presentations
AR-inspired magical experiences
⚠ Browser Requirements

Recommended:

Google Chrome
Microsoft Edge

Requirements:

Webcam access
JavaScript enabled
Hardware acceleration enabled
📄 License

MIT License

🙏 Credits

Inspired by Marvel's Doctor Strange universe.

Built with:

MediaPipe Hands
HTML5 Canvas
JavaScript Particle Systems

"We never lose our demons. We only learn to live above them." — Doctor Strange
