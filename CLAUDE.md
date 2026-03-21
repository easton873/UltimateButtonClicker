# UltimateButtonClicker

A Flutter web idle/clicker game with multiple themes and upgrade mechanics.

## Project Overview

This repository contains the **pre-built web deployment artifacts** for a Flutter-based clicker game. There are no Dart source files — only compiled output ready to serve as a static web app.

- **Framework**: Flutter (compiled to web via Dart2JS)
- **Renderer**: CanvasKit with WebAssembly (SkWasm)
- **Deployment**: Azure Static Web Apps
- **PWA**: Service worker enabled for offline support

## Running Locally

Since this is a pre-built static site, serve the root directory with any static file server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment

Deployment is automated via GitHub Actions to Azure Static Web Apps:

- **Push to `main`** → automatic production deployment
- **Pull request** → preview deployment created automatically

Workflow config: `.github/workflows/azure-static-web-apps-white-bush-09dc4d31e.yml`

## Repository Structure

```
/
├── assets/                  # Game images and fonts
│   └── assets/images/       # 55 game asset images (backgrounds, objects, UI)
├── canvaskit/               # Flutter graphics runtime (CanvasKit + SkWasm WASM)
├── icons/                   # App icons
├── splash/                  # Splash screen images (light/dark, 1x–4x)
├── index.html               # Web entry point
├── main.dart.js             # Compiled Dart application (~1.8MB)
├── flutter.js               # Flutter web runtime
├── flutter_bootstrap.js     # Build config and app bootstrap
├── flutter_service_worker.js# Offline caching service worker
└── manifest.json            # PWA manifest
```

## Rebuilding from Source

This repo does not contain Dart source files. To rebuild, you need the original Flutter project:

```bash
flutter build web --release
```

Then copy the `build/web/` output into this repository.

## Notes

- App version: `1.0.0+1` (see `version.json`)
- License: MIT (Easton Gibson, 2024)
