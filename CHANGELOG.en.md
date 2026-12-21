# Changelog — VibeHKTask Host

> 🌐 **Idioma / Language:** [Português (BR)](CHANGELOG.md) · **English** · [Español](CHANGELOG.es.md)

## [v0.0.4] — 2026-12-21

Update focused on **pre-logon boot startup**, **full Vibepollo device & permission management** (on both the Web UI and mobile app API), and **Web UI stability fixes**.

### ✨ New & Improved

- **Pre-Logon Startup (Boot as `SYSTEM`)**:
  - Installer (`VibeHKTaskHost-Setup.exe`) and `install_hktask_host.ps1` now register the scheduled task with `BootTrigger` (`NT AUTHORITY\SYSTEM`, `ServiceAccount`), starting the Host on boot before Windows login.
  - Full Session 0 compatibility (unified data directory via `--data-dir`, conditional `NotifyIcon` in interactive sessions, and `Global\VibeHKTaskHost_SingleInstance` mutex).
- **Inline Device & Vibepollo Permission Management**:
  - Dedicated section displayed directly below the **Streaming · Vibepollo** card on the main dashboard.
  - Full Moonlight/Vibepollo client control without opening Vibepollo's UI: PIN pairing, enable/disable, disconnect active session, unpair, unpair all, and full permission editor (`perm` bitmask + `always_use_virtual_display`, `prefer_10bit_sdr`, `allow_sleep`, `allow_client_commands`, `requested_resolution_only`, `display_mode`).
  - Authenticated proxy endpoints for Web UI and mobile app: `POST /api/stream/clients/update` and `POST /api/stream/clients/unpair-all`.
- **Web UI & Device Fixes**:
  - Fixed `setInterval` calling `applyI18n()` every 2.5s and overwriting dynamic containers (What's New and Connected Devices stuck on `"Loading..."`).
  - Fixed duplicate local Host entries using fixed `host_local` ID and automatic startup deduplication.
  - Added `GET /favicon.ico` with the official embedded icon and dedicated SVG icons per device (`Apple Watch`, `iPad`, `iPhone`, `Vision Pro`, `Apple TV`, `Switch`, `ROG`, `Mac`, `Host PC`).

---

## [v0.0.3] — 2026-12-20

Update focused on a **zero-config** first-run experience: **VibeHKTask Host** now automatically provisions **Vibepollo** credentials during the Setup Wizard, detects system hardware to optimize streaming settings out of the box, and adds full multi-language support (**English**, **Español**, and **Português**).

### ✨ New & Improved

- **Automatic Vibepollo Credential Provisioning**:
  - Upon completing the Setup Wizard (`/api/setup/complete`) or logging in (`/api/auth/login`), the Host waits for the Vibepollo daemon (`WaitForVibepolloReady`), automatically creates the initial account via `POST /api/password` (`X-VibeHKTask-Bridge`) using the **same credentials as VibeHKTask** when no user exists yet, and mints the `apiToken` into `stream_config.json`.
  - Users can start streaming immediately without ever opening `https://127.0.0.1:47990`.
- **Hardware Detection & Auto-Optimization (`DetectAndOptimizeEnvironment`)**:
  - On first startup (tracked via `data\vibepollo_env_tuned.json` so future manual edits are preserved), detects GPU/VRAM (`Win32_VideoController` + `nvidia-smi`), CPU (`Win32_Processor`), RAM, and `Steam Streaming Speakers`.
  - Automatically tunes `vibepollo\config\sunshine.conf` for the detected hardware:
    - **NVIDIA**: `encoder = nvenc`, `nvenc_preset` (`4` for RTX 30/40/50 or >= 8 GB VRAM; `3` for lower-tier GPUs), `nvenc_latency_over_power = enabled`, and `hevc_mode = 3` when supported.
    - **AMD**: `encoder = amdvce`, `amd_usage = ultralowlatency`, `amd_rc = vbr_latency`, and `hevc_mode = 3`.
    - **Intel**: `encoder = quicksync`, `qsv_preset = medium`, and `hevc_mode = 3`.
    - **CPU / Audio**: `min_threads` scaled between 2 and 4 based on logical cores, and `virtual_sink = Steam Streaming Speakers` when detected.
  - Exposes `environmentProfile` in `GET /api/stream/status` and smoothly restarts the daemon if `sunshine.conf` was updated.
- **Full Localization (`PT-BR` / `EN` / `ES`)**:
  - Automatic detection from Windows/browser language with manual override on the **first screen of the Setup Wizard**, in the **Windows Installer**, in the **System Tray menu**, and in **Web UI Settings**.
- **Release & Dev Builds**:
  - Unified `v0.0.3` versioning across Host, Setup, MCP, and Web UI with both **Release** and **Dev** (`-Dev.exe` + `.pdb`) artifacts.

### 📦 Release Artifacts

- `VibeHKTaskHost-Setup.exe` — Release Installer (Host + Tray + Service + pre-configured Vibepollo).
- `VibeHKTaskHost.exe` — Standalone Release Host binary.
- `VibeHKTaskHost-Setup-Dev.exe` — Dev Installer (with PDB/DEBUG symbols for diagnostics).
- `VibeHKTaskHost-Dev.exe` — Standalone Dev Host binary (with PDB/DEBUG symbols).
- `vibepollo.zip` — Vibepollo engine bundle.

---

## [v0.0.2] — 2026-12-19

- **Full Bidirectional Clipboard (`/api/clipboard`)**: `GET` (with `?sinceSeq`) and `POST` supporting files up to 25 MB, PNG images up to 10 MB, and UTF-8 text up to 2 MB over a dedicated STA thread with `Cache-Control: no-store`.
- **Always-On Installer Reliability (`install_hktask_host.ps1`)**: Resolves port conflicts (`8765`/`8766`) by stopping legacy `HKTaskHost` instances and deploying the freshly compiled binary.

---

## [v0.0.1] — 2026-12-17

- Initial stable release of **VibeHKTask Host** with shielded `SudoVDA` virtual display (`EnforceVirtualDisplayExclusive`), seamless cross-device handoff (`resume_if_running`), `Winlogon`/`SendSAS` privileged input, 120 Hz+ uncoalesced mouse (`MOUSEEVENTF_MOVE_NOCOALESCE`), 10-bit PQ HDR + Live RTX HDR, real-time telemetry, SMTC/CoreAudio media control, and Remote Live Terminal.
