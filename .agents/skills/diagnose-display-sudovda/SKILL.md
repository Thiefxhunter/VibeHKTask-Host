---
name: diagnose-display-sudovda
description: >-
  Diagnóstico rápido de display virtual SudoVDA, SetDisplayConfig --engine=v2,
  EnforceVirtualDisplayExclusive, Steam Streaming Speakers e portas 8764/8765.
---

# Diagnóstico Display Virtual (SudoVDA) & Host Always-On

## Verificações Rápidas (Read-Only)
1. **Processo e Porta HTTPS `8765`**:
   ```powershell
   Get-Process HKTaskHost, VibeHKTaskHost, sunshine -ErrorAction SilentlyContinue | Select-Object Name, Id
   Get-NetTCPConnection -LocalPort 8765 -State Listen -ErrorAction SilentlyContinue | Select-Object LocalAddress, LocalPort, OwningProcess
   ```
2. **Saúde e Status do Stream (sem cache)**:
   ```powershell
   Invoke-RestMethod -Uri "https://localhost:8765/api/health" -SkipCertificateCheck
   ```
3. **Dispositivos de Display e Áudio Virtual**:
   ```powershell
   Get-PnpDevice -Class Display -Status OK | Select-Object FriendlyName, InstanceId
   Get-PnpDevice -Class AudioEndpoint -Status OK | Where-Object { $_.FriendlyName -match "Steam" } | Select-Object FriendlyName
   ```
4. **Logs de Display / Handoff**:
   Procurar no log do Host por `EnforceVirtualDisplayExclusive`, `EnsureAppWindowOnPrimaryDisplay` e `DisconnectStaleSessionsIfActive` antes de alterar `StreamingEngine.cs`.
