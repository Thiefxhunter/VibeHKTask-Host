# Changelog — VibeHKTask Host

> 🌐 **Idioma / Language:** **Português (BR)** · [English](CHANGELOG.en.md) · [Español](CHANGELOG.es.md)

## [v0.2.0] — 2026-12-29

Grande atualização trazendo **Desbloqueio Remoto por Biometria (Face ID / Touch ID → Windows)**, **Suporte Completo ao Apple Pencil (Normal & Pro) com Windows Ink 6-eixos** e **Checagem de Versão Própria** do motor Vibepollo.

### ✨ Novidades & Melhorias

- **Desbloqueio Remoto por Biometria Híbrido (`VibeHKTaskCredProvider.dll` + `BiometricUnlockEngine.cs`)**:
  - **Custom Windows Credential Provider v2 (COM DLL x64)**: Registrado nativamente no `LogonUI.exe` (`CPUS_LOGON` e `CPUS_UNLOCK_WORKSTATION`), recebendo credenciais via Named Pipe com ACL exclusiva para `NT AUTHORITY\SYSTEM` (`D:(A;;GA;;;SY)`).
  - **Autenticação Criptográfica Secure Enclave**: Verificação **ECDSA P-256 SHA-256** nativa (`ECDsaCng`), challenges single-use (TTL 30s), rate limit progressivo (lockout de 60s após 5 falhas) e cofre cifrado (`unlock_vault.dat`) com DPAPI `LocalMachine` + AES-256-CBC + HMAC-SHA256.
  - **Detecção de Tela de Bloqueio & Fallback PIN**: Detecção precisa de `unlocked`, `locked` e `pre_logon`, além de fallback automático `--winlogon-pin-helper` em `winsta0\Winlogon` para contas configuradas apenas com Windows Hello PIN.
  - **Novas Rotas Autenticadas (`Cache-Control: no-store`)**: `GET /api/system/lock-state`, `GET /api/unlock/status`, `POST /api/unlock/enroll`, `POST /api/unlock/revoke`, `POST /api/unlock/challenge`, `POST /api/unlock/verify` e campos `lockState`, `biometricUnlockReady` e `capabilities` em `GET /api/health`.
- **Protocolo Estendido Apple Pencil Pro (`VIBE_PEN_EXT_PACKET` `0x55000050`)**:
  - Adicionado pacote retrocompatível de 44 bytes no **Vibepollo** (`pen_extended_protocol.h` + `input.cpp` + `platform/windows/input.cpp`), permitindo transmitir simultaneamente pressão (`0..1024`), inclinação diagonal (`tiltX`/`tiltY`), **Barrel Roll** (`rollAngle` do Apple Pencil Pro), hover e flags extras para o Windows Ink, preservando 100% de compatibilidade com `SS_PEN_PACKET` (`0x55000003`).
- **Updater Próprio (`Thiefxhunter/VibeHKTask-Host`)**:
  - Removida a checagem de versões do repositório `Nonary/Vibepollo` no C++, CMake (`BUILD_VERSION=0.2.0`) e nas Web UIs v2 e Legacy do Vibepollo, apontando todas as verificações e links de release para `Thiefxhunter/VibeHKTask-Host` (`VibeHKTaskHost-Setup.exe`, `vibepollo.zip`, `VibeHKTaskHost.exe`).
  - Atualizado `install_hktask_host.ps1` para sincronizar automaticamente `dist\vibepollo\` e `VibeHKTaskCredProvider.dll` na aplicação local.

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Desinstalador + Credential Provider COM DLL + Serviço + Drivers + Vibepollo `0.2.0`).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `VibeHKTaskHost-Uninstall.exe` — Desinstalador standalone com remoção limpa de serviços e registro.
- `vibepollo.zip` — Pacote do motor Vibepollo com `sunshine.exe` (`0.2.0` + `VIBE_PEN_EXT_PACKET`).

---

## [v0.1.1] — 2026-12-28

Correção definitiva das **travadas periódicas no streaming** (em especial em notebooks e instalações limpas com Windows 11 23H2+/26H2).

### 🐛 Correções & Melhorias

- **Correção de Loop de Reinicialização no WGC Direct Encoder (`Vibepollo/display_wgc.cpp` + `display.h`)**:
  - Corrigido o bug em que `display_wgc_ipc_vram_t::snapshot_direct()` não marcava o frame inicial como produzido, mantendo `!_last_cached_frame == true` e disparando `WGC produced no initial frame after 1000ms (desktop transition); requesting capture reinit` a cada ~2,5s quando a tela ficava parada — recriando captura e encoder `hevc_nvenc` continuamente.
  - Adicionado `_has_produced_frame` nos caminhos de cópia e direto do `WGC`.
- **Defaults de Captura Direta & Baixa Latência (`StreamingEngine.cs`)**:
  - `EnsureVirtualDisplayDefaults()` e `DetectAndOptimizeEnvironment()` agora aplicam `capture = ddx`, `dd_use_sunshine_virtual_display_driver = true`, `lan_encryption_mode = 0`, `fec_percentage = 20`, `nvenc_twopass = disabled`, `nvenc_spatial_aq = disabled` e `nvenc_realtime_hags = enabled` quando ausentes em `sunshine.conf`, preservando customizações existentes.

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Desinstalador + Serviço + Drivers + Vibepollo atualizado).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `VibeHKTaskHost-Uninstall.exe` — Desinstalador standalone com opção de preservar configurações.
- `vibepollo.zip` — Pacote do motor Vibepollo com `sunshine.exe` corrigido.

---

## [v0.1.0] — 2026-12-28

Release consolidada e autocontida do **VibeHKTask Host**, pronta para instalação limpa em qualquer PC ou notebook Windows.

### ✨ Novidades & Correções Consolidadas

- **Instalador Autocontido & Drivers Virtuais (`HKTaskHostSetup.cs`)**:
  - Confiança automática dos certificados `sudovda.cer` e `SunshineVirtualDisplayDriver.cer` (`Root` + `TrustedPublisher`), instalação do `SudoVDA`, `Sunshine Virtual Display Driver` (com fallback direto via `nefconc.exe` + `pnputil.exe`) e driver `vhf-gamepad`.
  - Criação confiável da tarefa agendada `VibeHKTaskHost` (`SYSTEM`) com gatilhos **`AtStartup` + `AtLogOn`** (`MultipleInstances IgnoreNew`).
  - Limpeza de reservas `urlacl` conflitantes (`8765–8775`) para alternância HTTP ↔ HTTPS sem bloqueios na LAN/Tailscale.
  - Ao concluir e clicar em **OK**, o Setup fecha automaticamente e abre o painel de configuração no navegador.
- **Desinstalador Integrado ao Windows (`VibeHKTaskHost-Uninstall.exe`)**:
  - Registro oficial em **Aplicativos Instalados** do Windows (`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\VibeHKTaskHost`).
  - Opção interativa (e silenciosa `--silent` / `--purge`) para **manter configurações, jogos, certificados SSL e dispositivos pareados** durante a desinstalação.
- **Inicialização, Display Exclusivo & Painel (`HKTaskHost.cs` + `StreamingEngine.cs`)**:
  - Ao clicar no atalho com o serviço `SYSTEM` já em execução, o app abre o painel web no navegador padrão em vez de encerrar em silêncio.
  - `EnsureVirtualDisplayDefaults()` garante `dd_activate_virtual_display = true`, `dd_configuration_option = ensure_only_display`, `dd_display_helper_engine = v2`, `virtual_display_mode = per_client` e `virtual_display_layout = exclusive` em `sunshine.conf`, desligando a tela física automaticamente ao conectar via `"Desktop"` ou jogos.
  - Incluído `assets/apps.json` no pacote `vibepollo.zip` e removidas todas as referências públicas a `"Trainers"`.

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Desinstalador + Serviço + Drivers + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `VibeHKTaskHost-Uninstall.exe` — Desinstalador standalone com opção de preservar configurações.
- `vibepollo.zip` — Pacote do motor Vibepollo.

---

## [v0.0.9] — 2026-12-28

Atualização focada em **desligamento automático da tela física ao conectar via Desktop/Streaming** em máquinas novas e **inicialização automática resiliente** (Boot + Logon).

### 🐛 Correções & Melhorias

- **Display Virtual Exclusivo em Instalações Limpas (`StreamingEngine.cs`)**:
  - Adicionado `EnsureVirtualDisplayDefaults()` na inicialização do `StreamingEngine`, garantindo automaticamente em `sunshine.conf` (quando ainda não definidos) os parâmetros `dd_activate_virtual_display = true`, `dd_configuration_option = ensure_only_display`, `dd_display_helper_engine = v2`, `virtual_display_mode = per_client` e `virtual_display_layout = exclusive`.
  - Corrige o cenário em que notebooks/PCs recém-instalados conectavam via `"Desktop"` sem desligar a tela física por falta dessas chaves no `sunshine.conf` inicial.
- **Inicialização Automática Dupla — Boot + Logon (`HKTaskHostSetup.cs` + `install_hktask_host.ps1`)**:
  - A tarefa agendada `VibeHKTaskHost` (`SYSTEM`) agora é registrada com gatilhos `AtStartup` e `AtLogOn` (com `MultipleInstances IgnoreNew`), garantindo início automático mesmo quando a Inicialização Rápida (*Fast Startup*) do Windows pula o `BootTrigger`.
- **Pacote Vibepollo Completo (`assets/apps.json`)**:
  - Incluído `assets/apps.json` em `vibepollo.zip` e `VibeHKTaskHost-Setup.exe` para inicialização limpa do Vibepollo sem dependência de migração prévia.

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Desinstalador + Serviço + Drivers + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `VibeHKTaskHost-Uninstall.exe` — Desinstalador standalone com opção de preservar configurações.
- `vibepollo.zip` — Pacote do motor Vibepollo.

---

## [v0.0.8] — 2026-12-28

Atualização consolidando as melhorias da `v0.0.7` com correção definitiva para **acessibilidade em rede (LAN/Tailscale) após ativar SSL**.

### 🐛 Correções & Melhorias

- **Eliminação de Conflito `HTTP.SYS` (`urlacl`) ao Alternar HTTP ↔ HTTPS (`HKTaskHostSetup.cs`)**:
  - Removida a criação de reservas `netsh http add urlacl` na instalação (desnecessária para o serviço `SYSTEM` e que causava conflito `ERROR_ALREADY_EXISTS` em `https://+:8765/` quando havia reserva `http://+:8765/`).
  - O instalador agora limpa eventuais reservas `urlacl` residuais (`8765–8775`) durante a instalação.
- **Fallback Localhost Restrito a `AccessDenied` (`HKTaskHost.cs`)**:
  - `StartServer()` só ativa o fallback `127.0.0.1:<porta>` quando o erro do `HttpListener` é `ErrorCode == 5` (`AccessDenied`), preservando o `portShift` normal (`+:<porta>`) em caso de conflito de porta e registrando corretamente no log o endereço vinculado.
- **Melhorias herdadas da `v0.0.7`**:
  - Registro confiável da tarefa agendada `VibeHKTaskHost` (`SYSTEM`) via `Register-ScheduledTask` (`-EncodedCommand`), `UnhandledException` / `try/catch` no `Main()` gravando erros fatais em `vibehktask_host.log`, desinstalador dedicado `VibeHKTaskHost-Uninstall.exe` integrado ao Windows e instalação dos drivers `SudoVDA` / `Sunshine Virtual Display`.

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Desinstalador + Serviço + Drivers + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `VibeHKTaskHost-Uninstall.exe` — Desinstalador standalone com opção de preservar configurações.
- `vibepollo.zip` — Pacote do motor Vibepollo.

---

## [v0.0.7] — 2026-12-28

Atualização crítica corrigindo o erro `Acesso negado` no `HttpListener` (`StartServer()`) em máquinas recém-instaladas.

### 🐛 Correções & Melhorias

- **Registro da Tarefa Agendada & `urlacl` no Instalador (`HKTaskHostSetup.cs`)**:
  - Substituída a importação XML do `schtasks` pelo registro direto via `Register-ScheduledTask` (`-EncodedCommand`), garantindo criação confiável da tarefa `VibeHKTaskHost` (`SYSTEM`) em qualquer idioma do Windows.
  - Adicionada reserva `netsh http add urlacl` (`http://+:<porta>/` e `https://+:<porta>/` com SDDL universal `D:(A;;GX;;;WD)`) para portas `8765–8775`, eliminando `Acesso negado` mesmo quando executado sem privilégios de Administrador.
- **Fallback Localhost & Log de Crash na Inicialização (`HKTaskHost.cs`)**:
  - `StartServer()` agora faz fallback automático para `127.0.0.1:<porta>` se `+:<porta>` retornar `Acesso negado`, evitando que o Host feche na inicialização.
  - Adicionados `UnhandledException` e `try/catch` em `Main()` gravando erros fatais em `vibehktask_host.log` e exibindo alerta em sessão interativa.

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Desinstalador + Serviço + Drivers + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `VibeHKTaskHost-Uninstall.exe` — Desinstalador standalone com opção de preservar configurações.
- `vibepollo.zip` — Pacote do motor Vibepollo.

---

## [v0.0.6] — 2026-12-28

Atualização focada em **experiência de instalação autocontida**, **drivers de display virtual no `Setup.exe`** e **abertura direta do painel web**.

### 🐛 Correções & Melhorias

- **Abertura do App Quando Serviço `SYSTEM` Já Está Rodando (`HKTaskHost.cs`)**:
  - Corrigido o comportamento em que clicar no atalho `VibeHKTask Host` ou executar `VibeHKTaskHost.exe` abria e fechava imediatamente em silêncio devido ao mutex global (`Global\VibeHKTaskHost_SingleInstance`) já estar ocupado pela tarefa Always-On (`SYSTEM`).
  - Agora, ao detectar a instância em execução, o executável consulta a porta/protocolo ativos (`/api/health`) e abre automaticamente o painel web no navegador padrão.
- **Setup Autocontido, Drivers Virtuais & Desinstalador Integrado ao Windows (`HKTaskHostSetup.cs` + `HKTaskHostUninstall.cs`)**:
  - Adicionada ao `VibeHKTaskHost-Setup.exe` a instalação automática dos drivers de display virtual **`SudoVDA`** (`drivers\sudovda\install.ps1` + chaves `HKLM\SOFTWARE\SudoMaker\SudoVDA`) e **`Sunshine Virtual Display`** (`drivers\sunshine\install.ps1` + camada Vulkan HDR) em modo `-InstallerBestEffort`, além do driver `vhf-gamepad`.
  - Ao concluir a instalação e clicar em **OK**, o instalador fecha automaticamente a janela do Setup e abre o navegador diretamente na URL do painel de configuração.
  - Gerado o binário dedicado **`VibeHKTaskHost-Uninstall.exe`** e registrado o app em **Aplicativos Instalados** do Windows (`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\VibeHKTaskHost`), com opção de **manter configurações, jogos, certificados SSL e dispositivos pareados** durante a desinstalação.

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Desinstalador + Serviço + Drivers + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `VibeHKTaskHost-Uninstall.exe` — Desinstalador standalone com opção de preservar configurações.
- `vibepollo.zip` — Pacote do motor Vibepollo.

---

## [v0.0.5] — 2026-12-22

Atualização focada em **estabilidade de vídeo no display virtual `SudoVDA`** após desbloqueio do Windows e **bloqueio de estação de trabalho compatível com Sessão 0**.

### 🐛 Correções & Melhorias

- **Display Virtual `SudoVDA` (Tela Preta Pós-Desbloqueio & Vídeo Travado / Só Áudio)**:
  - Corrigido o problema em que o stream ficava com **tela preta** após desbloquear o Windows ou apresentava **vídeo travado apenas com áudio** durante a transição de sessão/display virtual.
  - Garantida a reaplicação/restauração consistente da topologia e captura no `SudoVDA` sem quebrar a exclusividade do display virtual (`EnforceVirtualDisplayExclusive`).
- **Bloqueio de PC em Sessão 0 (`LockActiveWorkStation`)**:
  - Corrigida a ação de bloqueio da estação de trabalho quando o Host roda como serviço pré-logon em Sessão 0 (`NT AUTHORITY\SYSTEM`): agora `LockActiveWorkStation` identifica a sessão ativa do usuário e executa o bloqueio no contexto correto (em vez de falhar silenciosamente na Sessão 0).

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Serviço + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `vibepollo.zip` — Pacote do motor Vibepollo.

---

## [v0.0.4] — 2026-12-21

Atualização focada em **acesso pré-logon**, **gerenciamento completo de dispositivos e permissões do Vibepollo** (tanto na Web UI quanto via API para o app mobile) e **correções de estabilidade no painel web**.

### ✨ Novidades & Melhorias

- **Inicialização Pré-Logon (Boot como `SYSTEM`)**:
  - O instalador (`VibeHKTaskHost-Setup.exe`) e `install_hktask_host.ps1` agora registram a tarefa agendada com `BootTrigger` (`NT AUTHORITY\SYSTEM`, `ServiceAccount`), iniciando o Host automaticamente ao ligar o PC antes mesmo do login no Windows.
  - Compatibilidade completa com Sessão 0 (pasta de dados unificada via `--data-dir`, `NotifyIcon` condicional em sessão interativa e Mutex `Global\VibeHKTaskHost_SingleInstance`).
- **Gerenciamento Inline de Dispositivos & Permissões Vibepollo**:
  - Seção dedicada exibida diretamente abaixo do card **Streaming · Vibepollo** na página principal.
  - Controle completo de clientes Moonlight/Vibepollo sem abrir a UI do Vibepollo: pareamento por PIN, habilitar/desabilitar, desconectar sessão ativa, desparear, desparear todos e editor completo de permissões (`perm` bitmask de ações/input/operações + `always_use_virtual_display`, `prefer_10bit_sdr`, `allow_sleep`, `allow_client_commands`, `requested_resolution_only`, `display_mode`).
  - Novas rotas proxy autenticadas para Web UI e app mobile: `POST /api/stream/clients/update` e `POST /api/stream/clients/unpair-all` (contrato atualizado em `Agents-Repo/handoff/host-to-app.json`).
- **Correções na Web UI & Dispositivos**:
  - Corrigido o loop `setInterval` que chamava `applyI18n()` a cada 2,5s e sobrescrevia containers dinâmicos (telas de **Novidades** e **Dispositivos** presas em `"Carregando..."`).
  - Corrigida a duplicação do Host local (`KING-PC (Host)` aparecendo múltiplas vezes por IP/UA diferente) usando ID fixo `host_local` e deduplicação automática na inicialização.
  - Adicionado `GET /favicon.ico` com o ícone oficial embutido e ícones SVG dedicados por dispositivo (`Apple Watch`, `iPad`, `iPhone`, `Vision Pro`, `Apple TV`, `Switch`, `ROG`, `Mac`, `Host PC`).

### 📦 Artefatos da Release

- `VibeHKTaskHost-Setup.exe` — Instalador Release (Host + Serviço + Vibepollo pré-configurado).
- `VibeHKTaskHost.exe` — Binário standalone Release do Host.
- `vibepollo.zip` — Pacote do motor Vibepollo.

---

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
