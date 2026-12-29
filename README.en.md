<p align="center">
  <img src="docs/banner.jpg" alt="VibeHKTask Host Banner" width="100%" />
</p>

<p align="center">
  <strong>🌐 Idioma / Language:</strong>
  <a href="README.md">Português (BR)</a> ·
  <a href="README.en.md"><strong>English</strong></a> ·
  <a href="README.es.md">Español</a>
</p>

<h1 align="center">VibeHKTask Host</h1>

<p align="center">
  <strong>Always-On Windows Orchestrator for Streaming, Shielded Virtual Display, Telemetry, and Remote Control for the VibeHKTask Ecosystem</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.2.0-00d4ff?style=flat-square" alt="Version 0.2.0" />
  <img src="https://img.shields.io/badge/Platforms-Windows%2010%20%7C%20Windows%2011%20x64-blue?style=flat-square" alt="Windows 10 | Windows 11 x64" />
  <img src="https://img.shields.io/badge/Runtime-.NET%20Framework%204.x-7c3aed?style=flat-square" alt=".NET Framework 4.x" />
  <img src="https://img.shields.io/badge/Streaming-Vibepollo%20%2B%20SudoVDA%20%2B%20RTX%20HDR-10b981?style=flat-square" alt="Vibepollo + SudoVDA + RTX HDR" />
  <img src="https://img.shields.io/badge/Clients-iOS%20%7C%20iPadOS%20%7C%20macOS%20%7C%20visionOS-lightgrey?style=flat-square" alt="Apple Clients" />
</p>

---

## 🚀 What Makes VibeHKTask Host Different from Standard Vibepollo?

While **Vibepollo** (and **Sunshine**) act solely as video/audio capture and streaming servers, **VibeHKTask Host** adds a complete layer of **intelligent Windows orchestration**, **virtual display shielding**, **cross-device continuity**, and **system remote control** engineered specifically for the [VibeHKTask](https://github.com/Thiefxhunter/VibeHKTask-Releases) app.

| Feature | Standard Vibepollo | VibeHKTask Host |
| :--- | :---: | :---: |
| **Zero-Config Setup (auto-provision Vibepollo + GPU/CPU auto-tuning)** | ❌ | ✅ |
| **Automatic Multi-Language (`PT-BR` / `EN` / `ES`) in Installer, Tray & Web UI** | ⚠️ | ✅ |
| **Bidirectional Clipboard (`/api/clipboard`: files, images & text)** | ❌ | ✅ |
| **Shielded physical monitor disable** (`SetDisplayConfig` + anti-hotplug watchdog) | ❌ | ✅ |
| **Seamless switching between iPhone / iPad / Mac without closing the game** | ❌ | ✅ |
| **Automatic window relocation** to the virtual display (`EnsureAppWindowOnPrimaryDisplay`) | ❌ | ✅ |
| **Full Lock Screen input (`Winlogon`)** + **`Ctrl+Alt+Del` (`SendSAS`)** + **Face ID/Touch ID Remote Unlock** | ⚠️ Partial | ✅ |
| **Apple Pencil (Normal & Pro) 6-Axis Windows Ink** (Pressure, Diagonal Tilt, Barrel Roll & Hover `0x55000050`) | ❌ | ✅ |
| **120 Hz+ uncoalesced mouse** (`MOUSEEVENTF_MOVE_NOCOALESCE`) + **Drag (`left_down`/`left_up`)** | ❌ | ✅ |
| **Live NVIDIA RTX HDR validated via API** (`/api/stream/rtx_hdr/live`) | ❌ | ✅ |
| **Real-time telemetry** (CPU, GPU, VRAM, Temp, FPS & active app without stale cache) | ❌ | ✅ |
| **Automatic UDP discovery (`8764`) + HTTPS (`8765`) + Always-On Tray** | ❌ | ✅ |
| **Windows Media Control (SMTC + CoreAudio) & Remote Live Terminal** | ❌ | ✅ |

---

## ✨ Exclusive Features

### 🖥️ Shielded Exclusive Virtual Display (`SudoVDA`)
- **True Display Isolation**: When starting a stream, `EnforceVirtualDisplayExclusive` disables all physical monitors via `SetDisplayConfig` (`--engine=v2`) and keeps only the virtual display active at the exact resolution requested by the client (e.g., `2752x2064` 4:3 on iPad Pro, `2560x1600` on MacBook, or native resolution on iPhone).
- **Anti-Hotplug Protection**: A continuous background watchdog prevents DisplayPort/HDMI monitors from turning back on mid-game. When the session ends, the original monitor topology is restored automatically.
- **Automatic Window Relocation**: Games that launch on residual physical monitors are detected and moved automatically to the primary virtual display (`EnsureAppWindowOnPrimaryDisplay`).

### 🔄 Seamless Cross-Device Continuity
- **Instant Handoff**: Switch from iPad to Mac (or iPhone) mid-session without closing the game.
- **Dynamic Refresh on `resume_if_running`**: The Host clears stale sessions (`DisconnectStaleSessionsIfActive`) and dynamically updates resolution, refresh rate (FPS), and HDR mode for the newly connected device.

### 🖱️ Privileged Input, Lock Screen & 120 Hz Trackpad
- **Native Windows Unlock**: Mouse, keyboard, touch, and `Ctrl+Alt+Del` (`SendSAS`) work directly on the Windows lock screen (`Winlogon`).
- **Ultra-Fluid Movement**: Mouse injection with `MOUSEEVENTF_MOVE_NOCOALESCE` for true 120 Hz+ responsiveness.
- **Full Drag-and-Drop**: `POST /api/mouse` supports `move`, `left`, `right`, `left_down`, and `left_up` via `SendInput`.

### 🌈 10-bit PQ HDR & Live RTX HDR
- **True 10-bit Pipeline**: Automatic Windows HDR activation on the virtual display with HEVC 10-bit (`P010` / Rec.2020 PQ) encoding.
- **On-Demand RTX HDR**: Live control via `POST /api/stream/rtx_hdr/live` with driver-level verification.

### 📊 Telemetry, Media, Clipboard & Remote Admin
- **Real-Time Telemetry (`GET /api/telemetry` & `GET /api/stream/status`)**: CPU, GPU, VRAM, temperature (`gpuTempC`), FPS, and active game state (`appRunning` / `appName`) with zero stale cache.
- **Bidirectional Clipboard (`/api/clipboard`)**: Copy and paste files (up to 25 MB), PNG images (up to 10 MB), and UTF-8 text (up to 2 MB) between Apple devices and Windows.
- **Virtual Audio & Media**: Automatic routing to `Steam Streaming Speakers` + Windows SMTC and per-app CoreAudio volume control.
- **Web UI & Live Terminal**: Local HTTPS panel (`https://<host>:8765`) with PIN-protected remote terminal (`PowerShell` / `CMD`), paired devices management, and multi-language support (`PT-BR` / `EN` / `ES`).

---

## 📦 Download & Installation

Visit the [**Releases**](https://github.com/Thiefxhunter/VibeHKTask-Host/releases) page to download:

- **`VibeHKTaskHost-Setup.exe`** — Full Release installer (installs the Always-On Host in the system tray, privileged scheduled task, and pre-configured Vibepollo engine).
- **`VibeHKTaskHost.exe`** — Standalone Release Host executable.
- **`VibeHKTaskHost-Setup-Dev.exe`** / **`VibeHKTaskHost-Dev.exe`** — Dev builds with debug symbols (`DEBUG` / `.pdb`) for advanced diagnostics.
- **`vibepollo.zip`** — Customized Vibepollo engine bundle.

---

## ⚙️ System Requirements

- **Windows 10 / 11 (x64)**
- **.NET Framework 4.x** (built into Windows)
- **NVIDIA / AMD / Intel GPU** (NVIDIA RTX recommended for NVENC HEVC 10-bit and Live RTX HDR)
- **SudoVDA** (Virtual Display Driver) and **Steam Streaming Speakers** (virtual audio)

---

## 🙏 Credits & Acknowledgements

**VibeHKTask Host** is made possible by the open-source community and the projects powering this ecosystem:

- **[Vibepollo](https://github.com/Nonary/Vibepollo)** / **[Apollo](https://github.com/ClassicOldSong/Apollo)** *(ClassicOldSong & contributors)* — for the pioneering fork focused on permission management, automatic virtual display, and low-latency streaming improvements.
- **[Sunshine](https://github.com/LizardByte/Sunshine)** *(LizardByte & community)* — for the cross-platform open-source streaming server at the foundation of the capture, audio, and input pipeline.
- **[Moonlight Game Streaming Project](https://github.com/moonlight-stream)** — for the open protocol and client ecosystem enabling low-latency remote play.
- **[SudoVDA (Virtual Display Driver)](https://github.com/SudoMaker/SudoVDA)** *(SudoMaker)* — for the high-performance virtual display driver supporting custom resolutions, 120 Hz+ refresh rates, and HDR.
- **[ViGEmBus](https://github.com/nefarius/ViGEmBus)** / **`vhf-gamepad`** *(Nefarius & contributors)* — for reliable virtual Xbox controller emulation on Windows.
- **Steam Streaming Speakers** *(Valve)* — for the clean, isolated virtual audio capture device.
- **NVIDIA NVENC / RTX Video HDR & RTSS (RivaTuner Statistics Server)** — for 10-bit PQ encoding, real-time HDR enhancement, and accurate FPS/frametime telemetry.

---

<p align="center">
  Built to work seamlessly with the <a href="https://github.com/Thiefxhunter/VibeHKTask-Releases"><strong>VibeHKTask</strong></a> app
</p>
