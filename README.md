# Velo Beta

**A fast Windows music player built for offline-first local libraries, streaming integration, and clean sound control.**

[![Latest Release](https://img.shields.io/github/v/release/rendabozo/velo-public?label=Velo%20Beta)](https://github.com/rendabozo/velo-public/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](#requirements)

## Latest Release: v1.0.26 (Public)

- **Release Notes:** ## Velo v1.0.26### What's New* **Privacy & Data Sharing Controls:** Added a new **Privacy & Data Sharing** section in **Settings** with two independent opt-in toggles—**Share Usage Analytics** and **Send Diagnostic Reports**—both disabled by default.* **Clear Sharing Status & Transparency:** Added live status badges (`Enabled` / `Disabled`), a side-by-side breakdown of what is and is never collected, and an in-app **Privacy Information** overview.* **Instant Opt-Out & Data Deletion:** Turning either option off immediately stops future collection and cancels pending transmissions. Added a **Delete My Shared Data** button to withdraw consent and remove previously shared records at any time.### Privacy & Architecture Improvements* **Backend Consent Verification:** Optional analytics and diagnostic events are independently verified against your saved consent state on the backend before being accepted, with audit logging for consent changes.* **Sanitized Diagnostics:** Crash and error reports automatically strip local user file paths, emails, passwords, and authentication tokens before leaving your device.
- **Download:** [VeloBetaSetup.exe](https://github.com/rendabozo/velo-public/releases/tag/v1.0.26)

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