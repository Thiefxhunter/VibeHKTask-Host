# Changelog — VibeHKTask Host

> 🌐 **Idioma / Language:** **Português (BR)** · [English](CHANGELOG.en.md) · [Español](CHANGELOG.es.md)

## [v0.0.3] — 2026-12-20

Atualização focada em experiência **zero-config** no primeiro uso: o **VibeHKTask Host** passa a provisionar automaticamente as credenciais do **Vibepollo** durante o Setup Wizard e a detectar o hardware da máquina para otimizar o streaming sem que o usuário precise abrir a Web UI do Vibepollo.

### ✨ Novidades & Melhorias

- **Auto-Provisionamento de Credenciais no Setup Inicial**:
  - Ao concluir o Setup Wizard (`/api/setup/complete`) ou efetuar login (`/api/auth/login`), o Host aguarda o daemon do Vibepollo subir (`WaitForVibepolloReady`), cria automaticamente a conta inicial via `POST /api/password` (`X-VibeHKTask-Bridge`) com as **mesmas credenciais do VibeHKTask** caso ainda não exista usuário configurado, e gera o `apiToken` em `stream_config.json`.
  - O usuário final sai usando o streaming imediatamente sem precisar acessar `https://127.0.0.1:47990`.
- **Detecção de Ambiente & Auto-Otimização de Hardware (`DetectAndOptimizeEnvironment`)**:
  - Na primeira inicialização (controlada por `data\vibepollo_env_tuned.json` para preservar ajustes manuais futuros), detecta GPU/VRAM (`Win32_VideoController` + `nvidia-smi`), CPU (`Win32_Processor`), RAM e `Steam Streaming Speakers`.
  - Otimiza automaticamente o `vibepollo\config\sunshine.conf` para o cenário detectado:
    - **NVIDIA**: `encoder = nvenc`, `nvenc_preset` (`4` para RTX 30/40/50 ou >= 8 GB VRAM; `3` para GPUs mais modestas), `nvenc_latency_over_power = enabled` e `hevc_mode = 3` quando suportado.
    - **AMD**: `encoder = amdvce`, `amd_usage = ultralowlatency`, `amd_rc = vbr_latency` e `hevc_mode = 3`.
    - **Intel**: `encoder = quicksync`, `qsv_preset = medium` e `hevc_mode = 3`.
    - **CPU / Áudio**: `min_threads` ajustado entre 2 e 4 conforme núcleos lógicos e `virtual_sink = Steam Streaming Speakers` quando detectado.
  - Expõe `environmentProfile` em `GET /api/stream/status` e reinicia o daemon suavemente caso o `sunshine.conf` seja atualizado.
- **Setup Wizard Guiado & Builds Release + Dev**:
  - Interface de setup atualizada (`WebUiRenderer.cs`) informando o provisionamento automático e a otimização de hardware.
  - **Localização Completa (`PT-BR` / `EN` / `ES`)**: detecção automática pelo idioma do sistema/navegador com seletor de override na primeira tela do Setup Wizard, no Instalador Windows, no menu da Bandeja e nos Ajustes da Web UI.
  - Versionamento atualizado para `v0.0.3` com artefatos **Release** e **Dev** (`VibeHKTaskHost-Setup-Dev.exe` / `VibeHKTaskHost-Dev.exe`).

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Tray + Serviço + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `VibeHKTaskHost-Setup-Dev.exe` — Instalador Dev (com símbolos PDB/DEBUG habilitados para diagnóstico).
- `VibeHKTaskHost-Dev.exe` — Binário standalone Dev do Host (com símbolos PDB/DEBUG).
- `vibepollo.zip` — Pacote do motor Vibepollo.

---

## [v0.0.2] — 2026-12-19

Atualização focada em transferência bidirecional de área de transferência entre dispositivos Apple e Windows, confiabilidade do instalador Always-On e correção de conflito de instâncias.

### ✨ Novidades & Melhorias

- **Clipboard Bidirecional Completo (`/api/clipboard`)**:
  - Suporte a `GET /api/clipboard` (com polling leve via `?sinceSeq=<uint>`) e `POST /api/clipboard`, protegidos por autenticação Bearer/sessão e com `Cache-Control: no-store`.
  - **Todo tipo de arquivo**: cópia e cola bidirecional de arquivos de qualquer formato (`CF_HDROP` / `FileDropList` até 25 MB total) com sanitização contra path traversal e staging isolado em `%TEMP%\VibeHKTaskClipboard\`.
  - **Imagens & Texto**: suporte a imagens PNG em Base64 (até 10 MB) e texto UTF-8 (até 2 MB).
  - **Estabilidade Windows**: execução em thread **STA** dedicada com retries para `ExternalException`, `JavaScriptSerializer` com `MaxJsonLength = 64 MB` e rastreamento de sequência (`GetClipboardSequenceNumber`) para evitar loop de eco.
- **Correção do Instalador Always-On (`install_hktask_host.ps1`)**:
  - Corrige conflito de porta (`8765`/`8766`) encerrando instâncias legadas (`HKTaskHost`) e desabilitando a tarefa agendada antiga.
  - Copia automaticamente o `VibeHKTaskHost.exe` recém-compilado para `%LOCALAPPDATA%\VibeHKTaskHost\` antes de iniciar a tarefa `VibeHKTaskHost`.
- **Versionamento Unificado (`v0.0.2`)**:
  - Versão atualizada em `HKTaskHost`, `HKTaskHostSetup`, `McpAndAiEngine` e `WebUiRenderer`.

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador completo (Host + Tray + Serviço + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone do Host.
- `vibepollo.zip` — Pacote do motor Vibepollo.

---

## [v0.0.1] — 2026-12-17

Primeira release estável do **VibeHKTask Host** — o daemon e orquestrador Windows projetado para integrar o núcleo **Vibepollo** ao ecossistema **VibeHKTask** (iOS, iPadOS, macOS e visionOS) com controle exclusivo de display virtual, input privilegiado, telemetria em tempo real e troca contínua entre dispositivos.

### ✨ Recursos Exclusivos em Relação ao Vibepollo Padrão

- **Display Virtual Exclusivo Blindado (`EnforceVirtualDisplayExclusive` + `--engine=v2`)**:
  - Força o desligamento automático de todos os monitores físicos via `SetDisplayConfig` durante sessões de streaming, mantendo apenas o display virtual `SudoVDA` ativo.
  - Monitoramento contínuo em background que impede que hotplugs DisplayPort/HDMI reativem telas físicas no meio do jogo, restaurando automaticamente a topologia original ao encerrar o stream.
- **Resolução Nativa Dinâmica & Troca Suave Entre Dispositivos**:
  - Ajuste exato da resolução, taxa de atualização (FPS) e HDR do display virtual para o dispositivo conectado (iPhone, iPad Pro 4:3, Mac, Apple Vision Pro).
  - `DisconnectStaleSessionsIfActive` + refresh automático do display virtual em `resume_if_running`: permite alternar de um iPad para um Mac (ou iPhone) mantendo o jogo aberto, readequando a resolução e a taxa de quadros do novo cliente sem encerrar a partida.
- **Realocação Automática de Janela (`EnsureAppWindowOnPrimaryDisplay`)**:
  - Detecta janelas de jogos que abriram em monitores físicos residuais e as move automaticamente para o display virtual principal.
- **Input Privilegiado em Tela de Bloqueio (`Winlogon`) & Mouse de Alta Precisão**:
  - Suporte completo a mouse, teclado, gestos de trackpad, rolagem e `Ctrl+Alt+Del` (`SendSAS`) diretamente na tela de bloqueio do Windows.
  - Captura e injeção de mouse em **120 Hz+** com `MOUSEEVENTF_MOVE_NOCOALESCE` para máxima fluidez sem perda de micro-movimentos.
  - Rota `POST /api/mouse` estendida com `op=left_down` e `op=left_up` (`SendInput`), permitindo segurar e arrastar janelas pelo Trackpad Remoto.
- **HDR 10-bit PQ & RTX HDR Ao Vivo Validado**:
  - Ativação automática do Windows HDR 10-bit no display virtual e transmissão HEVC 10-bit (`P010` / Rec.2020 PQ).
  - Endpoint `POST /api/stream/rtx_hdr/live` que aplica e valida o filtro NVIDIA RTX HDR em tempo real no display virtual ativo.
- **Áudio Virtual Confiável**:
  - Roteamento automático para `Steam Streaming Speakers` com decodificação Opus de baixa latência (frames de 5 ms).
- **Telemetria Real-Time & Status Sem Cache**:
  - Endpoint `GET /api/telemetry` e `GET /api/stream/status` com leitura em tempo real de CPU, GPU, VRAM, temperatura (`gpuTempC`), FPS e estado real do app em execução (`appRunning` / `appName`) sem cache obsoleto.
- **Controle de Mídia Windows & Terminal Remoto**:
  - Integração nativa com Windows SMTC e CoreAudio para controle de mídia e volume por sessão.
  - Live Terminal Remoto (`PowerShell` / `CMD`) protegido por PIN na Web UI.
  - Descoberta automática na rede local via UDP (`8764`) e API/Web UI segura em HTTPS (`8765`).

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador completo (Host + Tray + Serviço + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone do Host.
- `vibepollo.zip` — Pacote do motor Vibepollo compilado com todas as correções de input, HDR, socket (`WSASendMsg`) e display virtual.
