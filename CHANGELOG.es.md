# Changelog — VibeHKTask Host

> 🌐 **Idioma / Language:** [Português (BR)](CHANGELOG.md) · [English](CHANGELOG.en.md) · **Español**

## [v0.2.0] — 2026-12-29

Gran actualización con **Desbloqueo Remoto por Biometría (Face ID / Touch ID → Windows)**, **Soporte Completo para Apple Pencil (Normal y Pro) en Windows Ink de 6 ejes** y **Comprobación de Versiones Propia** en Vibepollo.

### ✨ Novedades y Mejoras

- **Desbloqueo Remoto por Biometría Híbrido (`VibeHKTaskCredProvider.dll` + `BiometricUnlockEngine.cs`)**:
  - **Custom Windows Credential Provider v2 (DLL COM x64)**: Registrado nativamente en `LogonUI.exe` (`CPUS_LOGON` y `CPUS_UNLOCK_WORKSTATION`), recibiendo credenciales mediante Named Pipe exclusivo para `NT AUTHORITY\SYSTEM` (`D:(A;;GA;;;SY)`).
  - **Autenticación Criptográfica Secure Enclave**: Verificación nativa **ECDSA P-256 SHA-256** (`ECDsaCng`), desafíos de un solo uso (TTL 30s), límite de intentos (bloqueo de 60s tras 5 fallos) y bóveda cifrada (`unlock_vault.dat`) con DPAPI `LocalMachine` + AES-256-CBC + HMAC-SHA256.
  - **Detección de Pantalla de Bloqueo y Fallback PIN**: Detección precisa de `unlocked`, `locked` y `pre_logon` más fallback automático `--winlogon-pin-helper` en `winsta0\Winlogon` para cuentas con solo Windows Hello PIN.
  - **Rutas Autenticadas (`Cache-Control: no-store`)**: `GET /api/system/lock-state`, `GET /api/unlock/status`, `POST /api/unlock/enroll`, `POST /api/unlock/revoke`, `POST /api/unlock/challenge`, `POST /api/unlock/verify` y campos `lockState`, `biometricUnlockReady`, `capabilities` en `GET /api/health`.
- **Protocolo Extendido Apple Pencil Pro (`VIBE_PEN_EXT_PACKET` `0x55000050`)**:
  - Añadido paquete retrocompatible de 44 bytes en **Vibepollo** (`pen_extended_protocol.h` + `input.cpp` + `platform/windows/input.cpp`), permitiendo enviar simultáneamente presión (`0..1024`), inclinación diagonal (`tiltX`/`tiltY`), **Barrel Roll** (`rollAngle` del Apple Pencil Pro), hover y flags extra a Windows Ink, manteniendo 100% de compatibilidad con `SS_PEN_PACKET` (`0x55000003`).
- **Actualizador Propio (`Thiefxhunter/VibeHKTask-Host`)**:
  - Reemplazada la comprobación de versiones de `Nonary/Vibepollo` en C++, CMake (`BUILD_VERSION=0.2.0`) y Web UIs v2/Legacy por `Thiefxhunter/VibeHKTask-Host` (`VibeHKTaskHost-Setup.exe`, `vibepollo.zip`, `VibeHKTaskHost.exe`).
  - Actualizado `install_hktask_host.ps1` para sincronizar automáticamente `dist\vibepollo\` y `VibeHKTaskCredProvider.dll` en instalaciones locales.

### 📦 Artefactos de la Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Desinstalador + Credential Provider COM DLL + Servicio + Drivers + Vibepollo `0.2.0`).
- `VibeHKTaskHost.exe` — Binario standalone Release del Host.
- `VibeHKTaskHost-Uninstall.exe` — Desinstalador standalone con limpieza de servicio y registro.
- `vibepollo.zip` — Paquete del motor Vibepollo (`0.2.0` + `VIBE_PEN_EXT_PACKET`).

---

## [v0.0.4] — 2026-12-21

Actualización enfocada en **inicio pre-logon al arrancar**, **gestión completa de dispositivos y permisos de Vibepollo** (tanto en la Web UI como vía API para la app móvil) y **correcciones de estabilidad en el panel web**.

### ✨ Novedades y Mejoras

- **Inicio Pre-Logon (Boot como `SYSTEM`)**:
  - El instalador (`VibeHKTaskHost-Setup.exe`) y `install_hktask_host.ps1` ahora registran la tarea programada con `BootTrigger` (`NT AUTHORITY\SYSTEM`, `ServiceAccount`), iniciando el Host antes del inicio de sesión en Windows.
  - Compatibilidad completa con Sesión 0 (carpeta de datos unificada vía `--data-dir`, `NotifyIcon` condicional en sesión interactiva y Mutex `Global\VibeHKTaskHost_SingleInstance`).
- **Gestión Inline de Dispositivos y Permisos Vibepollo**:
  - Sección dedicada directamente debajo de **Streaming · Vibepollo** en la página principal.
  - Control total de clientes Moonlight/Vibepollo sin abrir la UI de Vibepollo: emparejamiento por PIN, habilitar/deshabilitar, desconectar sesión activa, desvincular, desvincular todos y editor completo de permisos (`perm` bitmask + opciones de display/sesión).
  - Nuevas rutas proxy autenticadas para Web UI y app móvil: `POST /api/stream/clients/update` y `POST /api/stream/clients/unpair-all`.
- **Correcciones en la Web UI y Dispositivos**:
  - Corregido el bucle `setInterval` que ejecutaba `applyI18n()` cada 2,5s y sobrescribía contenedores dinámicos (Novedades y Dispositivos bloqueados en `"Cargando..."`).
  - Corregida la duplicación del Host local usando ID fijo `host_local` y deduplicación automática al iniciar.
  - Añadido `GET /favicon.ico` con el icono oficial incrustado e iconos SVG dedicados por dispositivo (`Apple Watch`, `iPad`, `iPhone`, `Vision Pro`, `Apple TV`, `Switch`, `ROG`, `Mac`, `Host PC`).

---

## [v0.0.3] — 2026-12-20

Actualización enfocada en una experiencia **zero-config** desde el primer inicio: **VibeHKTask Host** ahora aprovisiona automáticamente las credenciales de **Vibepollo** durante el asistente de configuración inicial, detecta el hardware del equipo para optimizar el streaming y añade soporte completo multilenguaje (**Español**, **English** y **Português**).

### ✨ Novedades y Mejoras

- **Aprovisionamiento Automático de Credenciales en Vibepollo**:
  - Al completar el Setup Wizard (`/api/setup/complete`) o iniciar sesión (`/api/auth/login`), el Host espera a que el daemon de Vibepollo responda (`WaitForVibepolloReady`), crea automáticamente la cuenta inicial vía `POST /api/password` (`X-VibeHKTask-Bridge`) con las **mismas credenciales de VibeHKTask** si aún no existe usuario, y genera el `apiToken` en `stream_config.json`.
  - El usuario puede empezar a transmitir de inmediato sin necesidad de abrir `https://127.0.0.1:47990`.
- **Detección de Hardware y Auto-Optimización (`DetectAndOptimizeEnvironment`)**:
  - En el primer inicio (controlado por `data\vibepollo_env_tuned.json` para respetar futuros ajustes manuales), detecta GPU/VRAM (`Win32_VideoController` + `nvidia-smi`), CPU (`Win32_Processor`), RAM y `Steam Streaming Speakers`.
  - Optimiza automáticamente `vibepollo\config\sunshine.conf` según el hardware detectado:
    - **NVIDIA**: `encoder = nvenc`, `nvenc_preset` (`4` para RTX 30/40/50 o >= 8 GB VRAM; `3` para GPUs más modestas), `nvenc_latency_over_power = enabled` y `hevc_mode = 3` cuando es compatible.
    - **AMD**: `encoder = amdvce`, `amd_usage = ultralowlatency`, `amd_rc = vbr_latency` y `hevc_mode = 3`.
    - **Intel**: `encoder = quicksync`, `qsv_preset = medium` y `hevc_mode = 3`.
    - **CPU / Audio**: `min_threads` ajustado entre 2 y 4 según los núcleos lógicos y `virtual_sink = Steam Streaming Speakers` cuando está disponible.
  - Expone `environmentProfile` en `GET /api/stream/status` y reinicia el daemon suavemente si `sunshine.conf` fue actualizado.
- **Localización Completa (`PT-BR` / `EN` / `ES`)**:
  - Detección automática según el idioma de Windows/navegador con selector manual en la **primera pantalla del Setup Wizard**, en el **Instalador de Windows**, en el **menú de la Bandeja del sistema** y en los **Ajustes de la Web UI**.
- **Compilaciones Release y Dev**:
  - Versionado unificado `v0.0.3` con artefactos **Release** y **Dev** (`-Dev.exe` + `.pdb`).

### 📦 Artefactos de la Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Bandeja + Servicio + Vibepollo preconfigurado).
- `VibeHKTaskHost.exe` — Binario standalone Release del Host.
- `VibeHKTaskHost-Setup-Dev.exe` — Instalador Dev (con símbolos PDB/DEBUG para diagnóstico).
- `VibeHKTaskHost-Dev.exe` — Binario standalone Dev del Host (con símbolos PDB/DEBUG).
- `vibepollo.zip` — Paquete del motor Vibepollo.

---

## [v0.0.2] — 2026-12-19

- **Portapapeles Bidireccional Completo (`/api/clipboard`)**: `GET` (con `?sinceSeq`) y `POST` con soporte para archivos de hasta 25 MB, imágenes PNG de hasta 10 MB y texto UTF-8 de hasta 2 MB en hilo STA dedicado con `Cache-Control: no-store`.
- **Fiabilidad del Instalador Always-On (`install_hktask_host.ps1`)**: Resuelve conflictos de puertos (`8765`/`8766`) deteniendo instancias heredadas `HKTaskHost`.

---

## [v0.0.1] — 2026-12-17

- Primera versión estable de **VibeHKTask Host** con pantalla virtual `SudoVDA` blindada (`EnforceVirtualDisplayExclusive`), handoff fluido entre dispositivos (`resume_if_running`), input privilegiado `Winlogon`/`SendSAS`, ratón a 120 Hz+ (`MOUSEEVENTF_MOVE_NOCOALESCE`), HDR 10-bit PQ + RTX HDR en vivo, telemetría en tiempo real, control multimedia SMTC/CoreAudio y Live Terminal remota.
