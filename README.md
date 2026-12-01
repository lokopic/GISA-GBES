# Giza-GBES (FIG. 1) — Giza Pyramid Gravity-Water Buoyancy Energy Storage Simulator

![Three.js](https://img.shields.io/badge/Three.js-0.170.0-1f78b4?style=flat-square)
![Vite](https://img.shields.io/badge/Vite-8.x-646cff?style=flat-square)
![i18n](https://img.shields.io/badge/Languages-EN%20%7C%20FR%20%7C%20AR%20(RTL)-2a8a5e?style=flat-square)
![Deploy](https://img.shields.io/badge/Vercel-Static%20Ready-1b262c?style=flat-square)

An interactive, full-viewport **procedural Three.js 3D cutaway simulator** of the **Giza Pyramid Gravity-Water Buoyancy Energy Storage System (`FIG. 1`)**, pairing real-time mechanical animation with a warm architectural blueprint HUD.

<p align="center">
  <img src="./docs/preview.gif" alt="Giza-GBES (FIG. 1) — Interactive 3D Cutaway & Exploded Turntable Preview" width="100%" />
</p>

---

## Overview

<p align="center">
  <img src="./giza-gbes.gif" alt="Giza-GBES simulator preview" width="100%" />
</p>

**Giza-GBES** models a limestone pyramid retrofitted into a **120 MWh** closed-loop gravity and buoyancy energy storage plant:

- **Gravity Discharge (`4h 47m` descent):** Sixteen 10-ton ballast blocks descend along a 3.25-turn helical steel track, driving **12 silver-alloy regenerative roller generators** (`G1–G6` dual banks) that export power through the base conversion module.
- **Hydrostatic Buoyancy Lift (`5m 47s` ascent):** At the base cutaway reservoir, submersible feed pumps reintroduce low-density white **PEHD** float blocks into the central **Ø 4.5 m** transparent water column, where buoyancy and water displacement return them to the apex transfer chamber.

Every limestone ashlar course, sharp triangular pyramidion cap, helical trough, roller generator, pipe manifold, buoyant block, micro-bubble, and PBR surface texture is generated **100% procedurally in Three.js** inside a single self-contained HTML entry point — with zero external `.glb`/`.gltf` models, textures, or video files.

---

## Key Features

- **Playhead-Driven Determinism (`00:00 – 00:25`):** Camera framing, descending ballast blocks, spinning roller rotors, rising PEHD floats, rising micro-bubbles, exploded offsets, 3D-to-2D callout leaders, and every HUD gauge derive from a single continuous loop clock `t ∈ [0, 25)` with seamless bidirectional scrubbing.
- **One Continuous Mechanical Machine:** Subsystems never crossfade — the limestone shell quadrants, apex pyramidion cap, helical ramp, central water column, base reservoir, and power module separate cleanly in **Exploded View** with a 330° inspection turntable.
- **Architectural Telemetry HUD:** Live 50-cell grid output meter, dual-trace generation canvas chart, 10-cell storage gauge, 6-bank roller load meters, hydraulic pressure SVG dial, interactive assembly jumps, display toggles, and live operator log.
- **Full Trilingual i18n (`EN` / `FR` / `AR`):** Instant language switching across the entire HUD, operator logs, and floating 3D callouts, with full right-to-left (`RTL`) layout and `Cairo` typography for Arabic.
- **Responsive & Hardware-Adaptive:** Proportionally scaled viewport typography (`1rem = 10px` at `1280×720`), automatic aspect-aware camera distance and fog scaling so portrait mobile screens frame the full pyramid without excessive zoom, streamlined mobile HUD below `820px` (`100dvh`), and automatic software-WebGL detection with fence-paced rendering.

---

## 25-Second Automated Tour

| Stage | Timecode | Focus |
| :--- | :--- | :--- |
| **HERO** | `00:00 – 00:03.5` | Wide zoomed-out cutaway overview smoothly pushing into the active cycle |
| **COLUMN** | `00:03.5 – 00:07.5` | Central Ø 4.5 m PEHD water shaft, rising floats & micro-bubbles |
| **RAMP** | `00:07.5 – 00:11.5` | 3.25-turn helical track & descending 10-ton ballast blocks |
| **ROLLERS** | `00:11.5 – 00:15.0` | Close-up on the 12 silver-alloy regenerative roller generators |
| **RESERVOIR** | `00:15.0 – 00:18.5` | Cutaway base basin, submersible pump manifolds & block return |
| **EXPLODED** | `00:18.5 – 00:22.5` | Full mechanical separation of all 6 subsystems + 330° turntable |
| **REASSEMBLY** | `00:22.5 – 00:25.0` | Smooth mechanical lock-in & zoom-out back to the opening pose |

---

## Interactive Controls

- **3D Viewport:** Drag to orbit · Scroll wheel or two-finger pinch to zoom · Double-click to reset view
- **Timeline (`OPERATION LOG 08`):** Play / Pause button or click-and-drag anywhere along the 25-second scrubber rail
- **Assemblies (`ASSEMBLIES 05`):** Jump directly to `HERO`, `COLUMN`, `RAMP`, `ROLLERS`, `RESERVOIR`, or `EXPLODED`
- **Display Toggles (`DISPLAY 06`):** Toggle `LABELS`, `EXPLODED`, `WATER FLOW`, and `TURNTABLE`
- **Language Switcher (Top Right):** Switch live between `EN`, `FR`, and `عربي` (persisted in `localStorage`)

---

## Quick Start

### Prerequisites

- **Node.js** `>= 20.19.0` (Node 22 LTS recommended)

### Local Development

```bash
# 1. Install dependencies
npm install

# 2. Start the development server (http://localhost:3000)
npm run dev
```

### Production Build & Verification

```bash
# Type-check
npm run lint

# Build optimized static bundle to dist/
npm run build

# Preview production build locally
npm run preview
```

---

## Deploy to Vercel

This repository is pre-configured for zero-error static deployment on Vercel via `vercel.json` (Vite framework preset, `dist` output directory, immutable `/assets/*` cache headers, security headers, and SPA fallback rewrites).

**Option 1 — GitHub Import:**
1. Push this repository to GitHub.
2. Import the repository in the [Vercel Dashboard](https://vercel.com/new) — Vercel automatically detects `vercel.json` and builds with `npm run build` into `dist/`.

**Option 2 — Vercel CLI:**
```bash
npx vercel --prod
```

---

## Project Structure

```text
.
├── index.html          # Complete procedural Three.js simulator, HUD, CSS & EN/FR/AR i18n
├── vite.config.ts      # Vite 8 static build config with Three.js vendor chunk splitting
├── vercel.json         # Vercel static deployment, caching & security headers
├── .vercelignore       # Excludes local artifacts and README media from Vercel uploads
├── docs/
│   └── preview.gif     # Captured 3D simulator loop preview for GitHub
├── package.json        # Scripts, Node engine constraint & dependencies
└── README.md
```
