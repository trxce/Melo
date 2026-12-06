# Melo
Free, and ad-free Windows desktop music and media player with a combination of the best features from Spotify and Apple Music with additional QoL features

<div align="center">
  <img src="assets/icon.png" alt="Melo Logo" width="128" height="128" />
  <h1>Melo</h1>
  <p><strong>An upcoming ad-free desktop music player for Windows currently in development.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="Status In Development" />
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue?style=for-the-badge&logo=windows" alt="Platform Windows" />
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
    <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License MIT" />
  </p>

  <p>
    <a href="#-about">About</a> •
    <a href="#-planned-features">Planned Features</a> •
    <a href="#-how-it-will-run">How It Will Run</a> •
    <a href="#-roadmap">Roadmap</a> •
    <a href="https://discord.gg/YOUR_DISCORD_INVITE">Discord</a>
  </p>
</div>

---

## 📖 About

**Melo** is a Windows desktop music player being built with Python, `PyWebView`, and `yt-dlp`. The goal is an ad-free listening experience with playlist importing, a 10-band equalizer, and smooth handling for large music libraries.

This repository is currently a work in progress while core features, packaging, and build scripts are being finalized.

---

## ✨ Planned Features

| Area | What's Being Built |
| :--- | :--- |
| **🎧 Ad-Free Playback** | Stream tracks without ads or clutter once the player build is ready. |
| **🎛️ 10-Band Equalizer** | Real-time frequency adjustment through a Web Audio 10-band EQ. |
| **⚡ Large-Playlist Importer** | Track-matching workflow aimed at 100–500+ song playlists using lazy stream resolution, a bounded worker pool with jitter and `HTTP 429` backoff, local `artist + title` disk caching, and incremental/resumable progress. |
| **🔧 Background `yt-dlp` Checks** | Non-blocking startup update checks designed to behave differently for normal Python runs versus packaged builds. |
| **🚀 Two Build Targets** | Plans to support both running directly from Python source and distributing a Windows `.exe` / installer build. |

---

## 🚀 How It Will Run

Initial builds and setup instructions are still being finalized before release:

* **Direct Python:** Intended to run from source on Windows (Python 3.10+) using `requirements.txt` and a launcher/setup script.
* **Windows `.exe` Build:** Planned as a packaged Windows executable/installer once the build pipeline is wrapped up.

Downloadable builds aren't published yet—watch the [**Releases**](https://github.com/trxce/Melo/releases) tab or the Discord server for updates when the first build drops.

---

## 🗺️ Roadmap

### Initial Launch Goals
- [ ] Finalize core **Melo** branding, window/app icons, and project setup
- [ ] Optimize large-playlist importing (lazy stream URL resolution, ~4 workers with jitter/backoff, disk cache, and resumable batch progress)
- [ ] Safe non-blocking startup `yt-dlp` update check for Python vs. frozen builds
- [ ] Publish initial Direct Python setup and Windows `.exe` / installer build

### Later Updates
- [ ] Crossfade controls, next-track pre-fetching, and stream URL auto-refresh
- [ ] Preamp clipping protection, loudness normalization, and per-playlist EQ presets
- [ ] Smart shuffle, one-click wrong-match track swaps, duplicate track cleanup, and large-list UI virtualization
- [ ] Synced lyrics, ambient album art visuals, media keys (SMTC), tray/single-instance controls, and optional disk/cover caching

---

## 💬 Community & Updates

* **Discord:** Join the [Melo Discord Server](https://discord.gg/zPMvDX5Bg6) to follow progress, share feedback, and catch release announcements.
* **GitHub Issues:** Use the [Issues](https://github.com/trxce/Melo/issues) tab to track bugs or suggest ideas as development moves forward.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.
