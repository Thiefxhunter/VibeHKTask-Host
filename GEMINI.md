# VibeHKTask-Host — Regras & Fatos Estáveis

> **Regra de ouro**: Economia máxima de tokens e zero retrabalho. Leia este arquivo primeiro, use `.agents/skills/` sob demanda e nunca redescubra caminhos ou comandos.

## Mapa de Diretórios (Host Windows)

- **Workspace de Releases/Docs** (`origin`: `Thiefxhunter/VibeHKTask-Host`):
  `c:\Users\thief\iCloudDrive\Apps\VibeHKTask-Host` (`README.md`, `CHANGELOG.md`, `docs/banner.jpg`, `.agents/`)
- **Código-fonte .NET Host** (.NET Framework 4.x / C# via `csc.exe`, sem `.sln`/`.csproj`):
  `C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\HKTask-Host`
  - Core: `HKTaskHost.cs`, `StreamingEngine.cs`, `TelemetryEngine.cs`, `MemoryEngine.cs`, `MediaEngine.cs`, `TerminalEngine.cs`, `McpAndAiEngine.cs`, `AuthAndConfigEngine.cs`, `SslManager.cs`, `NetworkDiscoveryEngine.cs`, `NotificationEngine.cs`, `ClipboardEngine.cs`, `WebUiRenderer.cs`, `HKTaskHostSetup.cs`, `HKTaskHostUninstall.cs`
  - Saída (`dist\`): `VibeHKTaskHost.exe`, `VibeHKTaskHost-Uninstall.exe`, `VibeHKTaskHost-Setup.exe`, `vibepollo.zip`, `vibepollo\sunshine.exe`
- **Motor C++ (Vibepollo / SudoVDA)**:
  `C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\Vibepollo` (`CMakeLists.txt`, `src/`, `tools/sunshinesvc.cpp`)
- **Handoff Central (Mac ↔ Windows)**:
  `c:\Users\thief\iCloudDrive\Apps\Agents-Repo` (`https://github.com/Thiefxhunter/Agents-Repo.git`)
  - Ler antes de mexer em API/protocolo: `handoff/app-to-host.json`
  - Atualizar após mudança de contrato: `handoff/host-to-app.json`

## Comandos Exatos (Build, Instalação & Git)

- **Compilar Host + empacotar `vibepollo.zip` + `VibeHKTaskHost-Setup.exe`**:
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\HKTask-Host\build.ps1"
  ```
  Compilador: `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe` (`/target:winexe /optimize+`).
- **Instalar/reiniciar tarefa agendada Always-On (`HKTaskHost`)**:
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\HKTask-Host\install_hktask_host.ps1"
  ```
- **Git em pastas iCloud/Admin** (evitar erro `dubious ownership`):
  Prefixar com `git -c safe.directory=* ...`.
- **Notebook Remoto (`KING-G15N` via Tailscale/SSH)**:
  `ssh -o BatchMode=yes -o ConnectTimeout=3 thief@100.87.16.21 "hostname"` (fallback LAN: `192.168.1.23`). Se responder online, validar deploy (`scp` + tarefa `VibeHKTaskHost`) e `/api/health` nele também.

## Portas & Rotas Fixas

- **UDP `8764`**: Descoberta LAN (`VIBEHKTASK_DISCOVER`, chave `instanceId`).
- **HTTPS `8765`**: API + Web UI + Live Terminal (suporta `portShift`, TLS, DNS customizado, auth Bearer via `POST /api/auth/login`).
  - `GET /api/health` | `GET /api/discover`
  - `GET /api/telemetry` (CPU, GPU, VRAM, `gpuTempC`, FPS, `media`, `disks`, `activeGame` — sem cache)
  - `GET /api/stream/status` (`configured`, `processRunning`, `reachable`, `authenticated`, `activeSessions`, `appRunning`, `appName`, `paused` — sem cache)
  - `POST /api/stream/apps/launch` (`id`, `name`, `width`, `height`, `fps`, `hdr`, `resume_if_running`)
  - `POST /api/stream/rtx_hdr/live` (`enabled`, `uuid`)
  - `POST /api/stream/display/terminate_virtual`
  - `POST /api/mouse` (`op=move|left|right|left_down|left_up`, `dx`, `dy`, 120 Hz+)
  - `GET /api/clipboard` | `POST /api/clipboard` (texto 2 MB, imagem PNG 10 MB, arquivos 25 MB, STA + `no-store`)

## Regras Técnicas Invioláveis

1. **Display Virtual Blindado (`SudoVDA`)**: Preservar `EnforceVirtualDisplayExclusive` (`SetDisplayConfig --engine=v2`), watchdog anti-hotplug, restauração de topologia ao encerrar e `EnsureAppWindowOnPrimaryDisplay`.
2. **Handoff Entre Dispositivos**: Preservar `DisconnectStaleSessionsIfActive` e refresh dinâmico no `resume_if_running`.
3. **Input Privilegiado & 120 Hz+**: Preservar `Winlogon` + `SendSAS` (`Ctrl+Alt+Del`), `MOUSEEVENTF_MOVE_NOCOALESCE` e `left_down`/`left_up` em `POST /api/mouse`.
4. **Vídeo, Áudio & Telemetria**: Preservar HEVC 10-bit PQ (`P010`/Rec.2020), RTX HDR ao vivo, `Steam Streaming Speakers`, SMTC/CoreAudio, Web UI/Live Terminal e leitura sem cache em `/api/telemetry` e `/api/stream/status`.
5. **Proibido**: Dar push de tag ou publicar release sem aprovação explícita após `qa-reviewer-host` emitir `APROVADO`.
6. **Aplicação Local Obrigatória**: Sempre executar `install_hktask_host.ps1` após compilar com sucesso para aplicar o build localmente.
7. **Validação Cruzada no Notebook (`KING-G15N`)**: Sempre que o notebook (`thief@100.87.16.21`) estiver online no Tailscale/SSH, testar/aplicar e validar a nova compilação nele também antes de concluir ou publicar release.

## Manutenção de Memória (Anti-Retrabalho)

- Erro não óbvio resolvido ou regra global estável → adicionar nota curta aqui (manter `GEMINI.md` <= 150 linhas).
- Procedimento repetitivo (build, contrato JSON, QA, release, diagnóstico SudoVDA) → criar/atualizar skill em `.agents/skills/`.
- Offload opcional (rascunho de `CHANGELOG.md` / pré-triagem de logs): Ollama local `http://192.168.1.210:11434` (`qwen2.5:14b-instruct`).
