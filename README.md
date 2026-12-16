# Velo Beta

**A fast Windows music player built for offline-first local libraries, streaming integration, and clean sound control.**

[![Latest Release](https://img.shields.io/github/v/release/rendabozo/velo-public?label=Velo%20Beta)](https://github.com/rendabozo/velo-public/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](#requirements)

## Latest Release: v1.0.25 (Public)

- **Release Notes:** ## Velo Beta v1.0.25### What's New & Improved* **Update Notification Dot:** A subtle indicator dot now appears next to **Updates** in the sidebar (with a hover tooltip showing the latest version) whenever a new release is available.* **Faster YouTube Music Playback:** Switched to in-place track loading instead of full page reloads for near-instant song switching, and fixed an issue where tracks could load the timeline without starting playback until clicked again.* **Lower YouTube Music RAM Usage:** Disabled background video decoding, applied audio-only (`tiny`) quality once playback begins, and tightened the shared WebView2 engine.* **Lower CPU & Smoother Switching:** Eliminated redundant 8×/sec UI redraws on the Now Playing bar and right poster panel, and stopped repeated background engine suspend calls during active playback.### Bug Fixes & UI Polish* **YouTube Music Ad Detection Fix:** Fixed false-positive 'Advertisement' triggers for YouTube Premium users by verifying the active track ID, and added a clear Re-Login notice if the YouTube Music session signs out.* **Search Bar Fix:** Fixed the oversized search box height and clipped placeholder text on both the Spotify and YouTube Music pages.* **Cleaner Player Menu:** Removed the redundant **Open Spotify Feed** option from the bottom bar's `...` menu.* **Navigation Memory Leak Fix:** Removed duplicate exception handler registrations when switching between sidebar pages.
- **Download:** [VeloBetaSetup.exe](https://github.com/rendabozo/velo-public/releases/tag/v1.0.25)

## Why Velo?

- **Offline-first local playback:** Play local music files anytime without waiting on the network.
- **Local + streaming in one place:** Keep local tracks and online streams together in a single desktop player.
- **Tuned sound output:** Customize playback with EQ controls, upscaling, and clean Windows audio output.
- **Fresh public start:** Public installations reset local session/cache state so each user starts clean.
- **In-app updates:** Check for and install new builds from the **Updates** tab when online.

## Requirements

- **OS:** 64-bit Windows 10 / Windows 11 (x64)
- **Disk Space:** ~300-500 MB free space (plus space for your local music files)
- **Memory:** 4 GB RAM minimum (8 GB+ recommended for larger libraries)
- **Runtimes:** None required-everything needed is bundled in the installer