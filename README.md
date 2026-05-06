<p align="center">
  <img src="images/solar_system.png" alt="3D Solar System Banner" width="800"/>
</p>

<h1 align="center">🌌 3D Solar System Simulator 🪐</h1>

<p align="center">
  <em>An immersive, real-time 3D simulation of our entire Solar System — built with Three.js & WebGL</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Three.js-v0.160-black?style=for-the-badge&logo=three.js&logoColor=white" alt="Three.js"/>
  <img src="https://img.shields.io/badge/Vite-v4.5-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/WebGL-2.0-990000?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License"/>
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-demo">Demo</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-planets">Planets</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-contributing">Contributing</a>
</p>

---

## 🚀 What is This?

Ever wanted to **fly through the cosmos** from your browser? This project renders a **photorealistic 3D Solar System** with accurate planetary textures, orbital mechanics, atmospheric effects, and post-processing magic — all running at 60fps in your web browser!

Navigate between planets, zoom into Jupiter's moons, watch Saturn's rings shimmer, and explore the beauty of our cosmic neighborhood. No telescope required. 🔭

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🌍 **8 Planets + Pluto** | All major planets rendered with high-res texture maps |
| 🌑 **Moons** | Earth's Moon, Jupiter's Galilean moons (Io, Europa, Ganymede, Callisto) |
| ☀️ **Realistic Sun** | Glowing sun with bloom post-processing and lens flare effects |
| 💫 **Orbital Mechanics** | Planets orbit the Sun with proportional speeds and distances |
| 🪐 **Saturn & Uranus Rings** | Transparent ring textures with proper rendering |
| 🌌 **Space Skybox** | Immersive cube-mapped space background |
| 🎮 **Orbit Controls** | Fly around with mouse — rotate, zoom, and pan freely |
| 🔆 **Post-Processing** | Unreal Bloom, Outline Pass, and ACES Filmic tone mapping |
| 📊 **dat.GUI Controls** | Real-time parameter tweaking via GUI panel |
| 🖱️ **Planet Info** | Click on any planet to see details about it |
| 🌫️ **Atmospheric Effects** | Earth and Venus feature atmospheric glow layers |
| 🗺️ **Bump Mapping** | Mercury, Earth's Moon, and Mars have 3D surface detail |

---

## 🎬 Demo

<p align="center">
  <img src="images/earthnew.png" alt="Earth" width="250"/>
  <img src="images/mars.png" alt="Mars" width="250"/>
  <img src="images/mercury.png" alt="Mercury" width="250"/>
</p>

<p align="center"><em>🌏 Earth with atmosphere • 🔴 Mars with bump mapping • ☿ Mercury surface detail</em></p>

---

## ⚡ Quick Start

```bash
# 1. Clone this repository
git clone https://github.com/01alisha/3D-solar-system.git

# 2. Navigate into the project
cd 3D-solar-system

# 3. Install dependencies
npm install

# 4. Launch the dev server
npm run dev

# 5. Open your browser and enjoy the cosmos! 🌌
# → http://localhost:5173
```

> **💡 Tip:** Use your mouse to orbit around. Scroll to zoom. Click on planets to learn about them!

---

## 🪐 Planets

```
                          ☀️
                         SUN
                          |
          ☿ Mercury ------+
          ♀ Venus ---------+
          🌍 Earth ----------+--- 🌑 Moon
          🔴 Mars ------------+
          🟤 Jupiter ----------+--- Io, Europa, Ganymede, Callisto
          🪐 Saturn -----------+--- Ring System
          🔵 Uranus -----------+--- Ring System
          💙 Neptune ----------+
          ⚪ Pluto ------------+
```

### Planet Texture Maps Used

| Planet | Texture | Bump Map | Atmosphere | Extras |
|--------|---------|----------|------------|--------|
| Mercury | ✅ | ✅ | ❌ | — |
| Venus | ✅ | ✅ | ✅ | Cloud layer |
| Earth | ✅ Day + Night | ❌ | ✅ | Moon with bump map |
| Mars | ✅ | ✅ | ❌ | — |
| Jupiter | ✅ | ❌ | ❌ | 4 Galilean moons |
| Saturn | ✅ | ❌ | ❌ | Ring system |
| Uranus | ✅ | ❌ | ❌ | Ring system |
| Neptune | ✅ | ❌ | ❌ | — |
| Pluto | ✅ | ❌ | ❌ | — |

---

## 🛠️ Tech Stack

```
┌─────────────────────────────────────────────┐
│              3D Solar System                │
├─────────────────────────────────────────────┤
│  🎨 Rendering     │  Three.js (r160)        │
│  📦 Bundler       │  Vite 4.5               │
│  🎮 Controls      │  OrbitControls          │
│  ✨ Post-FX       │  EffectComposer         │
│  🔆 Bloom         │  UnrealBloomPass        │
│  📝 GUI           │  dat.GUI                │
│  🖼️ Textures      │  High-res JPG/PNG maps  │
│  💡 Lighting      │  PointLight + Ambient   │
│  🎬 Tone Mapping  │  ACES Filmic            │
└─────────────────────────────────────────────┘
```

---

## 📂 Project Structure

```
3D-Solar-System/
├── 📄 index.html          # Entry point
├── 📄 package.json        # Dependencies & scripts
├── 📄 vite.config.js      # Vite configuration
├── 📁 src/
│   ├── 📄 index.html      # Main HTML template
│   ├── 📄 script.js       # 🌟 Core simulation logic (26KB)
│   ├── 📄 style.css       # Styling
│   ├── 📁 images/         # 36 high-res texture maps
│   │   ├── sun.jpg         # ☀️ Solar surface
│   │   ├── earth_daymap.jpg    # 🌍 Earth daytime
│   │   ├── earth_nightmap.jpg  # 🌃 City lights at night
│   │   ├── saturn_ring.png     # 🪐 Ring transparency
│   │   └── ... (30+ more textures)
│   └── 📁 asteroids/      # Asteroid belt models
├── 📁 images/              # Screenshots & demos
└── 📄 .gitignore
```

---

## 🎮 Controls

| Action | Input |
|--------|-------|
| **Rotate** the camera | Left-click + drag |
| **Zoom** in/out | Scroll wheel |
| **Pan** the view | Right-click + drag |
| **Planet Info** | Click on a planet |
| **Tweak Settings** | Use the dat.GUI panel (top-right) |

---

## 🌟 Post-Processing Pipeline

```
Scene Render
    │
    ▼
┌──────────────┐
│  RenderPass  │ ← Base scene rendering
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ OutlinePass  │ ← Planet hover highlighting
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│ UnrealBloomPass  │ ← Sun glow & light bleeding
└──────┬───────────┘
       │
       ▼
   Final Frame → Canvas (ACES Filmic Tonemapping)
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to:

1. 🍴 Fork this repository
2. 🌿 Create a feature branch (`git checkout -b feature/amazing-feature`)
3. 💾 Commit your changes (`git commit -m '✨ Add amazing feature'`)
4. 📤 Push to the branch (`git push origin feature/amazing-feature`)
5. 🎉 Open a Pull Request

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

<p align="center">
  <a href="https://github.com/01alisha">
    <img src="https://img.shields.io/badge/GitHub-01alisha-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

---

<p align="center">
  <strong>🌌 "The cosmos is within us. We are made of star-stuff." — Carl Sagan 🌌</strong>
</p>

<p align="center">
  If you liked this project, give it a ⭐ — it means the world (and all the other planets too! 🪐)
</p>
