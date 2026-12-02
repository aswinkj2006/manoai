<p align="center">
  <img src="assets/readme/hero.svg" alt="Mano.ai — AI Sign Language Learning &amp; 3D Avatar Platform" width="100%" />
</p>

<p align="center">
  <strong>Gamified sign language learning platform with real-time MediaPipe hand tracking, Three.js 3D hand avatars, and Bridge translation mode.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <a href="https://manoai-seven.vercel.app/"><img src="https://img.shields.io/badge/Live-Vercel-000000?logo=vercel" alt="Live Demo" /></a>
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/manoai" alt="Last Commit" />
</p>

---

## Overview

**Mano.ai** combines gamified sign-language lessons with live computer-vision feedback and 3D hand-pose rendering. Using `@mediapipe/tasks-vision`, `fingerpose`, `react-webcam`, and `@react-three/fiber`, learners can practice ASL alphabet and number gestures on camera, inspect 3D avatar poses from any angle, and use **Bridge Mode** (`BridgeMode.tsx`) to translate speech into live captions and 3D sign poses.

> **Live Demo:** [manoai-seven.vercel.app](https://manoai-seven.vercel.app/) *(allow camera access for `AITracker` practice)*

## Screenshots / Preview

<!-- TODO: add screenshots of the 3D AvatarViewer, AITracker webcam view, and LearningPath -->

## Features

- **Interactive Learning Path & Lessons (`LearningPath.tsx`, `Lesson.tsx`)**: Structured ASL alphabet and number course (`src/data/course.ts`) with progress tracking, XP, and confetti celebrations.
- **Real-Time AI Hand Tracking (`AITracker.tsx`)**: Webcam gesture verification powered by `@mediapipe/tasks-vision` and `fingerpose` (`ASLGestures.ts`).
- **3D Hand Avatar Viewer (`AvatarViewer.tsx`)**: Interactive Three.js / React Three Fiber 3D hand model demonstrating ASL poses.
- **Bridge Mode (`BridgeMode.tsx`)**: Accessibility mode for live speech-to-sign translation.
- **State & Motion**: Client state managed with Zustand (`src/store.ts`) and animated with Framer Motion.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite 7, Zustand, Framer Motion |
| AI & Vision | `@mediapipe/tasks-vision`, `fingerpose`, `react-webcam` |
| 3D Rendering | Three.js, `@react-three/fiber`, `@react-three/drei` |
| UI & Effects | Lucide React, `canvas-confetti` |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/manoai.git
cd manoai
npm install
npm run dev
```

Open `http://localhost:5173` in your browser. To build for production:

```bash
npm run build
```

## Project Structure

```text
├── assets/readme/       # README hero SVG
├── src/
│   ├── components/      # AITracker, AvatarViewer, BridgeMode, LearningPath, Lesson, TopBar, BottomNav
│   ├── data/            # Structured ASL course data (course.ts)
│   ├── utils/           # ASL gesture definitions (ASLGestures.ts)
│   ├── types/           # TypeScript declarations (fingerpose.d.ts)
│   └── store.ts         # Zustand state store
└── package.json         # Dependencies and Vite scripts
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
