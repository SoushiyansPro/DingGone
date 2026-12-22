# DingGone : Chaos Pong

> A chaotic, fast-paced arcade table tennis survival game packed with multi-ball storms, reality-bending dimension warps, dynamic retro synthesizer audio, and adaptive AI.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-dinggone.vercel.app-10b981?style=for-the-badge&logo=vercel)](https://dinggone.vercel.app)
[![Author](https://img.shields.io/badge/Author-Soushiyans%20Pro-34d399?style=for-the-badge&logo=github)](https://soushiyanspro.vercel.app)
[![Tech Stack](https://img.shields.io/badge/Tech-HTML5%20%7C%20CSS3%20%7C%20Web%20Audio%20API-blue?style=for-the-badge)]()

---

## Overview

**DingGone** is not your grandfather's Pong. It starts like a polite classic arcade match, then rapidly descends into full-blown kinetic chaos. With randomized physics events, sudden multi-ball swarms, real-time visual dimension shifts, and an intense sensory flashbang on match points, every round demands peak reflexes.

---

## Core Features

- **Adaptive AI & 5 Threat Levels**:
	- `EASY`: Calm rally practice with relaxed speeds.
	- `MEDIUM`: Balanced competitive mechanics.
	- `HARD`: Snappy paddle response and tighter margins.
	- `SPICY`: High-velocity ball spikes with aggressive event frequencies.
	- `IMPOSSIBLE`: Predictive robotic reflex engine, hyper-speed, and unrelenting disorder.

- **Dynamic Chaos Engine**:
	- **Multi-Ball Storm**: Sudden ruptures spawning 4 to 8 extra pixel balls on the court.
	- **Void Collapse**: Black hole singularities purging secondary balls back to a single duel.
	- **Speed Overdrive**: Instant kinetic acceleration applied to all active objects.

- **Live Realm Warps (Color Themes)**:
	- Cyber Matrix (Emerald Neon)
	- Vaporwave (Magenta / Cyan)
	- Retro Arcade (Amber Phosphor)
	- Glitch Reality (Electric Aqua / Coral)
	- Solar Flare (Crimson Overload)

- **Pure Web Audio API Sound Engine**:
	- Zero external audio assets required.
	- Procedural 8-bit square, triangle, and sawtooth waveform generators.
	- Dynamic flashbang sound design featuring sub-bass impact and high-frequency tinnitus ringing.

- **Flashbang Match Point (5 Points)**:
	- First to hit 5 points triggers a screen-wide blinding shockwave and sound burst before the next round begins.

- **Fluid Controls**:
	- Keyboard: `W` / `S` or `ArrowUp` / `ArrowDown`
	- Mouse tracking & Touch drag enabled.

---

## Tech Stack & Architecture

- **Markup & Layout**: Semantic HTML5 Canvas, responsive CSS grid/flexbox with custom CRT scanline overlays.
- **Game Engine**: Vanilla JavaScript running a high-precision `requestAnimationFrame` render loop with zero external runtime dependencies.
- **Audio Synthesizer**: Native browser `AudioContext` with parameterized oscillator and gain nodes.
- **Deployment**: Optimized for zero-configuration static deployment on Vercel.

---

## Quick Start / Local Deployment

1. Clone the repository:
	```bash
	git clone https://github.com/SoushiyansPro/dinggone.git
	cd dinggone
	```

2. Run directly in any modern browser:
	```bash
	open index.html
	# or use any static file server:
	npx serve .
	```

---

## Project Structure

```text
dinggone/
├── index.html       # Self-contained single-file game engine, styling, and audio
└── README.md        # Documentation and project manual
```

---

## Author & Credits

- **Engineered & Maintained by**: [Soushiyans Pro](https://soushiyanspro.vercel.app)
- **Live Deployment**: [dinggone.vercel.app](https://dinggone.vercel.app)
- **License**: Apache 2.0
