# Velo Beta

**A fast Windows music player built for offline-first local libraries, streaming integration, and clean sound control.**

[![Latest Release](https://img.shields.io/github/v/release/rendabozo/velo-public?label=Velo%20Beta)](https://github.com/rendabozo/velo-public/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](#requirements)

## Latest Release: v1.0.21 (Public)

- **Release Notes:** What's New in This ReleaseSeamless Pause & Resume: Fixed an issue where resuming a paused track restarted playback from 0:00. Tracks now continue from the exact timestamp where they were paused.Live Timeline Sync on DSP Changes: Fixed the progress bar and elapsed timer freezing at the old position when changing sampling rates or audio processing modes mid-track.Improved Audio Output Stability: Added safeguards during audio engine reinitialization and track transitions to prevent playback interruptions.UI & Branding Cleanup: Standardized all interface labels and internal identifiers for a clean, standalone experience.
- **Download:** [VeloBetaSetup.exe](https://github.com/rendabozo/velo-public/releases/tag/v1.0.21)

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