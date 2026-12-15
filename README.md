# Velo Beta

**A fast Windows music player built for offline-first local libraries, streaming integration, and clean sound control.**

[![Latest Release](https://img.shields.io/github/v/release/rendabozo/velo-public?label=Velo%20Beta)](https://github.com/rendabozo/velo-public/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](#requirements)

## Latest Release: v1.0.24 (Public)

- **Release Notes:** # Velo v1.0.24 — Native YouTube Music, Smart Radio & Major RAM OptimizationVelo now brings your **Local library, Spotify, and YouTube Music** together in one native Windows 11 player—with dramatically lower memory usage.### ✨ What's New* **Native YouTube Music Integration:** Sign in once and browse your Liked Songs, Playlists, Saved Albums, Quick Picks feed, and full YouTube Music catalog search directly inside Velo's frosted-glass UI—cached straight into Velo's local database.* **Smart Radio & Album-Aware Queues:** Playing a standalone track on YouTube Music now uses YouTube Music's official Up Next recommendation algorithm to keep your queue locked to the same vibe. Selecting a track from an album or playlist respects the exact track order.* **Unified Playback Across All Sources:** The floating playback bar, seek slider, volume, favorites, and Now Playing poster panel work seamlessly across Local, Spotify, and YouTube Music, with automatic cross-source pausing when you switch.### ⚡ Performance & Improvements* **Major RAM Reduction:** Spotify and YouTube Music now share a single low-memory background engine with lazy-loading, automatic suspension when idle, and downscaled thumbnail caching—cutting active streaming RAM roughly in half.* **Zero Streaming Overhead in Local Mode:** Streaming engines stay unloaded until you actually use them, keeping local playback pure native WinUI 3.* **Seamless Track Switching:** Fixed background browser popups and improved instant playback reliability when switching YouTube Music tracks.* **Self-Contained Runtime Packaging:** Bundled all required Windows App SDK dependencies for clean, crash-free launches out of the box.
- **Download:** [VeloBetaSetup.exe](https://github.com/rendabozo/velo-public/releases/tag/v1.0.24)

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