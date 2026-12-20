---
name: qa-host-gates
description: >-
  Gates determinísticos baratos e checklist diff-first para revisão QA read-only do VibeHKTask-Host.
  Use antes de emitir veredito APROVADO ou REPROVADO.
---

# QA Gates & Revisão Diff-First (VibeHKTask-Host)

## Ordem Obrigatória (Economia de Tokens)
1. **Gate 1 — Compilação .NET**:
   Rodar `build.ps1` (ver skill `build-host-and-package`). Se falhar, emitir `REPROVADO` imediato sem análise longa.
2. **Gate 2 — Escopo do Diff**:
   Inspecionar apenas `git -c safe.directory=* diff` e arquivos modificados em `HKTask-Host` (e `Vibepollo`, se aplicável). Não reler o repositório inteiro.
3. **Gate 3 — Contrato Apple (`app-to-host.json`)**:
   Conferir compatibilidade com `c:\Users\thief\iCloudDrive\Apps\Agents-Repo\handoff\app-to-host.json`:
   - UDP `8764` (`VIBEHKTASK_DISCOVER`) e HTTPS `8765`
   - `/api/telemetry` e `/api/stream/status` (`appRunning`, `appName`, sem cache obsoleto)
   - `/api/stream/apps/launch` (`resume_if_running`, `DisconnectStaleSessionsIfActive`)
   - `/api/stream/rtx_hdr/live` e `/api/mouse` (`move`, `left`, `right`, `left_down`, `left_up`, 120 Hz+, `MOUSEEVENTF_MOVE_NOCOALESCE`)
4. **Gate 4 — Concorrência, Segurança & Código Morto**:
   - Race conditions: watchdog de display (`EnforceVirtualDisplayExclusive`), `DisconnectStaleSessionsIfActive`, cache de telemetria.
   - Segurança: TLS, validação de Bearer token/PIN, sanitização no Live Terminal (`TerminalEngine.cs`).
   - Código morto ou regressões em `EnsureAppWindowOnPrimaryDisplay` / `Winlogon` / `SendSAS`.

## Formato do Veredito
- `APROVADO` ou `REPROVADO`
- Se `REPROVADO`: listar `arquivo:linha`, `severidade` (`crítica|alta|média`) e correção esperada.
- Registrar novos checks recorrentes apenas nesta skill (nunca no código de produção).
