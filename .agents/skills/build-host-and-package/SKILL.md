---
name: build-host-and-package
description: >-
  Compila VibeHKTaskHost.exe, empacota dist/vibepollo.zip e gera VibeHKTaskHost-Setup.exe
  via csc.exe (.NET Framework 4.x) e build.ps1. Use antes de qualquer QA ou release do Host.
---

# Build & Empacotamento do VibeHKTask-Host

## Pré-requisitos Fixos
- Código-fonte C#: `C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\HKTask-Host`
- Compilador: `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`
- Motor Vibepollo compilado (opcional para reempacotar `vibepollo.zip`): `dist\vibepollo\sunshine.exe`

## Passos
1. Executar o build oficial:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\HKTask-Host\build.ps1"
   ```
   O script compila os 12 arquivos `.cs` do Host em `dist\VibeHKTaskHost.exe`, compacta `dist\vibepollo` em `dist\vibepollo.zip` (se `sunshine.exe` existir) e gera `dist\VibeHKTaskHost-Setup.exe` com manifest UAC (`setup.manifest`) e recursos embutidos.

2. Verificar artefatos gerados:
   ```powershell
   Get-Item "C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\HKTask-Host\dist\VibeHKTaskHost*.exe", "C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\HKTask-Host\dist\vibepollo.zip" | Select-Object Name, Length, LastWriteTime
   ```

3. (Opcional) Reinstalar/reiniciar o serviço local na máquina de desenvolvimento:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\HKTask-Host\install_hktask_host.ps1"
   ```

## Validação
- Código de saída `0` no `build.ps1`.
- `VibeHKTaskHost.exe`, `VibeHKTaskHost-Setup.exe` e `vibepollo.zip` com timestamps atualizados e tamanho > 0.
