# 🛵 Tiny Parcel Rush

A cute 3D scooter delivery mini-game made in one day with **Meshy AI** for the **Z-Axis Awards** (Gaming track).

## ▶️ Play now

**https://byjn11-ui.github.io/tiny-parcel-rush/**

No download, no install — it runs in the browser on desktop and mobile (one self-contained HTML file). On devices without WebGL it automatically switches to a Canvas 2D fallback.

## 🎮 How to play

- **Collect** parcels (brown boxes with yellow tape) to score `50 × combo`. The combo climbs up to ×9 — hitting an obstacle resets it.
- **Dodge** traffic cones, speed bumps and striped barricades. Each hit costs one heart (3 hearts, 2 seconds of invincibility after a hit).
- **Pass** the `CHECKPOINT ▶▶` gates for +300 points and a speed boost.
- You have **60 seconds** per run. Beat your best score — it is saved in `localStorage`.

### Controls

| Platform | Move |
|---|---|
| Desktop | `←` / `→` or `A` / `D` · `Enter` / `Space` to start or restart · `M` to mute |
| Mobile | On-screen `◀` `▶` buttons · tap left/right half of the screen · swipe left/right |

Sound effects are synthesized live with WebAudio (toggle with the 🔊 button).

## 🎬 Build in Public video

Watch how it was made: **https://youtube.com/shorts/qyCFCAxGmBI**

## 🛠️ How it was made

1. **Prompt** in Meshy AI → concept image of a pastel-yellow & coral mini delivery scooter with a wooden cargo box.
2. **Image-to-3D** in Meshy (Meshy 6 Lite, free plan) → 181,924-triangle white GLB (CC BY 4.0).
3. **Post-processing** (Python: numpy, trimesh, fast-simplification): quadric decimation to 17,946 triangles, recomputed smooth normals, region-based vertex painting (pastel yellow body, coral fenders, wooden crate, black tyres with yellow rims).
4. **Game** built with Three.js r149: custom mini GLB parser, 3-lane street, parcels, obstacles, checkpoints, combo scoring, hearts, WebAudio SFX, Canvas 2D fallback — bundled into a single offline HTML file (Three.js and the scooter GLB are inlined; zero external requests).

## 📄 Credits & licenses

- **3D Scooter** generated with [Meshy AI](https://www.meshy.ai) — licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credited on the title screen, play HUD and result screen.
- **Three.js r149** — MIT License (Copyright © 2010-2023 Three.js Authors).
- **Music & SFX** (video): 100% original chiptune track and sound effects synthesized from scratch in Python. In-game SFX are WebAudio oscillators. No stock music or samples.
- **AI assistant**: built collaboratively with **Pickle** (AI assistant) under my direction — game code, GLB decimation and vertex-painting scripts, audio synthesis and video editing automation.
- Tools: Meshy AI, Three.js r149, Python (numpy, trimesh, fast-simplification), FFmpeg, Pickle.

Made 30 December 2026 · Z-Axis Awards entry: **Tiny Parcel Rush**
