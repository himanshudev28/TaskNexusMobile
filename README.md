<div align="center">

# 📱 TaskNexus Mobile

**All-in-one Android utility & productivity toolkit — PDF tools, image tools, focus timers, budgets, and 20+ utilities.**

[![React Native](https://img.shields.io/badge/React_Native-0.85.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev/)
[![Expo SDK](https://img.shields.io/badge/Expo-SDK_56-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Android](https://img.shields.io/badge/Android-SDK_24--36-3DDC84?style=for-the-badge&logo=android&logoColor=black)](#build--release)
[![License: MIT](https://img.shields.io/badge/License-MIT-2EA44F?style=for-the-badge)](LICENSE)

[Features](#features) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Build & Release](#build--release)

<br>

<img src="docs/banner.jpg" width="840" alt="TaskNexus Mobile — All-in-One Utility Toolkit">

</div>

---

## Features

### Document Tools
- **PDF Tools** — Merge, compress, split, organize, and convert PDFs
  - Combine PDFs and images into single documents
  - Compress with quality presets or target file size
  - Extract pages with custom ranges
  - Organize pages with drag-and-drop
  - Convert PDFs to images (PNG/JPEG)
  - Generate images from PDFs with resolution control
  
- **PDF Editor** — Annotate and edit PDF documents

### Image Tools
- **Resize** — Scale images with aspect ratio preservation
- **Compress** — Reduce file size with quality/target KB controls
- **Crop Info** — View image metadata and crop ratio presets
- **Convert** — Change formats (JPEG/PNG) with optional target size
- **Enhance** — Transform images (flip, rotate)
- **AI Enhance** — AI-powered image enhancement (Pollinations AI)
- **Remove BG** — Remove image backgrounds with color options
- **Blur BG** — Blur background with adjustable intensity

### Productivity Tools
- **Notes** — Create, search, and organize notes with color-coded cards
- **To-Do** — Task management with priority levels and filters
- **Timer** — Timer, stopwatch, and Pomodoro timer modes
- **Reminders** — Set and manage reminders with notifications
- **Budget Tracker** — Track income and expenses with balance overview

### 20+ Additional Utilities
Unit Converter, QR Code Generator, Text Tools, Dev Tools, Generators, DateTime Tools, Quick Links, SEO Tools, Code Editor, JSX Preview, Data Testing, Network Tools, RSS Reader, Signature Pad, and more.

## Architecture

```mermaid
flowchart LR
    U["Android Device"] --> ER["Expo Router v3 (File-Based)"]
    ER --> Z["Zustand App Store"]
    ER --> PDF["PDF & Image Engines (pdf-lib / image-manipulator)"]
    ER --> FS["File System & Media Library"]
```

<details>
<summary><b>Tech stack & key dependencies</b></summary>

### Tech Stack
- **Framework**: React Native 0.85.3
- **Build Tool**: Expo SDK 56 (Bare Workflow)
- **Navigation**: Expo Router v3 (File-based routing)
- **State Management**: Zustand (app store)
- **Animations**: React Native Reanimated
- **Icons**: Expo Vector Icons (Ionicons)

### Key Technologies
- **PDF Processing**: pdf-lib.js + PDF.js (CDN)
- **Image Processing**: expo-image-manipulator
- **File Storage**: expo-file-system
- **Document Picking**: expo-document-picker
- **Media Library**: expo-media-library/legacy

### Key Dependencies
- `expo`: ^56.0.0
- `react-native`: ^0.85.3
- `react-native-reanimated`: ^3.x
- `expo-router`: ^3.x
- `zustand`: ^4.x
- `expo-file-system`: ^16.x (legacy API)
- `expo-media-library`: ^16.x (legacy API)
- `expo-image-manipulator`: ^12.x

</details>

## Getting Started

```bash
git clone https://github.com/himanshudev28/TaskNexusMobile.git
cd TaskNexusMobile
npm install

# Run on Android (dev)
npx expo run:android

# Or start Metro bundler
npx expo start
```

<details>
<summary><b>UI/UX highlights</b></summary>

- **Responsive Design**: Adapts to all screen sizes
- **Consistent Spacing**: 16px gutters, 8px component gaps
- **Smooth Animations**: React Native Reanimated springify effects
- **Haptic Feedback**: Touch feedback on all interactions
- **Dark-aware Status Bar**: Transparent status bar with appropriate icon colors
- **Download Modals**: Clear file save/share options after processing

</details>

<details id="build--release">
<summary><b>Build & release APK</b></summary>

```bash

</details>

---

<div align="center">

MIT License · Built by **[Himanshu Singh](https://github.com/himanshudev28)**

</div>
