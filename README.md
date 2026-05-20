# RECON-1 | Premium 1 FPS Camera System

A high-performance, ultra-low framerate webcam capture and recording console built with modern Vanilla JS and Vite. The system features a responsive, dark-themed dashboard designed for both desktop full-width and mobile/Android devices.

## Features

- **Responsive Layout**:
  - **Desktop (Full-Width)**: A side-by-side split grid separating the telemetry console and hardware options.
  - **Mobile (Touch-Optimized)**: A vertical single-column layout using finger-friendly touch targets (48px–52px) for sliders, selects, and action modules.
- **Canvas HUD Overlay**: Renders floating diagnostic metrics directly on the camera viewport, including:
  - Blinking recording indicators (`LIVE` / `REC`)
  - Floating Capture Timer
  - Aspect resolution display (e.g. `1280x720`) and framerate telemetry (e.g. `1 FPS`)
  - A cosmetic targeting reticle
- **Hardware Configurator**:
  - Live framerate speed controls (1 to 30 FPS)
  - Target bitrate/bandwidth adjustment (0.5 to 10 Mbps)
  - Resolution selector (640x480 up to 1080p FHD)
  - Export format configurations (WebM VP8/Opus or MP4 H264)

## Architecture

1. **Media Capture**: Reads raw stream frames from the webcam device via standard `navigator.mediaDevices.getUserMedia`.
2. **Canvas Render Pipeline**: Translates frames onto a high-performance visual canvas element using custom sampling timers.
3. **Recording Engine**: Encodes canvas frame frames on-the-fly using the HTML5 `MediaRecorder` API directly in the client browser, outputting high-fidelity video exports.

## How to Get Started

### Setup Dependencies
Install Vite inside the project folder:
```bash
npm install
```

### Launch Development Server
Start the local Vite development server:
```bash
npm run dev
```

Open the reported link (e.g. `http://localhost:5173/`) in any modern browser supporting WebRTC/MediaRecorder APIs.
