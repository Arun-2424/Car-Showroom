# 🚗 3D Interactive Car Showroom Animation

An immersive, real-time 3D car showroom experience featuring photorealistic studio lighting, smooth camera transitions, and interactive vehicle customization. Designed to showcase automotive design, aerodynamics, and interior craftsmanship directly in a 3D environment.

---

## ✨ Features

* **360° Orbital Camera Controls:** Smooth pan, zoom, and rotate interactions with cinematic auto-orbit mode.
* **Real-Time Car Configurator:**
  * Dynamically change exterior paint colors (Metallic, Matte, Gloss).
  * Swap wheel rim styles and brake caliper finishes.
  * Toggle headlights, taillights, and ambient interior lighting.
* **Interactive Animations:**
  * Open and close doors, hood, and trunk with smooth easing.
  * Simulated wheel rotation and turntable showroom floor animation.
* **Studio Lighting & Reflections:** High-dynamic-range (HDRI) environment mapping with realistic floor reflections and soft shadows.
* **Responsive Performance:** Optimized 3D meshes and compressed textures for smooth frame rates across devices.

---

## 🛠️ Tech Stack

*(Update this section to match your project)*

* **3D Engine / Framework:** Three.js / React Three Fiber / Unity / Unreal Engine 5
* **3D Modeling & Animation:** Blender / Maya
* **Materials & Shaders:** PBR (Physically Based Rendering) Materials, GLTF/GLB Format
* **Frontend / UI:** HTML5, CSS3, JavaScript / TypeScript, Tailwind CSS

---

## 📁 Project Structure

```text
3d-car-showroom/
├── public/
│   ├── models/          # .glb / .gltf 3D car & showroom models
│   ├── textures/        # HDRI environment maps & PBR textures
│   └── audio/           # Ambient showroom & engine sound effects
├── src/
│   ├── components/      # UI overlays, color pickers, camera presets
│   ├── scene/           # Lighting, camera rig, showroom environment
│   ├── animations/      # Door triggers, turntable & camera transitions
│   └── main.js          # Entry point and render loop
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

* [Node.js](https://nodejs.org) (v18+ recommended)
* A modern browser with WebGL 2.0 support

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd 3d-car-showroom
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:5173`.

---

## 🎮 Controls

| Action | Control |
| :--- | :--- |
| **Rotate Camera** | Left Click + Drag |
| **Zoom In / Out** | Mouse Scroll Wheel |
| **Pan View** | Right Click + Drag |
| **Open / Close Doors** | Click on car door hotspots |
| **Switch Camera Angles** | Use UI preset buttons (`Front`, `Side`, `Interior`, `Top`) |

---

## 📸 Screenshots / Preview

*(Add screenshots or a GIF of your 3D showroom animation here)*

![Showroom Preview](./public/preview.gif)

---

## 📄 License & Credits

* Distributed under the **MIT License**. See `LICENSE` for more information.
* 3D Vehicle Model credits: *[Insert Artist / Studio Name]*
* HDRI Lighting maps sourced from *[Poly Haven / Custom Studio]*.
