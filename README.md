<p align="center">
  <img src="docs/banner.jpg" alt="VibeHKTask Host Banner" width="100%" />
</p>

<p align="center">
  <strong>🌐 Idioma / Language:</strong>
  <a href="README.md"><strong>Português (BR)</strong></a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.es.md">Español</a>
</p>

<h1 align="center">VibeHKTask Host</h1>

<p align="center">
  <strong>Orquestrador Windows Always-On de Streaming, Display Virtual Blindado, Telemetria e Controle Remoto para o ecossistema VibeHKTask</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.2.0-00d4ff?style=flat-square" alt="Version 0.2.0" />
  <img src="https://img.shields.io/badge/Platforms-Windows%2010%20%7C%20Windows%2011%20x64-blue?style=flat-square" alt="Windows 10 | Windows 11 x64" />
  <img src="https://img.shields.io/badge/Runtime-.NET%20Framework%204.x-7c3aed?style=flat-square" alt=".NET Framework 4.x" />
  <img src="https://img.shields.io/badge/Streaming-Vibepollo%20%2B%20SudoVDA%20%2B%20RTX%20HDR-10b981?style=flat-square" alt="Vibepollo + SudoVDA + RTX HDR" />
  <img src="https://img.shields.io/badge/Clients-iOS%20%7C%20iPadOS%20%7C%20macOS%20%7C%20visionOS-lightgrey?style=flat-square" alt="Apple Clients" />
</p>

---

## 🚀 O que torna o VibeHKTask Host diferente do Vibepollo padrão?

Enquanto o **Vibepollo** (e o **Sunshine**) atuam apenas como servidor de captura e transmissão de vídeo/áudio, o **VibeHKTask Host** adiciona uma camada completa de **orquestração inteligente do Windows**, **blindagem de display virtual**, **continuidade entre dispositivos** e **controle remoto de sistema** projetada especificamente para o aplicativo [VibeHKTask](https://github.com/Thiefxhunter/VibeHKTask-Releases).

| Recurso | Vibepollo Padrão | VibeHKTask Host |
| :--- | :---: | :---: |
| **Setup Zero-Config (auto-provisionamento Vibepollo + auto-otimização de GPU/CPU)** | ❌ | ✅ |
| **Multilíngue Automático (`PT-BR` / `EN` / `ES`) no Instalador, Tray & Web UI** | ⚠️ | ✅ |
| **Clipboard Bidirecional Completo (`/api/clipboard`: arquivos, imagens e texto)** | ❌ | ✅ |
| **Desligamento blindado de monitores físicos** (`SetDisplayConfig` + watchdog anti-hotplug) | ❌ | ✅ |
| **Troca suave entre iPhone / iPad / Mac sem fechar o jogo** (reconfigura resolução/FPS/HDR ao vivo) | ❌ | ✅ |
| **Realocação automática de janelas** para o display virtual (`EnsureAppWindowOnPrimaryDisplay`) | ❌ | ✅ |
| **Input completo na Tela de Bloqueio (`Winlogon`)** + **`Ctrl+Alt+Del` (`SendSAS`)** + **Desbloqueio por Face ID/Touch ID** | ⚠️ Parcial | ✅ |
| **Apple Pencil (Normal & Pro) 6-eixos Windows Ink** (Pressão, Tilt Diagonal, Barrel Roll & Hover `0x55000050`) | ❌ | ✅ |
| **Mouse 120 Hz+ sem coalescência** (`MOUSEEVENTF_MOVE_NOCOALESCE`) + **Drag (`left_down`/`left_up`)** | ❌ | ✅ |
| **NVIDIA RTX HDR Ao Vivo validado via API** (`/api/stream/rtx_hdr/live`) | ❌ | ✅ |
| **Telemetria em tempo real** (CPU, GPU, VRAM, Temp, FPS e app ativo sem cache) | ❌ | ✅ |
| **Descoberta UDP automática (`8764`) + HTTPS (`8765`) + Tray Always-On** | ❌ | ✅ |
| **Controle de Mídia Windows (SMTC + CoreAudio) & Live Terminal Remoto** | ❌ | ✅ |

---

## ✨ Recursos Exclusivos

### 🖥️ Display Virtual Exclusivo Blindado (`SudoVDA`)
- **Isolamento Real de Telas**: Ao iniciar um stream, o `EnforceVirtualDisplayExclusive` desativa todos os monitores físicos via `SetDisplayConfig` (`--engine=v2`) e mantém apenas o display virtual ativo na resolução exata solicitada pelo cliente (ex.: `2752x2064` 4:3 no iPad Pro, `2560x1600` no MacBook, ou resolução nativa no iPhone).
- **Proteção Anti-Hotplug**: Um watchdog contínuo impede que monitores DisplayPort/HDMI religuem sozinhos durante o jogo. Ao encerrar a sessão, a topologia original de monitores é restaurada automaticamente.
- **Realocação Automática de Janela**: Jogos que insistem em abrir em outro monitor são detectados e movidos automaticamente para o display virtual principal (`EnsureAppWindowOnPrimaryDisplay`).

### 🔄 Continuidade Entre Dispositivos Sem Fechar o Jogo
- **Handoff Instantâneo**: Troque do iPad para o Mac (ou iPhone) no meio da partida sem precisar encerrar o jogo.
- **Refresh Dinâmico no `resume_if_running`**: O Host encerra sessões antigas presas (`DisconnectStaleSessionsIfActive`) e reajusta resolução, taxa de atualização (FPS) e modo HDR do display virtual para o novo dispositivo conectado.

### 🖱️ Input Privilegiado, Tela de Bloqueio, Biometria e Apple Pencil Pro
- **Desbloqueio Remoto por Biometria (Face ID / Touch ID)**: Credential Provider v2 nativo (`VibeHKTaskCredProvider.dll`) integrado ao `LogonUI` + autenticação ECDSA P-256 no Secure Enclave do iPhone/iPad + fallback para Windows Hello PIN (`winsta0\Winlogon`).
- **Apple Pencil (Normal & Pro) em Windows Ink 6-eixos**: Extensão retrocompatível `VIBE_PEN_EXT_PACKET` (`0x55000050`) com pressão (`0..1024`), inclinação diagonal (`tiltX`/`tiltY`), Barrel Roll (`rollAngle`) e hover simultâneos.
- **Desbloqueio Nativo do Windows**: Mouse, teclado, toques e `Ctrl+Alt+Del` (`SendSAS`) funcionam diretamente na tela de bloqueio (`Winlogon`).
- **Movimentação Ultra-Fluida**: Injeção de mouse com `MOUSEEVENTF_MOVE_NOCOALESCE` para resposta fiel em 120 Hz+.
- **Suporte Completo a Arrastar e Soltar**: A rota `POST /api/mouse` suporta `move`, `left`, `right`, `left_down` e `left_up` via `SendInput`, permitindo segurar e arrastar janelas pelo Trackpad Remoto.

### 🌈 HDR 10-bit PQ & RTX HDR Ao Vivo
- **Pipeline 10-bit Real**: Ativação automática do Windows HDR no display virtual com encoding HEVC 10-bit (`P010` / Rec.2020 PQ).
- **RTX HDR Sob Demanda**: Controle ao vivo via `POST /api/stream/rtx_hdr/live` com validação real de aplicação no driver NVIDIA e no display virtual ativo.

### 📊 Telemetria, Mídia e Administração Remota
- **Telemetria Unificada (`GET /api/telemetry` & `GET /api/stream/status`)**: CPU, GPU, VRAM, temperatura (`gpuTempC`), FPS e status real do jogo ativo (`appRunning` / `appName`) sem cache obsoleto, garantindo que o botão **Retomar Stream** sempre aponte para o aplicativo correto.
- **Áudio Virtual & Mídia**: Redirecionamento automático para `Steam Streaming Speakers` + controle completo de mídia do Windows (SMTC) e volume por aplicativo (CoreAudio).
- **Web UI, Live Terminal & Gerenciamento Completo**: Painel HTTPS local (`https://<host>:8765`) com favicon oficial, terminal remoto (`PowerShell` / `CMD`), inicialização pré-logon (Boot como `SYSTEM`) e gerenciamento inline de clientes/permissões Vibepollo e dispositivos pareados.

---

## 📦 Download e Instalação

Acesse a página de [**Releases**](https://github.com/Thiefxhunter/VibeHKTask-Host/releases) para baixar:

- **`VibeHKTaskHost-Setup.exe`** — Instalador completo Release (instala o Host Always-On na bandeja do sistema, tarefa agendada privilegiada e o motor Vibepollo pré-configurado).
- **`VibeHKTaskHost.exe`** — Executável standalone Release do Host.
- **`VibeHKTaskHost-Setup-Dev.exe`** / **`VibeHKTaskHost-Dev.exe`** — Builds Dev com símbolos de depuração (`DEBUG` / `.pdb`) para diagnóstico avançado.
- **`vibepollo.zip`** — Pacote do motor Vibepollo customizado.

---

## ⚙️ Requisitos do Sistema

- **Windows 10 / 11 (x64)**
- **.NET Framework 4.x** (nativo no Windows)
- **GPU NVIDIA** (para encoding NVENC HEVC 10-bit e RTX HDR ao vivo)
- **SudoVDA** (Virtual Display Driver) e **Steam Streaming Speakers** (áudio virtual)

---

## 🙏 Créditos & Agradecimentos

O **VibeHKTask Host** só é possível graças ao trabalho incrível da comunidade open-source e dos projetos que formam a base deste ecossistema:

- **[Vibepollo](https://github.com/Nonary/Vibepollo)** / **[Apollo](https://github.com/ClassicOldSong/Apollo)** *(ClassicOldSong & contribuidores)* — pelo fork revolucionário focado em gerenciamento de permissões, display virtual automático e melhorias contínuas de streaming em baixa latência.
- **[Sunshine](https://github.com/LizardByte/Sunshine)** *(LizardByte & comunidade)* — pelo servidor de streaming open-source multiplataforma que serve de fundação para todo o pipeline de captura, áudio e input.
- **[Moonlight Game Streaming Project](https://github.com/moonlight-stream)** — pelo protocolo aberto e pela base de clientes que tornam possível jogar remotamente com latência mínima.
- **[SudoVDA (Virtual Display Driver)](https://github.com/SudoMaker/SudoVDA)** *(SudoMaker)* — pelo driver de display virtual de alta performance com suporte a resoluções customizadas, altas taxas de atualização (120 Hz+) e HDR.
- **[ViGEmBus](https://github.com/nefarius/ViGEmBus)** / **`vhf-gamepad`** *(Nefarius & contribuidores)* — pela emulação confiável de controles virtuais Xbox no Windows.
- **Steam Streaming Speakers** *(Valve)* — pelo dispositivo de áudio virtual utilizado para captura limpa e isolada do som do sistema.
- **NVIDIA NVENC / RTX Video HDR & RTSS (RivaTuner Statistics Server)** — pelas tecnologias de codificação 10-bit PQ, aprimoramento HDR em tempo real e telemetria precisa de FPS/frametime.

---

<p align="center">
  Desenvolvido para rodar em conjunto com o app <a href="https://github.com/Thiefxhunter/VibeHKTask-Releases"><strong>VibeHKTask</strong></a>
</p>
