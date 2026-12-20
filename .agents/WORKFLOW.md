# Workflow de Agentes — VibeHKTask-Host (Windows Host)

## 1. Ordem de Execução
1. **Contexto & Handoff**: Ler `GEMINI.md` + `git -C c:\Users\thief\iCloudDrive\Apps\Agents-Repo -c safe.directory=* pull --ff-only` + ler apenas `handoff/app-to-host.json`.
2. **Implementação (`host-dev`)**: Executar alterações no `HKTask-Host` / `Vibepollo` preservando display virtual, Winlogon/SendSAS, mouse 120 Hz+, HDR/RTX HDR e telemetria sem cache. Se alterar contrato, atualizar `Agents-Repo/handoff/host-to-app.json`.
3. **Gates Determinísticos**: Rodar `build.ps1` (`csc.exe` + empacotamento `vibepollo.zip` e `VibeHKTaskHost-Setup.exe`).
4. **Revisão Diff-First (`qa-reviewer-host`)**: Verificar `git diff`, contrato `app-to-host.json`, race conditions, segurança e código morto. Só avança com **`APROVADO`**.
5. **Release (`release-deployer-host`)**: Checklist pré-release -> `CHANGELOG.md` -> **dry-run + confirmação explícita do usuário** -> `git tag` / `git push` / `gh release create`.

## 2. Regra de Manutenção de Memória (Economia de Tokens)
- **`GEMINI.md`** (alvo <= 150 linhas): Apenas fatos globais estáveis e de alto reuso (caminhos, comandos exatos, portas/rotas, regras invioláveis). Nunca colar logs longos ou explicações extensas.
- **`.agents/skills/<nome>/SKILL.md`**: Fluxos específicos e procedimentos repetitivos carregados sob demanda (`build-host-and-package`, `handoff-contract-sync`, `qa-host-gates`, `release-host`, `diagnose-display-sudovda`).

## 3. Schema Mínimo de Handoff (`Agents-Repo/handoff/`)
- **`handoff/app-to-host.json`** (Apple -> Host):
  `schemaVersion`, `direction` (`"app-to-host"`), `appVersion`, `buildNumber`, `updatedAt`, `appBranch`, `appCommit`, `status`, `affectedRoutes[]`, `payloadChanges[]`, `requiresHostAction` (bool), `notesForHost`.
- **`handoff/host-to-app.json`** (Host -> Apple):
  `schemaVersion`, `direction` (`"host-to-app"`), `hostVersion`, `minAppVersion`, `updatedAt`, `hostCommit`, `hostBranch`, `status`, `discovery` (`udpPort: 8764`, `probePayload`, `identityKey`, `httpFallback`), `transport` (`defaultHttpPort: 8765`, `supportsTls`, `auth`), `contracts{}` (rotas e campos), `breakingChanges[]`, `notesForApp`.

## 4. Como Acionar os Agentes
- **Subagente único (`invoke_subagent`)**:
  - `TypeName`: `"host-dev"` | `"qa-reviewer-host"` | `"release-deployer-host"`
  - `Model`: `"inherit"` (ou `"pro"` para `host-dev` em mudanças de display/Winlogon/API; `"pro"` para `qa-reviewer-host`; `"flash"` para `release-deployer-host`)
- **Equipe paralela (`/swarm`)**:
  Acionar via `/swarm` apenas quando o usuário solicitar explicitamente trabalho coordenado em paralelo no board.
