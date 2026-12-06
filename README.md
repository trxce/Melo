<p align="center"><img src="assets/icon.png" width="96" alt="Melo"></p>

<p>
    <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="Status In Development" />
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue?style=for-the-badge&logo=windows" alt="Platform Windows" />
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
    <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License MIT" />
  </p>

  <p>
    <a href="https://discord.gg/eJTh3Kt7a">Discord</a>
  </p>

# Melo

An ad-free, personal **Windows desktop music player**. Stream from YouTube Music on the fly (nothing is
downloaded), mix in your own local files, and keep everything in a library you own.

Melo is a real native window (PyWebView / Edge WebView2) with a custom dark title bar, taskbar icon,
system-tray minimise/restore and global **Play/Pause · Next · Previous** media keys. A tiny local Flask server
(bound to `127.0.0.1`, token-protected) powers it, with HTTP **Range** support so seeking is instant.

**Highlights** — glassmorphism UI with album-art accents · global search (songs, albums, artists) ·
time-synced lyrics (LRCLIB) · true shuffle with clean un-shuffle, repeat modes, drag-and-drop queue, crossfade ·
playlists with cover upload and *Recommended based on this playlist* · 10-band EQ + 150 Hz bass boost,
loudness normalisation, 0.75–1.5× speed · Spotify / Apple Music / plain-text playlist import ·
local folder scanner (FLAC, MP3, WAV, M4A) · mini-player · history, pins, shortcuts, backup/restore.

---

## Two ways to run Melo

| | **A. Run from source (Python)** | **B. Windows .exe** |
|---|---|---|
| Needs | Python 3.10 – 3.13 | Nothing (just WebView2, built into Windows 11) |
| Command | `run.bat` | `build_exe.bat` → `dist\Melo.exe` |
| Installer | – | `build_installer.bat` → `dist\installer\Melo-Setup-<version>.exe` |
| yt-dlp updates | `pip install -U yt-dlp` (automatic) | standalone `yt-dlp.exe` in `%APPDATA%\Melo\bin` (automatic) |
| Best for | trying it out, hacking on it | everyday use, sharing with yourself on other PCs |

Both read and write the same data folder, **`%APPDATA%\Melo`**, so you can switch freely.

### A. Direct Python build (no PyInstaller)

1. Install **Python 3.10+** from <https://www.python.org/downloads/> (tick *Add python.exe to PATH*).
2. Double-click **`run.bat`**. The first run creates `.venv\` and installs `requirements.txt`; after that it just starts Melo.

Or by hand (PowerShell / cmd, inside the project folder):

```bat
py -3 -m venv .venv
.venv\Scripts\python -m pip install --upgrade pip
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\pythonw main.py
```

The exact pip command, if you prefer a global install:

```bat
pip install "pywebview>=5.0" "flask>=3.0" "requests>=2.31" "ytmusicapi>=1.8" "yt-dlp[default]" "mutagen>=1.47" "pystray>=0.19" "pillow>=10.0"
```

Helpers: `run.bat --console` (show logs/errors), `run.bat --debug` (console + WebView2 devtools),
`build.bat` (menu for everything).

### B. Windows .exe build (PyInstaller + Inno Setup)

1. Install Python 3.10+ (as above). For the installer also install **Inno Setup 6.3+** from <https://jrsoftware.org/isdl.php>.
2. Double-click **`build_exe.bat`** → **`dist\Melo.exe`** (single file, no console, `assets\icon.ico`, version info).
3. *(Optional)* **`build_installer.bat`** → **`dist\installer\Melo-Setup-1.0.0.exe`**: Start-menu entry, optional desktop
   shortcut, proper uninstaller (asks whether to keep `%APPDATA%\Melo`), and a friendly WebView2 check.

The exact PyInstaller command (this is what `Melo.spec` does; the spec is the maintained version):

```bat
pip install -r requirements-build.txt
pyinstaller --noconfirm --clean --onefile --windowed --name Melo ^
  --icon assets\icon.ico ^
  --add-data "web;web" --add-data "assets\icon.ico;assets" --add-data "assets\icon.png;assets" ^
  --collect-all webview --collect-data ytmusicapi --collect-data yt_dlp_ejs ^
  --collect-submodules yt_dlp --hidden-import pystray._win32 --hidden-import clr ^
  main.py
```

> The first launch of a one-file exe takes a few seconds (it unpacks itself). Some antivirus tools flag any
> unsigned PyInstaller exe — Melo does not use UPX to keep this to a minimum. If you want a faster-starting build,
> change `EXE(...)` in `Melo.spec` to a one-folder `COLLECT` layout.

---

## First launch

* Melo downloads its playback engine (**yt-dlp** + a small **Deno** JS runtime that current YouTube needs) in the
  background – you will see a progress toast. Playback works as soon as it finishes (the built-in copy is used before that).
* Type in the search bar, press **Enter**, then ▶ **Play now**, **Add to queue** or **Add to playlist**.
* **Settings → Local music** adds folders (FLAC/MP3/WAV/M4A, tags and cover art are read from the files).

### Keyboard

`Space` play/pause · `←` `→` seek 5 s (`Shift` = 15 s) · `↑` `↓` volume · `Ctrl+←/→` previous/next · `S` shuffle · `R` repeat ·
`M` mute · `L` lyrics · `Q` queue · `E` equaliser · `Alt+←/→` back/forward. `Ctrl+M` mini-player (also in the player bar and tray menu) · `Ctrl+K` or `/` search;
global media keys work even when Melo is minimised to the tray.

---

## Importing big playlists (100–500+ songs)

**Import playlist** accepts a public **Spotify** or **Apple Music** link, or pasted text (`Artist - Song Title`, one per line).
No API keys or logins; the public page is read directly. (Spotify's public embed lists ~100 songs – paste text for longer lists.)

How a large import stays fast *and* polite:

* **Metadata only.** Matching uses YouTube Music search results (top 1–3 candidates per song, falling back to yt-dlp's
  flat `ytsearch`). Only title/artist/duration/cover and the video id are stored – **stream URLs are resolved lazily when you press play.**
* **4 workers + jitter.** A bounded pool of four workers, each waiting a random 0.3–0.8 s before every search.
  ≈ 100 songs in 25 s, 500 songs in about 2 minutes.
* **429 back-off.** On an HTTP 429 *all* workers pause (10 s → 20 s → 40 s … up to 3 min), the song is re-queued, and after
  repeated 429s the pool temporarily halves itself. The dialog shows *"YouTube asked us to slow down — pausing 20 s"*.
* **Disk cache.** Every `artist + title` match is cached in `%APPDATA%\Melo\cache\match_cache.json` – re-importing or
  overlapping playlists resolve instantly.
* **Live results + resume.** Rows appear as they are matched (the UI only receives what changed). Progress is saved to
  `%APPDATA%\Melo\imports\`; close the dialog, quit Melo or lose power and **Import playlist → Unfinished imports → Resume** continues where it stopped.
* Per song you can **preview**, try the **next-best match**, **retry with your own search**, or **skip**; *Retry N not found* re-runs failures in one click.

## yt-dlp updates (startup check)

A background thread (never blocks start-up, never crashes the app) checks for a newer yt-dlp a couple of seconds after launch:

| Running as | What happens |
|---|---|
| **Python from source** | `python -m pip install -U "yt-dlp[default]"` when PyPI has a newer release, then the module is hot-reloaded – no restart. If pip can't be used (no pip, "externally managed" Python) Melo falls back to the standalone binary. |
| **Packaged `.exe`** | Downloads the official `yt-dlp.exe` (SHA-256 verified) into `%APPDATA%\Melo\bin`. It **never touches the exe or its bundled modules and never calls pip.** The copy bundled inside the exe is only a first-launch fallback. |

Settings → *Playback engine* shows both versions, the update path in use, and has an **Update Engine** button;
*Auto-update on launch* can be switched off. A failed check while offline is silent; set `MELO_ENGINE=binary` to force the binary path.

---

## Your data

Everything lives in **`%APPDATA%\Melo`** (override with the `MELO_DATA` environment variable):

| Path | Contents |
|---|---|
| `library.json` | playlists, favourites, history, settings (Settings → **Export / Import backup**) |
| `bin\` | managed `yt-dlp.exe` and `deno.exe` |
| `cache\` | search / stream-URL / lyrics / import-match caches, cover images |
| `imports\` | resumable playlist-import progress |
| `app.log` | log file (first place to look when something misbehaves) |

## Troubleshooting

* **Blank/white window or "WebView2" error** – install the *Evergreen Runtime* from <https://developer.microsoft.com/microsoft-edge/webview2/>.
* **"Playback engine not installed yet"** – wait for the engine toast to finish (needs internet access to github.com); check *Settings → Playback engine*.
* **Songs fail with 403/“sign in to confirm”** – press *Update Engine*; YouTube changes often and a fresh yt-dlp usually fixes it.
* **Media keys do nothing** – another app (Spotify, browser) may have registered them first; close it and restart Melo.
* **Import says "slow down"** – expected on huge lists; it resumes by itself. Nothing is lost.
* **Run with logs** – `run.bat --console`, or open `%APPDATA%\Melo\app.log`.
* **Reset everything** – quit Melo and delete `%APPDATA%\Melo`.

## Project layout

```
main.py                 desktop shell: window, tray, media keys, mini-player, single instance
app/                    backend package
  server.py             Flask routes, Range-aware /stream proxy, lazy stream resolver
  engine.py             yt-dlp + Deno manager and the (frozen-safe) updater
  importers.py          Spotify/Apple/text parsers + resumable ImportJob
  ratelimit.py          jitter + 429 back-off gate        music.py   YouTube Music search/match/recommend
  library.py local.py lyrics.py cache.py paths.py winutil.py hotkeys.py tray.py
web/                    UI (index.html, styles.css, js/*.js)
assets/                 icon.ico  icon.png  logo_source.png
tools/make_icon.py      regenerates the icon set from the logo (pip install -r requirements-dev.txt)
installer/Melo.iss      Inno Setup script
Melo.spec               PyInstaller spec
setup.bat run.bat build.bat build_exe.bat build_installer.bat
requirements.txt        runtime        requirements-build.txt  + PyInstaller        requirements-dev.txt  + icon tools
```

Developing without Windows: `python main.py --browser` serves the UI to your default browser (tray, media keys and the native window are Windows-only).

## Notes

Melo is a personal-use player. Streaming YouTube content is subject to YouTube's terms and your local laws; Melo downloads and stores
no audio. yt-dlp, ytmusicapi, LRCLIB, mutagen, pywebview and pystray are the work of their respective authors.
