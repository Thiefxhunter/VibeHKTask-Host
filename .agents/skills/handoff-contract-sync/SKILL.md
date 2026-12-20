---
name: handoff-contract-sync
description: >-
  Sincroniza o repositório central Agents-Repo, lê handoff/app-to-host.json para
  verificar mudanças do app Apple e atualiza handoff/host-to-app.json após mudanças de contrato no Host.
---

# Sincronização de Contrato (Agents-Repo)

## Caminho Local
`c:\Users\thief\iCloudDrive\Apps\Agents-Repo` (`origin`: `https://github.com/Thiefxhunter/Agents-Repo.git`)

## Ao Iniciar Tarefa de API / Protocolo
1. Atualizar `Agents-Repo` sem ler arquivos desnecessários:
   ```powershell
   git -C "c:\Users\thief\iCloudDrive\Apps\Agents-Repo" -c safe.directory=* pull --ff-only
   ```
2. Ler **apenas** `c:\Users\thief\iCloudDrive\Apps\Agents-Repo\handoff\app-to-host.json`.
3. Conferir `requiresHostAction`, `affectedRoutes`, `payloadChanges` e `notesForHost`.

## Ao Concluir Mudança de Contrato no Host
1. Atualizar `c:\Users\thief\iCloudDrive\Apps\Agents-Repo\handoff\host-to-app.json`:
   - `updatedAt` (ISO-8601 `-03:00`)
   - `hostVersion`, `hostCommit`, `hostBranch`, `status`
   - `contracts` (rotas/campos alterados), `breakingChanges`, `notesForApp`
2. Validar JSON antes do commit:
   ```powershell
   powershell -NoProfile -Command "Get-Content 'c:\Users\thief\iCloudDrive\Apps\Agents-Repo\handoff\host-to-app.json' -Raw | ConvertFrom-Json | Out-Null; 'JSON OK'"
   ```
3. Preparar commit/push **apenas** de `handoff/host-to-app.json`:
   ```powershell
   git -C "c:\Users\thief\iCloudDrive\Apps\Agents-Repo" -c safe.directory=* add handoff/host-to-app.json
   git -C "c:\Users\thief\iCloudDrive\Apps\Agents-Repo" -c safe.directory=* commit -m "handoff(host): update host-to-app contract"
   ```
   (Executar `git push` somente quando autorizado pelo fluxo/usuário.)
