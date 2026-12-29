<p align="center">
  <img src="docs/banner.jpg" alt="VibeHKTask Host Banner" width="100%" />
</p>

<p align="center">
  <strong>🌐 Idioma / Language:</strong>
  <a href="README.md">Português (BR)</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.es.md"><strong>Español</strong></a>
</p>

<h1 align="center">VibeHKTask Host</h1>

<p align="center">
  <strong>Orquestador Windows Always-On de Streaming, Pantalla Virtual Blindada, Telemetría y Control Remoto para el ecosistema VibeHKTask</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.2.0-00d4ff?style=flat-square" alt="Version 0.2.0" />
  <img src="https://img.shields.io/badge/Platforms-Windows%2010%20%7C%20Windows%2011%20x64-blue?style=flat-square" alt="Windows 10 | Windows 11 x64" />
  <img src="https://img.shields.io/badge/Runtime-.NET%20Framework%204.x-7c3aed?style=flat-square" alt=".NET Framework 4.x" />
  <img src="https://img.shields.io/badge/Streaming-Vibepollo%20%2B%20SudoVDA%20%2B%20RTX%20HDR-10b981?style=flat-square" alt="Vibepollo + SudoVDA + RTX HDR" />
  <img src="https://img.shields.io/badge/Clients-iOS%20%7C%20iPadOS%20%7C%20macOS%20%7C%20visionOS-lightgrey?style=flat-square" alt="Apple Clients" />
</p>

---

## 🚀 ¿Qué diferencia a VibeHKTask Host del Vibepollo estándar?

Mientras **Vibepollo** (y **Sunshine**) funcionan únicamente como servidores de captura y transmisión de vídeo/audio, **VibeHKTask Host** añade una capa completa de **orquestación inteligente en Windows**, **blindaje de pantalla virtual**, **continuidad entre dispositivos** y **control remoto del sistema** diseñada específicamente para la app [VibeHKTask](https://github.com/Thiefxhunter/VibeHKTask-Releases).

| Característica | Vibepollo Estándar | VibeHKTask Host |
| :--- | :---: | :---: |
| **Configuración Zero-Config (auto-aprovisionamiento Vibepollo + auto-optimización GPU/CPU)** | ❌ | ✅ |
| **Multilenguaje Automático (`PT-BR` / `EN` / `ES`) en Instalador, Bandeja y Web UI** | ⚠️ | ✅ |
| **Portapapeles Bidireccional Completo (`/api/clipboard`: archivos, imágenes y texto)** | ❌ | ✅ |
| **Apagado blindado de monitores físicos** (`SetDisplayConfig` + watchdog anti-hotplug) | ❌ | ✅ |
| **Cambio fluido entre iPhone / iPad / Mac sin cerrar el juego** | ❌ | ✅ |
| **Reubicación automática de ventanas** a la pantalla virtual (`EnsureAppWindowOnPrimaryDisplay`) | ❌ | ✅ |
| **Input completo en Pantalla de Bloqueo (`Winlogon`)** + **`Ctrl+Alt+Del` (`SendSAS`)** + **Desbloqueo Face ID/Touch ID** | ⚠️ Parcial | ✅ |
| **Apple Pencil (Normal y Pro) Windows Ink 6 ejes** (Presión, Inclinación Diagonal, Barrel Roll y Hover `0x55000050`) | ❌ | ✅ |
| **Ratón a 120 Hz+ sin coalescencia** (`MOUSEEVENTF_MOVE_NOCOALESCE`) + **Arrastre (`left_down`/`left_up`)** | ❌ | ✅ |
| **NVIDIA RTX HDR en vivo validado por API** (`/api/stream/rtx_hdr/live`) | ❌ | ✅ |
| **Telemetría en tiempo real** (CPU, GPU, VRAM, Temp, FPS y app activa sin caché obsoleta) | ❌ | ✅ |
| **Descubrimiento UDP automático (`8764`) + HTTPS (`8765`) + Bandeja Always-On** | ❌ | ✅ |
| **Control Multimedia Windows (SMTC + CoreAudio) y Live Terminal Remota** | ❌ | ✅ |

---

## ✨ Características Exclusivas

### 🖥️ Pantalla Virtual Exclusiva Blindada (`SudoVDA`)
- **Aislamiento Real de Pantallas**: Al iniciar una transmisión, `EnforceVirtualDisplayExclusive` desactiva todos los monitores físicos mediante `SetDisplayConfig` (`--engine=v2`) y mantiene únicamente la pantalla virtual activa con la resolución exacta solicitada por el cliente.
- **Protección Anti-Hotplug**: Un watchdog continuo impide que monitores DisplayPort/HDMI se reactiven durante la partida. Al finalizar la sesión, la topología original de monitores se restaura automáticamente.
- **Reubicación Automática de Ventanas**: Los juegos que se abren en monitores físicos residuales se detectan y mueven automáticamente a la pantalla virtual principal (`EnsureAppWindowOnPrimaryDisplay`).

### 🔄 Continuidad Entre Dispositivos Sin Cerrar el Juego
- **Handoff Instantáneo**: Cambia de iPad a Mac (o iPhone) en mitad de la partida sin cerrar el juego.
- **Actualización Dinámica en `resume_if_running`**: El Host cierra sesiones antiguas bloqueadas (`DisconnectStaleSessionsIfActive`) y reajusta resolución, tasa de refresco (FPS) y modo HDR para el nuevo dispositivo.

### 🖱️ Input Privilegiado, Pantalla de Bloqueo y Trackpad 120 Hz
- **Desbloqueo Nativo de Windows**: Ratón, teclado, gestos táctiles y `Ctrl+Alt+Del` (`SendSAS`) funcionan directamente en la pantalla de bloqueo (`Winlogon`).
- **Movimiento Ultra-Fluido**: Inyección de ratón con `MOUSEEVENTF_MOVE_NOCOALESCE` para respuesta fiel a 120 Hz+.
- **Soporte Completo de Arrastrar y Soltar**: `POST /api/mouse` soporta `move`, `left`, `right`, `left_down` y `left_up` vía `SendInput`.

### 🌈 HDR 10-bit PQ y RTX HDR en Vivo
- **Pipeline 10-bit Real**: Activación automática de Windows HDR en la pantalla virtual con codificación HEVC 10-bit (`P010` / Rec.2020 PQ).
- **RTX HDR Bajo Demanda**: Control en vivo mediante `POST /api/stream/rtx_hdr/live` con validación real en el driver NVIDIA.

### 📊 Telemetría, Multimedia, Portapapeles y Administración Remota
- **Telemetría Unificada (`GET /api/telemetry` y `GET /api/stream/status`)**: CPU, GPU, VRAM, temperatura (`gpuTempC`), FPS y estado real del juego activo (`appRunning` / `appName`) sin caché obsoleta.
- **Portapapeles Bidireccional (`/api/clipboard`)**: Copia y pega archivos (hasta 25 MB), imágenes PNG (hasta 10 MB) y texto UTF-8 (hasta 2 MB) entre dispositivos Apple y Windows.
- **Audio Virtual y Multimedia**: Enrutamiento automático a `Steam Streaming Speakers` + control de medios Windows (SMTC) y volumen por aplicación (CoreAudio).
- **Web UI y Live Terminal**: Panel HTTPS local (`https://<host>:8765`) con terminal remota protegida por PIN (`PowerShell` / `CMD`), gestión de dispositivos emparejados y soporte multilenguaje (`PT-BR` / `EN` / `ES`).

---

## 📦 Descarga e Instalación

Visita la página de [**Releases**](https://github.com/Thiefxhunter/VibeHKTask-Host/releases) para descargar:

- **`VibeHKTaskHost-Setup.exe`** — Instalador completo Release (instala el Host Always-On en la bandeja del sistema, tarea programada privilegiada y el motor Vibepollo preconfigurado).
- **`VibeHKTaskHost.exe`** — Ejecutable standalone Release del Host.
- **`VibeHKTaskHost-Setup-Dev.exe`** / **`VibeHKTaskHost-Dev.exe`** — Compilaciones Dev con símbolos de depuración (`DEBUG` / `.pdb`) para diagnóstico avanzado.
- **`vibepollo.zip`** — Paquete del motor Vibepollo personalizado.

---

## ⚙️ Requisitos del Sistema

- **Windows 10 / 11 (x64)**
- **.NET Framework 4.x** (incluido en Windows)
- **GPU NVIDIA / AMD / Intel** (NVIDIA RTX recomendada para NVENC HEVC 10-bit y RTX HDR en vivo)
- **SudoVDA** (Virtual Display Driver) y **Steam Streaming Speakers** (audio virtual)

---

## 🙏 Créditos y Agradecimientos

**VibeHKTask Host** es posible gracias a la comunidad open-source y a los proyectos que forman la base de este ecosistema:

- **[Vibepollo](https://github.com/Nonary/Vibepollo)** / **[Apollo](https://github.com/ClassicOldSong/Apollo)** *(ClassicOldSong y colaboradores)* — por el fork enfocado en gestión de permisos, pantalla virtual automática y mejoras de baja latencia.
- **[Sunshine](https://github.com/LizardByte/Sunshine)** *(LizardByte y comunidad)* — por el servidor de streaming open-source multiplataforma.
- **[Moonlight Game Streaming Project](https://github.com/moonlight-stream)** — por el protocolo abierto y el ecosistema de clientes.
- **[SudoVDA (Virtual Display Driver)](https://github.com/SudoMaker/SudoVDA)** *(SudoMaker)* — por el driver de pantalla virtual de alto rendimiento con soporte para 120 Hz+ y HDR.
- **[ViGEmBus](https://github.com/nefarius/ViGEmBus)** / **`vhf-gamepad`** *(Nefarius y colaboradores)* — por la emulación fiable de mandos virtuales Xbox en Windows.
- **Steam Streaming Speakers** *(Valve)* — por el dispositivo de audio virtual aislado.
- **NVIDIA NVENC / RTX Video HDR y RTSS (RivaTuner Statistics Server)** — por la codificación 10-bit PQ, mejora HDR en tiempo real y telemetría de FPS/frametime.

---

<p align="center">
  Desarrollado para funcionar junto con la app <a href="https://github.com/Thiefxhunter/VibeHKTask-Releases"><strong>VibeHKTask</strong></a>
</p>
