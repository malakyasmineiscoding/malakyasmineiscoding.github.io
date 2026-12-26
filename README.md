# Malak Yasmine Mezigheche — Interactive Portfolio

<p align="left">
  <img src="https://img.shields.io/badge/Live_Site-malakyasmineiscoding.github.io-191a2b?style=flat-square&labelColor=0c0d1d&color=f2ca50" alt="Live Site" />
  <img src="https://img.shields.io/badge/Stack-HTML%20%7C%20Tailwind%20CSS%20%7C%20JS-191a2b?style=flat-square&labelColor=0c0d1d&color=aacebf" alt="Stack" />
  <img src="https://img.shields.io/badge/Languages-EN%20%7C%20FR%20%7C%20AR-191a2b?style=flat-square&labelColor=0c0d1d&color=ffb7c5" alt="Languages" />
</p>

## Overview

Personal portfolio website for **Malak Yasmine Mezigheche** (4th-year AI Engineering student at **ENSIA**), designed with a Kintsugi-inspired dark palette, trilingual support, interactive visuals, and fast static delivery.

**Live site:** https://malakyasmineiscoding.github.io/

## Key Features

- **Trilingual UI (`EN / FR / AR`)** with full RTL switching and persistent preference storage.
- **Interactive Kintsugi Skills Plate** — 6 sliced ceramic shard layers mapped to skill domains with keyboard and pointer navigation.
- **Horizontal Project Gallery** — 9 curated AI, research, mobile, and full-stack projects with smooth snap navigation.
- **Nagomi Three.js Koi Pond Q&A** — interactive WebGL pond with atmosphere presets and Groq-powered recruiter Q&A (via optional Cloudflare Worker proxy or local key).
- **Sakura Bonsai Contact Portal** — interactive falling-petal canvas paired with an accessible validated contact form and one-click CV downloads (EN/FR).

## Performance Architecture

- **Precompiled Tailwind CSS** (`assets/tailwind.min.css`, ~39 KB) replaces the render-blocking Tailwind Play CDN runtime.
- **WebP active assets** (~72% smaller than the source PNGs) with explicit `width`/`height` attributes, hero background `preload`, and `loading="lazy"` below the fold.
- **Subsetted Material Symbols font** requesting only the 23 icons used on the page (`display=swap`).
- **Lazy-loaded 3D Koi Pond** — the ~658 KB `nagomi-pond.js` bundle is injected on demand via `IntersectionObserver` or interaction rather than blocking initial load.
- **Deferred offscreen rendering** with `content-visibility: auto` on below-the-fold sections.

## Project Structure

```text
.
├── index.html                  # Main trilingual portfolio page
├── assets/
│   ├── tailwind.min.css        # Precompiled minified Tailwind stylesheet
│   ├── pond-gallery.css        # Custom gallery, pond & form styles
│   ├── portfolio-ui.js         # Mobile nav, project gallery & contact form logic
│   ├── skills-plate.js         # Kintsugi plate shard controller
│   ├── *.webp / favicon.png    # Optimized active visual assets
│   ├── plate_shards/           # Sliced Kintsugi ceramic shard assets (WebP/PNG)
│   └── nagomi/                 # Lazy-loaded Three.js koi pond engine & license
├── cloudflare-worker/          # Optional Groq API proxy worker
└── *.pdf                       # English and French CV versions
```

## Quick Start

Serve the repository with any static HTTP server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment

Published automatically through **GitHub Pages** from the `main` branch.

## Tech Stack

`HTML5` · `Tailwind CSS` · `Vanilla JavaScript` · `Three.js (Nagomi)` · `WebP` · `Cloudflare Workers` · `GitHub Pages`

## Author

**Malak Yasmine Mezigheche** · [GitHub](https://github.com/malakyasmineiscoding) · [Portfolio](https://malakyasmineiscoding.github.io/) · `malak.yasmine.mezigheche@ensia.edu.dz`
