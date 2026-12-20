---
name: release-host
description: >-
  Checklist de pré-release, geração de CHANGELOG.md (com offload opcional para Ollama local),
  dry-run e publicação de release no GitHub (VibeHKTaskHost-Setup.exe, VibeHKTaskHost.exe, vibepollo.zip).
---

# Release & Publicação (VibeHKTask-Host)

## Pré-condição Obrigatória
Somente executar após veredito **`APROVADO`** do `qa-reviewer-host`.

## Passos
1. **Checklist Pré-Release**:
   - Conferir `git -c safe.directory=* status` e branch `main` em `c:\Users\thief\iCloudDrive\Apps\VibeHKTask-Host` e em `HKTask-Host`.
   - Conferir versão/tag alvo (ex.: `v0.0.2`) e alinhamento com `Agents-Repo/handoff/host-to-app.json` e `app-to-host.json`.
   - Conferir binários em `C:\Users\thief\.gemini\antigravity\scratch\hktask-vibepollo\HKTask-Host\dist\`:
     `VibeHKTaskHost-Setup.exe`, `VibeHKTaskHost.exe`, `vibepollo.zip`.

2. **Rascunho de `CHANGELOG.md` (Offload Opcional — Ollama Local)**:
   Para economizar tokens, rascunho de `CHANGELOG.md` e pré-triagem de logs podem ser enviados para `http://192.168.1.210:11434` (modelo `qwen2.5:14b-instruct`):
   ```powershell
   $body = @{ model = "qwen2.5:14b-instruct"; stream = $false; prompt = "Resuma em pt-BR para CHANGELOG.md: ..." } | ConvertTo-Json
   Invoke-RestMethod -Method Post -Uri "http://192.168.1.210:11434/api/generate" -ContentType "application/json" -Body $body
   ```

3. **Dry-Run Obrigatório (Aguardar Confirmação)**:
   Apresentar ao usuário: tag, branch, resumo do `CHANGELOG.md`, lista de artefatos (com tamanho em MB) e referência ao handoff no `Agents-Repo`. **Parar e aguardar confirmação explícita** antes de `git tag`, `git push` ou `gh release create`.

4. **Publicação (Somente Após Confirmação)**:
   ```powershell
   git -c safe.directory=* tag -a vX.Y.Z -m "VibeHKTask Host vX.Y.Z"
   git -c safe.directory=* push origin main --tags
   gh release create vX.Y.Z "dist\VibeHKTaskHost-Setup.exe" "dist\VibeHKTaskHost.exe" "dist\vibepollo.zip" --title "VibeHKTask Host vX.Y.Z" --notes-file CHANGELOG.md
   ```
