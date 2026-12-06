# 15 — FAQ, troubleshooting, arquitetura, migração e clientes remotos (Hermes Agent)

Extrato do repositório `NousResearch/hermes-agent` (commit a58c96e, 2026-12-03). Só o que os arquivos dizem; o que não está documentado aparece como "não documentado". Caminhos de fonte são relativos à raiz do repo.

---

## 1. Modelo mental

### 1.1 Componentes e processos

| Componente | O que é / onde vive | Fonte |
|---|---|---|
| Entry points | `cli.py` (CLI, `HermesCLI`), `gateway/run.py` (Gateway), `acp_adapter/` (ACP: VS Code/Zed/JetBrains), Batch Runner (`batch_runner.py`), API Server, Python Library (`from run_agent import AIAgent`) | (fonte: website/docs/developer-guide/architecture.md § System Overview) |
| Front ends | CLI (`hermes`), TUI (`hermes --tui`), Desktop App (Electron), Web Dashboard (`hermes dashboard`, com aba Chat que embute a TUI via pseudo-terminal), Webapp (workspace do Desktop servido pelo gateway; "**not the Web Dashboard**"). Todos compartilham estado: começa-se uma sessão num e retoma-se em outro | (fonte: website/docs/user-guide/desktop.md § Hermes Desktop; § Use the Desktop workspace from a browser) |
| `AIAgent` | Motor síncrono de orquestração; `run_agent.py` é fachada fina; o loop vive em `agent/conversation_loop.py` e fases em `agent/turn_*.py` (iteration_prep, api_call, api_error, overflow, truncation, recovery); wiring do construtor em `agent/agent_init.py` | (fonte: website/docs/developer-guide/agent-loop.md § Agent Loop Internals) |
| Prompt system | `system_prompt.py` + `prompt_builder.py` montam tiers ordenados `stable` → `context` → `volatile`; `prompt_caching.py` (breakpoints Anthropic); `context_compressor.py` (resumo lossy) | (fonte: website/docs/developer-guide/architecture.md § Prompt System) |
| Provider resolution | Resolver compartilhado por CLI, gateway, cron, ACP e chamadas auxiliares: `(provider, model)` → `(api_mode, api_key, base_url)`; 18+ providers, OAuth, credential pools, aliases | (fonte: website/docs/developer-guide/architecture.md § Provider Resolution) |
| Tool system | `tools/registry.py`, 70+ tools em ~28 toolsets; auto-registro no import; terminal com 6 backends built-in (local, Docker, SSH, Daytona, Modal, Vercel Sandbox) + plugins (ex.: Singularity) | (fonte: website/docs/developer-guide/architecture.md § Tool System) |
| Session persistence | SQLite + FTS5; lineage pai/filho em compressões; isolamento por plataforma; escritas atômicas com tratamento de contenção | (fonte: website/docs/developer-guide/architecture.md § Session Persistence) |
| Messaging gateway | Processo de longa duração, 25+ adapters (built-in + plugins), roteamento de sessão, autorização (allowlists + DM pairing), slash commands, hooks, **cron ticking** e manutenção de fundo | (fonte: website/docs/developer-guide/architecture.md § Messaging Gateway) |
| Cron | Tarefas de agente (não shell); jobs em JSON (`jobs.json`), vários formatos de schedule, anexam skills/scripts, entregam a qualquer plataforma. Cada tick cria `AIAgent` novo **sem histórico** | (fonte: website/docs/developer-guide/architecture.md § Cron; § Cron Job) |
| Plugins | Três fontes: `~/.hermes/plugins/` (user), `.hermes/plugins/` (projeto), pip entry points. Tipos especiais single-select: memory providers (`plugins/memory/`) e context engines (`plugins/context_engine/`) | (fonte: website/docs/developer-guide/architecture.md § Plugin System) |
| Gateway único por host | "One gateway per host serves every profile unless a profile is marked `gateway.standalone: true`"; Desktop disca `/api/ws` com tickets de uso único; o gateway não morre ao fechar o app, não tem idle shutdown; parar com `hermes gateway stop` | (fonte: website/docs/user-guide/desktop.md § How it works) |
| `hermes serve` | Backend HTTP/WS ao qual o Desktop se conecta como "Remote gateway" (porta de exemplo 9119). Separado do gateway de mensageria "se você usa canais" | (fonte: website/docs/user-guide/desktop.md § Connecting to a remote backend) |
| Webapp | Servido pelo gateway em `http://127.0.0.1:9120` quando `webapp.enabled: true` | (fonte: website/docs/user-guide/desktop.md § Use the Desktop workspace from a browser) |

Fluxos de dados (verbatim):
- CLI: `User input → HermesCLI.process_input() → AIAgent.run_conversation() → prompt_builder.build_system_prompt() → runtime_provider.resolve_runtime_provider() → API call → tool_calls? → tools.calls.handle_function_call() → loop → final response → display → save to the session store`.
- Gateway: `Platform event → Adapter.on_message() → MessageEvent → GatewayRunner._handle_message() → authorize user → resolve session key → create AIAgent with session history → AIAgent.run_conversation() → deliver response back through adapter`.
- Cron: `Scheduler tick → load due jobs from jobs.json → create fresh AIAgent (no history) → inject attached skills as context → run job prompt → deliver response to target platform → update job state and next_run`.
(fonte: website/docs/developer-guide/architecture.md § Data Flow)

Princípios de design relevantes para operação: estabilidade do prompt (system prompt não muda no meio da conversa, exceto ação explícita como `/model`); execução observável; interrompível; core agnóstico de plataforma; acoplamento fraco via `check_fn`; isolamento de perfil (`hermes -p <name>` → HERMES_HOME, config, memória, sessões e PID de gateway próprios). (fonte: website/docs/developer-guide/architecture.md § Design Principles)

Invariantes do projeto: "Per-conversation prompt caching is sacred" — a única exceção é a compressão; slash commands que mudam estado do system prompt adiam para a próxima sessão, com `--now` opcional (`/skills install --now`). `.env` é só para segredos; comportamento vai em `config.yaml`. (fonte: AGENTS.md § What Hermes Is; § Contribution rubric)

Multiplex: o gateway multiplex e o backend `serve` do Desktop/dashboard servem vários perfis num processo; o perfil ativo é um contextvar; `os.environ["HERMES_HOME"]` fica o do perfil de lançamento. Operações de perfil são ancoradas em HOME: `_get_profiles_root()` = `Path.home() / ".hermes" / "profiles"`. (fonte: website/docs/developer-guide/cli-internals.md § Profiles: multi-instance support)

### 1.2 Layout de `~/.hermes` (tudo o que estes docs nomeiam)

`HERMES_HOME` = `~/.hermes` (ou `%LOCALAPPDATA%\hermes` no Windows nativo; WSL2 usa `~/.hermes`). (fonte: website/docs/user-guide/desktop.md § How it works; README.md § Quick Install)

| Caminho | Conteúdo | Fonte |
|---|---|---|
| `config.yaml` | Configuração (comportamento) | AGENTS.md § Project Structure |
| `.env` | Segredos apenas (modo 0600 recomendado); chaves de provider, `HERMES_DASHBOARD_BASIC_AUTH_*`, `HERMES_PEER_<NAME>_KEY` | AGENTS.md § Project Structure; website/docs/user-guide/desktop.md § On the backend; website/docs/user-guide/bot-mode.md § Bot-initiated DMs across machines |
| `auth.json` | Credenciais (incluídas em `hermes backup`, removidas em `profile export`) | website/docs/reference/faq.md § `hermes backup` vs `hermes profile export` |
| `SOUL.md` | Persona global da instância (semeada automaticamente) | website/docs/guides/tips.md § SOUL.md: Customize Personality |
| `memories/MEMORY.md`, `memories/USER.md` | Memória limitada (~2.200 / ~1.375 chars) | website/docs/guides/tips.md § Managing Memory Capacity |
| `skills/` | Skills; imports em `skills/openclaw-imports/`, `claude-code-imports/`, `codex-imports/`, `cursor-imports/`, `grok-bot-imports/`, `openbot-imports/` | website/docs/user-guide/import-from-other-agents.md § What gets imported |
| `skins/<name>.yaml` | Skins de usuário | website/docs/developer-guide/cli-internals.md § Skin engine |
| `plugins/` | Plugins de usuário | website/docs/developer-guide/architecture.md § Plugin System |
| `profiles/<name>/` | Um perfil (= um Bot); precisa de ao menos um arquivo de identidade (`config.yaml`, `.env`, `SOUL.md`, `profile.yaml`, `auth.json` ou `state.db`) senão não é perfil | website/docs/reference/faq.md § How many profiles can I run? |
| `active_profile` | Perfil ativo | website/docs/reference/faq.md § How do profiles differ from just setting HERMES_HOME? |
| `state.db` | Banco de sessões (arquivo identidade de perfil; bot-mode cita importação de `shared-state.db` para `state.db`) | website/docs/reference/faq.md § How many profiles can I run?; website/docs/user-guide/bot-mode.md § Groups and group chats |
| `logs/` | Ver §3 | hermes_logging.py |
| `checkpoints/` | Histórico de checkpoints (shadow repo por hash do caminho do worktree); não é podado ao remover worktree | website/docs/user-guide/git-worktrees.md § Cleaning Up Worktrees Safely |
| `worktree_repos.json` | Repositórios onde Hermes criou worktrees (por perfil) | website/docs/user-guide/git-worktrees.md § Stale worktree sweep and restore |
| `import-sync.json` | Manifesto de sync de imports (por perfil) | website/docs/user-guide/import-from-other-agents.md § Keeping imports in sync |
| `backups/pre-migration-*.zip` | Snapshot automático antes da migração OpenClaw | website/docs/guides/migrate-from-openclaw.md § Options |
| `migration/openclaw/<timestamp>/archive/` | Itens sem equivalente | website/docs/guides/migrate-from-openclaw.md § Archived |
| `tts/` | Assets TTS migrados | website/docs/guides/migrate-from-openclaw.md § TTS |
| `grok-bot-import/<bot>-event-routines.md` | Rotinas de evento do Grok Bot a reconstruir | website/docs/user-guide/import-from-other-agents.md § Grok Bot |
| `state-snapshots/` | Quick snapshot pré-update por perfil (keep=1, cap 1 GiB/arquivo) | website/docs/developer-guide/cli-internals.md § Update pipeline |
| `gateway_state.json` | Gateway grava `code_sha`/`code_version` | website/docs/developer-guide/cli-internals.md § Update pipeline |
| `gateway.pid`, `cron.pid`, `.backup.lock` | Runtime local (excluídos do backup) | website/docs/reference/faq.md § `hermes backup` vs `hermes profile export` |
| `gateway-connections.json`, `gateway-connection-tokens.json` | Registro de conexões do Desktop/Webapp + tokens (0600, texto plano) | website/docs/user-guide/multi-connection-desktop.md § Security notes |
| `ui-preferences.json` | Preferências de UI (ex.: `"hermes.desktop.agentShell.v1": "false"`) | website/docs/user-guide/desktop.md § Agent workspace |
| `desktop-build-stamp.json` | Escrito só por build bem-sucedido do Desktop | website/docs/user-guide/desktop.md § The app vanished after `hermes update` |
| `webapp/session-token`, `webapp/sign-in-registration.json`, `webapp/native-sign-in-tokens.json` | Credenciais/sign-in do Webapp | website/docs/user-guide/desktop.md § Use the Desktop workspace from a browser; website/docs/developer-guide/gateway-local-sessions.md § Deliberate behavior change |
| `npmrc` | Config npm para builds/mirrors (substitui `~/.npmrc` para esses builds) | website/docs/user-guide/desktop.md § "Build desktop app" stuck on Electron download |
| `hermes-agent/` | Checkout do código (`cd ~/.hermes/hermes-agent`) | website/docs/reference/faq.md § Gateway won't start |
| `cache/scratch/` | Usado nos exemplos de `hermes peer dm` | website/docs/user-guide/bot-mode.md § Bot-initiated DMs across machines |

Locais de `jobs.json` e do venv: não documentado nestes arquivos.

### 1.3 Um turno do agent loop

Sequência de `run_conversation()` (verbatim nos passos): 1) gera `task_id`; 2) anexa mensagem do usuário; 3) constrói ou reusa system prompt em cache; 4) checa compressão preflight (>50% do contexto); 5) constrói mensagens da API (`chat_completions` as-is; `codex_responses` → input items; `anthropic_messages` via `anthropic_adapter.py`); 6) injeta camadas efêmeras (avisos de budget, pressão de contexto); 7) marcadores de cache se Anthropic; 8) chamada interrompível `_interruptible_api_call`; 9) se `tool_calls`: executa, anexa resultados, volta ao passo 5; se texto: persiste sessão, faz flush de memória, retorna. (fonte: website/docs/developer-guide/agent-loop.md § Turn Lifecycle)

- **API modes**: `chat_completions` (default), `codex_responses`, `anthropic_messages`. Ordem: arg `api_mode` explícito → detecção por provider → heurística de base URL (ex.: `api.anthropic.com`) → default. (fonte: website/docs/developer-guide/agent-loop.md § API Modes)
- **Alternância de papéis**: nunca dois assistant nem dois user seguidos; só `tool` pode repetir. Providers rejeitam históricos malformados. (fonte: website/docs/developer-guide/agent-loop.md § Message Alternation Rules)
- **Interrupções**: a chamada HTTP roda em thread; ao interromper (nova mensagem, `/stop`, sinal) a thread é abandonada, a resposta descartada, nenhuma resposta parcial entra no histórico. (fonte: website/docs/developer-guide/agent-loop.md § Interruptible API Calls)
- **Tool dispatch**: 1 tool call → thread principal; várias → `ThreadPoolExecutor` (exceto interativas como `clarify`, sequenciais); resultados reinseridos na ordem original. Por chamada: resolve handler → hook `pre_tool_call` → checa comando perigoso (approval) → executa → hook `post_tool_call` → anexa `{"role":"tool"}`. Tools interceptadas antes do registry: `todo`, `memory`, `session_search`, `delegate_task`. (fonte: website/docs/developer-guide/agent-loop.md § Tool Execution)
- **Erros de tool**: `registry.dispatch()` retorna `{"error": "Tool execution failed: ExceptionType: message"}`; `handle_function_call()` retorna `{"error": "Error executing tool_name: message"}` — o modelo sempre recebe JSON. Tools opcionais que falham no import (ex.: falta `fal_client`) são logadas e não impedem as demais. `check_fn` que lança exceção = tool indisponível (some do schema). (fonte: website/docs/developer-guide/tools-runtime.md § Error wrapping; § Discovery; § Tool availability checking)
- **Iteration budget**: `IterationBudget`, default **500** (`agent.max_turns`); subagentes têm budget independente de `delegation.max_iterations` (default ilimitado); ao atingir 100% o agente para e devolve resumo. (fonte: website/docs/developer-guide/agent-loop.md § Iteration Budget)
- **Fallback**: em 429, 5xx, 401/403 → percorre `fallback_providers` em ordem; em 401/403 tenta refresh de credencial antes; stall de Codex Responses (3 continuações sem texto/tool) faz failover com razão `incomplete_response`. Tarefas auxiliares (vision, compressão, títulos) têm cadeias próprias em `auxiliary.*`. (fonte: website/docs/developer-guide/agent-loop.md § Fallback Model)
- **Compressão**: preflight >50%; gateway auto-compression >85% entre turnos. Flush de memória primeiro; resume turnos do meio; preserva últimas N (`compression.protect_last_n`, default 20); nunca separa pares tool call/result. (fonte: website/docs/developer-guide/agent-loop.md § Compression and Persistence)
- **Persistência pós-turno**: mensagens no session store (SQLite via `persistence/`); memória em `MEMORY.md`/`USER.md`; retomar com `/resume` ou `hermes chat --resume`. (fonte: website/docs/developer-guide/agent-loop.md § Session Persistence)
- **Approval de comandos perigosos**: `DANGEROUS_PATTERNS` (rm -rf, mkfs/dd, DROP TABLE, `DELETE FROM` sem WHERE, `> /etc/`, `systemctl stop`, `curl | sh`, fork bombs, kills). CLI: prompt interativo; gateway: callback assíncrono na plataforma; "smart approval" opcional via LLM auxiliar; aprovação vale para a sessão; "allow permanently" grava em `command_allowlist` do `config.yaml`. (fonte: website/docs/developer-guide/tools-runtime.md § The DANGEROUS_PATTERNS approval flow)
- **Resultados de processos**: um recibo atômico e redigido por processo em `logs/process-results/` do perfil; retenção limitada por idade e contagem. (fonte: website/docs/developer-guide/tools-runtime.md § Terminal/runtime environments)

---

## 2. Procedimentos

### 2.1 Migrar do OpenClaw

1. Caminho fácil: em instalação nova, `hermes setup` detecta `~/.openclaw` e pergunta "Import your setup from OpenClaw?"; instala o plugin e roda `hermes import-agent openclaw --migrate-secrets` com preview e confirmação. Já configurado: `hermes migrate` / `hermes migrate openclaw`. (fonte: website/docs/guides/migrate-from-openclaw.md § Migrate from OpenClaw; website/docs/user-guide/import-from-other-agents.md § The easy way)
2. Manual (uma vez por perfil):
```bash
hermes plugins install agent-importers
hermes import-agent openclaw --dry-run          # só preview
hermes import-agent openclaw                    # preview + confirmação
hermes import-agent openclaw --preset full --migrate-secrets --yes
```
`hermes claw migrate` é grafia antiga equivalente (com plugin instalado). Lê `~/.openclaw/`; detecta `~/.clawdbot/`, `~/.moltbot/`, `clawdbot.json`, `moltbot.json`. (fonte: website/docs/guides/migrate-from-openclaw.md § Quick start)

Flags: `--dry-run`, `--preset full|user-data` (nenhum importa segredos sem `--migrate-secrets`), `--overwrite` (default: recusa aplicar com conflitos), `--migrate-secrets`, `--no-backup` (default grava `~/.hermes/backups/pre-migration-*.zip`, restaurável com `hermes import`), `--source <path>`, `--workspace-target <path>` (onde pôr `AGENTS.md`), `--skill-conflict skip|overwrite|rename` (default `skip`; rename cria cópia `-imported`), `--yes`. (fonte: website/docs/guides/migrate-from-openclaw.md § Options)

Mapeamentos principais (OpenClaw → Hermes):
- `workspace/SOUL.md` → `~/.hermes/SOUL.md`; `workspace/MEMORY.md` e `workspace/memory/*.md` → `memories/MEMORY.md` (merge/dedupe, delimitador `§`); `workspace/USER.md` → `memories/USER.md`; `workspace/AGENTS.md` → requer `--workspace-target`. Fallbacks `workspace.default/`, `workspace-main/`. (fonte: § Persona, memory, and instructions)
- Skills de `workspace/skills/`, `~/.openclaw/skills/`, `~/.agents/skills/`, `workspace/.agents/skills/` → `~/.hermes/skills/openclaw-imports/`. (fonte: § Skills (4 sources))
- `agents.defaults.model` → `model`; `models.providers.*` → `custom_providers` (auto-migrado para `providers:` no próximo `hermes update`); `apiKey` → `.env` (só com `--migrate-secrets`). (fonte: § Model and provider configuration)
- `timeoutSeconds` → `agent.max_turns` = `timeoutSeconds / 10`, cap 200; `verboseDefault` → `agent.verbose`; `thinkingDefault` → `agent.reasoning_effort` (high/medium/low); `compaction.mode` → `compression.enabled`; `compaction.model` → `compression.summary_model`; `humanDelay` → `human_delay.*`; `userTimezone` → `timezone`; `tools.exec.timeoutSec` → `terminal.timeout`; sandbox docker → `terminal.backend`/`terminal.docker_image`. (fonte: § Agent behavior)
- Timers de reset idle/diário **não** são importados. (fonte: § Session lifetime)
- MCP `mcp.servers.*` → `mcp_servers.*` (command/args/env/cwd/url/tools.include/exclude). (fonte: § MCP servers)
- Mensageria → `.env`: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USERS` (de `credentials/telegram-default-allowFrom.json`), `DISCORD_BOT_TOKEN`, `DISCORD_ALLOWED_USERS`, `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN`, `SLACK_ALLOWED_USERS`, `WHATSAPP_ALLOWED_USERS` (requer re-pareamento QR), `SIGNAL_ACCOUNT`, `SIGNAL_HTTP_URL`, `SIGNAL_ALLOWED_USERS`, `MATRIX_ACCESS_TOKEN`, `MATTERMOST_BOT_TOKEN`. (fonte: § Messaging platforms)
- `approvals.exec.mode` → `approvals.mode` ("auto"→"off", "always"→"manual", "smart"→"smart"); `exec-approvals.json` → `command_allowlist`; `browser.cdpUrl` → `browser.cdp_url`; Brave → `BRAVE_API_KEY`; `gateway.auth.token` → `HERMES_GATEWAY_TOKEN`; `agents.defaults.workspace` → `terminal.cwd` (pode emitir `MESSAGING_CWD` legado). (fonte: § Other config)
- Arquivados (recriar à mão): `IDENTITY.md` (fundir em SOUL.md), `TOOLS.md`, `HEARTBEAT.md` (usar cron), `BOOTSTRAP.md`, cron (`hermes cron create`), plugins, hooks (`hermes webhook`), memory backend (`hermes honcho`), skills registry (`hermes skills config`), UI (`/skin`), logging (seção `logging` do config.yaml), lista multi-agente (usar profiles), bindings de canal. (fonte: § Archived)
- Chaves (com `--migrate-secrets`) de 4 fontes em prioridade: config `openclaw.json` → `~/.openclaw/.env` → sub-objeto `"env"`/`"env"."vars"` → `~/.openclaw/agents/main/agent/auth-profiles.json`. Allowlist: `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `DEEPSEEK_API_KEY`, `GEMINI_API_KEY`, `ZAI_API_KEY`, `MINIMAX_API_KEY`, `ELEVENLABS_API_KEY`, `TELEGRAM_BOT_TOKEN`, `VOICE_TOOLS_OPENAI_KEY`; outras nunca são copiadas. SecretRef `source: "file"`/`"exec"` não é resolvido → `hermes config set`. (fonte: § API key resolution; § SecretRef handling)

Pós-migração: 1) ler relatório; 2) revisar `migration/openclaw/<timestamp>/archive/`; 3) **iniciar nova sessão**; 4) `hermes status`; 5) `systemctl --user restart hermes-gateway`; 6) revisar settings arquivados; 7) `hermes whatsapp` para re-parear; 8) `hermes claw cleanup` renomeia diretórios OpenClaw para `.pre-migration/`. (fonte: website/docs/guides/migrate-from-openclaw.md § After migration)

### 2.2 Importar de outros agentes

```bash
hermes plugins install agent-importers
hermes import-agent                 # auto-detecta ~/.openclaw, ~/.claude, ~/.codex, ~/.cursor
hermes import-agent claude-code|codex|cursor [--dry-run] [--source <dir>] [--overwrite --yes]
hermes import-agent --sync [--dry-run]
```
- Claude Code: `CLAUDE.md` → MEMORY.md; `permissions.allow` (`Bash(...)`) → `command_allowlist` (`Bash(npm run test:*)` vira `npm run test*`); `permissions.deny` → `approvals.deny`; `mcpServers` → `mcp_servers`; skills → `skills/claude-code-imports/`; `commands/*.md` pulados. Codex: `AGENTS.md`, `memories/*.md` → MEMORY.md; `[mcp_servers.*]`; skills → `codex-imports/`. Cursor: `AGENTS.md`, `rules/*.md|*.mdc` (frontmatter removido) → MEMORY.md; `mcp.json`; skills → `cursor-imports/`. Grok Bot: export por Bot (`grok-bot-export.json`), rotinas viram cron **pausados** (`hermes cron resume <id>` ou `--activate-routines`). OpenBot: lê `openbot.db` read-only. (fonte: website/docs/user-guide/import-from-other-agents.md § What gets imported)
- Nunca importado: credenciais (`~/.claude/.credentials.json`, `~/.codex/auth.json`, `~/.cursor/cli-config.json`); env/headers de MCP com nomes tipo `*_TOKEN`, `*_API_KEY`, `Authorization` são removidos e listados. Exceção: OpenClaw com `--migrate-secrets`. (fonte: § What is never imported)
- Preview sempre; em sessão não interativa para no preview sem `--yes`; merges dedupados; conflitos pulados por default; arquivos malformados viram erro por item. (fonte: § Behavior notes)
- Sync: digest em `~/.hermes/import-sync.json`, seguro em cron diário; nunca sobrescreve skills que você modificou. Manifesto por perfil; `hermes profile create <name> --clone --sync-imports` carrega. (fonte: § Keeping imports in sync)

### 2.3 Git worktrees

- Raiz do projeto = diretório atual (CLI) ou `terminal.cwd` (gateway). (fonte: website/docs/user-guide/git-worktrees.md § Why Use Worktrees with Hermes?)
- Na sessão: `/worktree new my-experiment` → `.worktrees/my-experiment/`, branch `hermes/my-experiment` (baseada no tip remoto recém-buscado salvo `worktree_sync: false`); `/worktree`, `/worktree list`. (fonte: § From inside a session)
- Automático: `hermes -w` (worktree descartável em `.worktrees/`, branch `hermes/hermes-<hash>`); `hermes -w -z "Fix issue #123"`. Hooks, `core.fsmonitor` e filtros clean/smudge desligados; Git LFS fica com pointers → `git lfs pull`. (fonte: § Using `hermes -w`)
- Saída com trabalho pendente: Keep (default) / Archive and remove (imprime `hermes worktree restore`) / Remove and discard. One-shot (`-q`, `-z`), cron, gateway nunca perguntam: mantém. (fonte: § Leaving a session with unfinished work)
- Sweep a cada 6 h (ticker do cron) e no start de `hermes -w`: `hermes-*`/`subagent-*` 24 h, nomeados 72 h; sujos são arquivados em `refs/hermes/archive/<tree>`; ignorados (`.env`, `node_modules/`) não são arquivados e são apagados. Comandos: `hermes worktree list`, `hermes worktree prune --dry-run`, `hermes worktree restore lane-x [--path ...]`. Config `worktrees.archive_dirty: true`, `archive_max_file_mb: 50`, `archive_retention_days: 30`, `max_total_gb: 0`, `install_state_retention_days: 14`. (fonte: § Stale worktree sweep and restore)
- Manual: `git worktree add ../repo-feature feature/x`; `git worktree remove ../repo-feature`. (fonte: § Manually with git; § Cleaning Up Worktrees Safely)

### 2.4 Anexar clientes a um host homelab headless

**Opção A — Webapp no próprio host (browser):**
```bash
hermes config set webapp.enabled true
hermes gateway restart
hermes webapp          # constrói bundle se preciso, inicia gateway, abre link de uso único
```
Link vale uma vez, em 60 s. Sem browser no host: `hermes webapp --no-open` imprime o link (mantenha privado). `hermes webapp --status` diz se serve e por que não; `hermes webapp --sign-out` desloga todas as abas. Perfil: `hermes -p work webapp`. (fonte: website/docs/user-guide/desktop.md § Use the Desktop workspace from a browser)
- De outra máquina: `webapp.host: 0.0.0.0` ou um IP (LAN/Tailscale) → exige o dashboard sign-in gate (user/senha só em LAN/VPN confiável; OAuth/OIDC para internet). Atrás de reverse proxy/túnel no mesmo host: manter host loopback e setar `webapp.public_url`. Proxy em outro container/máquina não alcança o loopback (ver docker.md, fora deste extrato). Links de uso único ficam desligados com gate. HTTPS fortemente recomendado. (fonte: mesmo §)
- Em HTTP puro não-loopback perde-se: bot screen viewer, microfone, leitura de clipboard, notificações. Alternativa: HTTPS (`webapp.public_url`) ou túnel SSH para `127.0.0.1`. (fonte: § What plain HTTP loses)
- Desktop nativo: **Settings → Web Access** (só no app nativo local) com "This network" (`http://<ip>:9120`, HTTP puro) ou "My own URL" (HTTPS → `http://127.0.0.1:<port>`, salvo como `webapp.public_url`). "Never forward that port from your router directly." (fonte: § Open it from your phone or another computer)
- Chats antigos só ficam continuáveis após `hermes sessions adopt` (ou `hermes -p <profile> sessions adopt`). (fonte: § Use the Desktop workspace from a browser)
- Terminal no Webapp: shell do host como filho do gateway; destacados mantidos 15 min, até 16 terminais, replay 1 MiB; restart/update do gateway os encerra. (fonte: § Terminal in the Webapp)

**Opção B — Desktop → Remote gateway (`hermes serve`) com user/senha (LAN/Tailscale):**
```bash
cat >> ~/.hermes/.env <<'EOF'
HERMES_DASHBOARD_BASIC_AUTH_USERNAME=admin
HERMES_DASHBOARD_BASIC_AUTH_PASSWORD=choose-a-strong-password
EOF
echo "HERMES_DASHBOARD_BASIC_AUTH_SECRET=$(openssl rand -base64 32)" >> ~/.hermes/.env
chmod 600 ~/.hermes/.env
hermes serve --host 0.0.0.0 --port 9119     # ou --host <tailscale-ip>
```
Bind não-loopback liga o auth gate. Manter `hermes serve` sob systemd/tmux; em unit systemd usar `EnvironmentFile=%h/.hermes/.env`. Alternativa sem senha em texto: `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD_HASH` (scrypt via `python -c "from plugins.dashboard_auth.basic import hash_password; print(hash_password('PW'))"`). O gateway de mensageria é processo separado que você mantém rodando. OAuth: `hermes dashboard register`. (fonte: website/docs/user-guide/desktop.md § On the backend (the remote machine))
No app: **Settings → Gateways → Saved connections → Add connection → Remote gateway**, Name único, Gateway URL `http://<host>:9119` (prefixos de reverse proxy como `/hermes` funcionam), Authentication **Session token** ou **Sign in**; **Save connection**; **Test** (HTTP + WebSocket → toast "Reachable"). Ou **Primary gateway → Connection mode → Remote gateway** (substitui o backend local). Não interativo: `HERMES_DESKTOP_REMOTE_URL` + `HERMES_DESKTOP_REMOTE_TOKEN` (ambos; só URL é erro). Verificar gate: `curl -s http://<host>:9119/api/status | jq '.auth_required, .auth_providers'` → `true` e `"basic"`. (fonte: website/docs/user-guide/desktop.md § In the app; § Troubleshooting)

**Opção C — Desktop → SSH:** Add connection → SSH, `user@host:22`, chave SSH; **Hermes path (optional)** p.ex. `/opt/hermes/bin/hermes` se o shell não interativo não tem `hermes` no PATH. Em host Linux/macOS com `hermes gateway tickets`, o app faz `hermes gateway attach --start` no gateway do host (chats continuam rodando se o SSH cair); hosts antigos e Windows usam `serve --isolated` privado (idle `dashboard.ssh_isolated_idle_grace_s`, 15 min). Forçar o caminho isolado: lançar Desktop com `--no-ssh-gateway-attach`. Sem fallback silencioso se o attach falhar. (fonte: website/docs/user-guide/multi-connection-desktop.md § Adding a connection, step by step; § The gateway registry)
Timeouts SSH: 15 s connect + 15 s forward; `desktop.ssh_connect_timeout`/`desktop.ssh_forward_timeout` (inteiros, máx 120). (fonte: website/docs/user-guide/desktop.md § SSH remote: the connection times out on a slow link)

**Contrato de cliente SSH (para clientes próprios):** `hermes gateway tickets --probe --json` (não inicia nada; JSON com `protocol`, `purposes` [`native-http`, `native-profile-create`, `native-profile-registry`, `interactive`], `windows_service_session`); `hermes gateway attach --start --json` em cada connect (gateway iniciado assim sai após ~10 min ocioso; primeiro start pós-update pode levar quase um minuto); encaminhar a porta loopback; manter um canal `hermes gateway tickets --serve --json` aberto; um ticket por requisição HTTP no header `X-Hermes-Gateway-Ticket`, sem `Origin`; tickets expiram (`expires_in` 30) e são single-use; WebSocket `/api/ws` com subprotocolos de `attach` e `hermes-gateway-ticket.<ticket>`. Erros: `absent` (exit 5), `starting`, `draining`, `incompatible`, `inaccessible`, `conflict`; `profile_scope_mismatch` (403). Probe falhou → usar caminho antigo; após probe OK, nunca fazer fallback. Sessão de serviço Windows: só `attach`, nunca `--start`. Tickets são credenciais: nunca logar. Linha de request ≤ 65536 bytes. (fonte: website/docs/developer-guide/gateway-ssh-clients.md § Client rules; § `hermes gateway tickets --serve --json`; § The WebSocket ticket)

**Sessões locais do gateway (RPC):** `session.create` com `source` `cli`/`tui`/`gui`/`acp`/`tool`/`oneshot`; `session.resume`, `prompt.submit`, `approval.respond`, `session.list`, `session.transcript`, `session.info`, `ping`, `runtime.describe`. Fechar todos os viewers mantém execução e aprovação pendente vivas. Desktop se identifica `hermes-desktop`/`desktop`, Webapp `hermes-webapp`/`webapp`. O listener fica em loopback salvo `webapp.host` wildcard/IP; `HERMES_DASHBOARD_SESSION_TOKEN` funciona como bearer/`?token=`. (fonte: website/docs/developer-guide/gateway-local-sessions.md § Gateway-owned fresh local sessions; § Deliberate behavior change: shared operator access; § Deliberately limited compatibility)

**Bots em múltiplas máquinas:** relay do Desktop exige uma janela Desktop/aba Webapp aberta; para entrega headless sempre-on usar `hermes peer add <name> --url http://host:8377 --key <API_SERVER_KEY>` (peer roda plataforma `api_server` com `API_SERVER_KEY` forte; chave em `.env` como `HERMES_PEER_<NAME>_KEY`; peers em `bot_peers`). `message_agent` em instalação headless sem Desktop exige sessão titulada exatamente `Bot Chat` (`hermes -p <bot> chat -c "Bot Chat" --create-if-missing`) e `ui_meta: { hermes-bots: {} }` em algum `profile.yaml`. Gateway atrás de NAT disca para fora mas não recebe: pôr a autoridade da sala no host alcançável ou usar Tailscale/VPN. (fonte: website/docs/user-guide/bot-mode.md § Bot Mode; § What actually makes a chat a Bot Chat; § Bot-initiated DMs across machines)

**Migração de máquina:** `hermes backup` (zip `~/hermes-backup-<timestamp>.zip`, inclui `.env` e `auth.json`, exclui checkout/venvs/caches/browser profiles/pids) → `scp` → `hermes import <zip>` → `hermes setup`. Por perfil: `hermes profile export work ./work-backup.tar.gz` / `hermes profile import ./work-backup.tar.gz work` (sem credenciais). Fallback: `rsync -av --exclude='hermes-agent' ~/.hermes/ newmachine:~/.hermes/`. `hermes backup --quick` não substitui o full. (fonte: website/docs/reference/faq.md § Exporting Hermes to another machine; § `hermes backup` vs `hermes profile export`)

---

## 3. Logs

| Arquivo (em `<HERMES_HOME>/logs/`) | Nível | Rotação (maxBytes × backups) | Quando existe | Fonte |
|---|---|---|---|---|
| `agent.log` | `logging.level` (default INFO) — "everything" | `logging.max_size_mb` (default 5 MB) × `logging.backup_count` (default 3) | sempre | hermes_logging.py (`setup_logging`) |
| `errors.log` | WARNING+ | 2 MB × 2 | sempre | hermes_logging.py |
| `gateway.log` | INFO+, só loggers de componente gateway (`gateway`, `hermes_plugins`, `plugins.platforms`, `agent.memory_caller_scope`) | 5 MB × 3 | `mode="gateway"` | hermes_logging.py (`COMPONENT_PREFIXES`) |
| `gui.log` | INFO+ (dashboard/TUI-gateway) | 10 MB × 5 | `mode="gui"` | hermes_logging.py |
| `gateway-stdio.log` | stdout/stderr de gateway destacado, redigido | não documentado | gateway detached | hermes_logging.py (`_RedactingStdio`) |
| `desktop.log` | boot do Desktop, saída do backend, tracebacks, `Hermes backend exited (1)` + `Recent backend output:` | não documentado | Desktop | website/docs/user-guide/desktop.md § The local backend stopped in the background |
| `desktop-chromium.log` | erros do Chromium (Linux), linha `FATAL:` | não documentado | Desktop Linux | website/docs/user-guide/desktop.md § Failed turns name the failing layer |
| `update.log`, `update_receipts/latest.json` | saída detalhada de build/update; recibos JSON (`outcome`, `followups`) no home **raiz** | não documentado | `hermes update` | website/docs/developer-guide/cli-internals.md § Update pipeline; website/docs/user-guide/desktop.md § Updating |
| `process-results/` | recibos redigidos de processos terminados | idade/contagem | terminal tool | website/docs/developer-guide/tools-runtime.md § Terminal/runtime environments |

- Todos via uma fila assíncrona e `RedactingFormatter` ("secrets never reach disk"). Formato: `%(asctime)s %(levelname)s%(session_tag)s %(name)s: %(message)s` (tag de sessão por thread). No Windows usa `concurrent-log-handler`; se `portalocker` falhar, cai para rotação stdlib **sem rollover** e avisa uma vez ("concurrent-log-handler unavailable on this Windows install ..."). Loggers ruidosos (`openai`, `httpx`, `httpcore`, `asyncio`, `urllib3`, `websockets`, `modal`, `grpc`...) fixados em WARNING. Processo multi-perfil roteia registros por home de perfil. (fonte: hermes_logging.py)
- Verbosidade: `config.yaml` → `logging.level`, `logging.max_size_mb`, `logging.backup_count` (overlay gerenciado pode fixá-los); `--verbose`/`-v` adiciona handler de console DEBUG (`%(asctime)s - %(name)s - %(levelname)s...`, `datefmt="%H:%M:%S"`). Env var de nível de log: não documentado. (fonte: hermes_logging.py `setup_verbose_logging`, `_read_logging_config`)
- Verbosidade na conversa (não nos logs): `display.tool_progress: off|new|all|verbose`; `/verbose` cicla (no gateway requer `display.tool_progress_command: true`); exige restart do gateway após editar. (fonte: website/docs/reference/faq.md § Controlling what shows up in Telegram)
- Comandos: `hermes logs` (AGENTS.md § Project Structure); `hermes logs gui -f` (desktop.md § Failed turns name the failing layer); `hermes logs update` (cli-internals.md § Update pipeline); `hermes logs --component` (hermes_logging.py, comentário de `COMPONENT_PREFIXES`: componentes `gateway`, `agent`, `tools`, `cli`, `cron`); `cat ~/.hermes/logs/gateway.log | tail -50` (faq.md § Bot not responding to messages); `grep thread=bg-review` implícito em `logs/agent.log` (faq.md § Context length exceeded); `hermes debug share --nous` envia bundle redigido (desktop.md § Failed turns name the failing layer).

---

## 4. Catálogo de problemas

Formato: **Sintoma** → causa → correção → verificação.

### 4.1 Instalação / ambiente

- **`hermes: command not found` após instalar** → shell não recarregou PATH → `source ~/.bashrc` / `source ~/.zshrc` ou novo terminal; se não usar shell padrão, `export PATH="$HOME/.local/bin:$PATH"` → `which hermes`, `ls ~/.local/bin/hermes`. (fonte: website/docs/reference/faq.md § `hermes: command not found` after installation)
- **Versão de Python não suportada** → instalações first-party exigem **Python 3.14** (o range `>=3.11,<3.15` do `pyproject.toml` é só para o updater) → não trocar o interpretador de app/container instalado; `hermes doctor` e o método de update da instalação; fonte manual: development setup. (fonte: website/docs/reference/faq.md § Unsupported Python version)
- **Comandos do terminal: `node: command not found` (ou nvm, pyenv, asdf)** → snapshot por sessão roda `bash -l`, que não lê `~/.bashrc`; comum sob systemd → Hermes já auto-sourcea `~/.bashrc`; senão `terminal.shell_init_files: [~/.zshrc, ~/.nvm/nvm.sh, /etc/profile.d/cargo.sh]` (ao definir a lista, `~/.bashrc` deixa de ser incluído automaticamente); desligar com `terminal.auto_source_bashrc: false`. PATH sempre completado com dirs de sistema, runtime Hermes e `~/.local/bin` → rodar comando pelo agente e checar. Arquivos ausentes são ignorados silenciosamente; sintaxe só-zsh pode errar. (fonte: website/docs/reference/faq.md § Terminal commands say `node: command not found`)
- **`uv: command not found`** → `curl -LsSf https://astral.sh/uv/install.sh | sh` + `source ~/.bashrc`. (fonte: website/docs/reference/faq.md § `uv: command not found`)
- **Permission denied durante install** → não usar sudo; limpar `sudo rm /usr/local/bin/hermes`; reexecutar `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash`. (fonte: website/docs/reference/faq.md § Permission denied errors during install)
- **Permission denied em `source ~/.zshrc`** → permissões erradas do rc → `ls -la ~/.zshrc`; `chmod 644 ~/.zshrc`; ou `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc`. (fonte: website/docs/reference/faq.md § Permission denied when reloading shell after install)
- **Windows Defender marca `uv.exe`** → falso positivo → verificação por `gh attestation verify`; exclusão da **pasta** `%LOCALAPPDATA%\hermes\bin`, não do hash. (fonte: README.md § Troubleshooting)
- **Dependências Python danificadas (Desktop)** → `hermes pm repair`, reiniciar Desktop; não apagar `venv` "adivinhados". (fonte: website/docs/user-guide/desktop.md § Failed turns name the failing layer)
- **Desktop sumiu após `hermes update`** → update antigo apagou `apps/desktop/release/` → se `HERMES_HOME/desktop-build-stamp.json` existe o próximo update reconstrói; manual: `hermes desktop --build-only --force-build`. Em servidor headless sem uso de GUI: `hermes uninstall --gui` faz updates pularem o desktop. (fonte: website/docs/user-guide/desktop.md § The app vanished after `hermes update`; § Uninstalling)
- **"Build desktop app" travado com `retrying attempt=…`** → GitHub bloqueado → `ELECTRON_MIRROR=...`; zip corrompido: apagar `~/.cache/electron/electron-*.zip`; mirrors npm em `$HERMES_HOME/npmrc`. (fonte: website/docs/user-guide/desktop.md § "Build desktop app" stuck on Electron download)
- **Updates: `docker`/`nix`/`apt`** não são atualizáveis in-place; o updater informa o comando externo. Exit 0 após commit mesmo com follow-ups `⚠`; exit 2 = recusado/concorrente; exit 1 = nada commitado/rollback; 130 = Ctrl-C pós-commit. (fonte: website/docs/developer-guide/cli-internals.md § Update pipeline)

### 4.2 Modelos / providers

- **Modelo diz que "Hermes policy"/"Hermes guardrails" recusou** → modelo não sabe por que recusou; atribuição em prosa pode ser alucinação; enforcement do Hermes é explícito (tool error nomeando comando/caminho, ou prompt de aprovação) → `/status`; checar se houve tool error real; repetir em sessão nova com outro modelo; reportar texto exato do tool error. (fonte: website/docs/reference/faq.md § The agent says "Hermes policy" or "Hermes guardrails" refused my request)
- **"…refused this request because of a policy on your account"** (ex.: `this user has been blocked for a previous policy violation`, mesmo em HTTP 200 do OpenRouter) → recusa de conta; Hermes envia uma vez, não faz retry nem rota credencial, vai para fallback → checar conta/privacidade no provider, `/model`, `hermes fallback add`. (fonte: website/docs/reference/faq.md § "…refused this request because of a policy on your account")
- **"Could not open a stream to `<host>` after N attempts (request X KB)"** → todas as conexões falharam antes do 1º evento (nada cobrado) → request grande (centenas de KB) e chats curtos OK: endpoint/proxy rejeita corpo → aumentar limite de corpo ou `/compress`; request pequeno: endpoint inalcançável → checar `base_url`, `/retry` → `logs/agent.log` tem a cadeia de exceções por tentativa. (fonte: website/docs/reference/faq.md § "Could not open a stream to `<host>` after N attempts")
- **Respostas de chat: "interrupted mid-request"** (`Connection reset by peer`, EOF, `RemoteProtocolError`) → endpoint vivo, conexão cortada → `/retry`; **"not running or is unreachable"** (`Connection refused`, DNS) → subir servidor/checar `base_url`, `/retry`, `hermes doctor`; **"could not reach"** (`APIConnectionError` genérico) → `/retry`, `hermes doctor`, exceção crua em `hermes logs`. (fonte: website/docs/reference/faq.md § Messaging replies)
- **`/model` só mostra um provider** → `/model` só alterna entre providers já configurados → sair e rodar `hermes model`; nova sessão. (fonte: website/docs/reference/faq.md § `/model` only shows one provider)
- **API key não funciona** → chave ausente/expirada/provider errado → `hermes config show`; `hermes model`; `hermes config set OPENROUTER_API_KEY sk-or-v1-...`; checar conflitos em `~/.hermes/.env`. (fonte: website/docs/reference/faq.md § API key not working)
- **Model not found** → ID errado → `hermes model`; `hermes config set model.default anthropic/claude-opus-4.7`; `hermes chat --model ...`. (fonte: website/docs/reference/faq.md § Model not available / model not found)
- **HTTP 400 no primeiro uso** → nome de modelo não existe/sem acesso; no OpenRouter, falta de crédito ou modelo pago → `hermes config show | head -20`; `hermes model`; `hermes chat -q "hello" --model anthropic/claude-opus-4.7`. (fonte: website/docs/reference/faq.md § Error 400 on first agent run)
- **429** → rate limit → esperar; plano maior; trocar modelo; `hermes chat --provider <alternative>`. (fonte: website/docs/reference/faq.md § Rate limiting (429 errors))
- **Context length exceeded** → conversa longa ou contexto detectado errado → `/compress`, `hermes chat` novo, modelo com janela maior; verificar linha de startup `📊 Context limit: 128000 tokens` ou `/usage`; fixar `model.context_length` ou `providers.<x>.models.<m>.context_length` (`custom_providers:` legado é auto-migrado). (fonte: website/docs/reference/faq.md § Context length exceeded)
- **`Context length exceeded: compression could not reduce the rebuilt request below the safe threshold`** (llama.cpp loga `stop processing: n_tokens = 65535, truncated = 1`) → `context_length` maior que `-c`/`--ctx-size` real do servidor → igualar. (fonte: mesmo §)
- **"The model server rejected this request as too large, but this conversation is only about N tokens…"** → servidor local single-slot (LM Studio, Ollama) ocupado por outra request, tipicamente memory review de fundo (`thread=bg-review` em `logs/agent.log`) → esperar e `/retry`; se recorrente sem outro processo: subir contexto do servidor ou baixar `model.context_length`. Providers hospedados nunca recebem essa mensagem. (fonte: mesmo §)
- **Ollama com `num_ctx` customizado** → `/api/show` reporta o máximo, não o efetivo → setar context length no Hermes. Mínimo do Hermes: 64000. (fonte: website/docs/reference/faq.md § Can I use it offline / with local models?)
- **Timeouts com modelos locais** → Hermes já relaxa (read timeout 120s→1800s, stale detection off) → `HERMES_STREAM_READ_TIMEOUT=1800` no `.env`. (fonte: mesmo §)

### 4.3 Terminal / tools / MCP

- **Comando bloqueado como perigoso** → padrão destrutivo → revisar e `y`; pedir alternativa. (fonte: website/docs/reference/faq.md § Command blocked as dangerous)
- **`sudo` não funciona via gateway** → sem TTY para senha → evitar; NOPASSWD específico em `/etc/sudoers`; ou `hermes chat`. (fonte: website/docs/reference/faq.md § `sudo` not working via messaging gateway)
- **Docker backend não conecta** → daemon parado/permissão → `docker info`; `sudo usermod -aG docker $USER`; `newgrp docker` → `docker run hello-world`. (fonte: website/docs/reference/faq.md § Docker backend not connecting)
- **MCP não conecta** → binário/runtime ausente → `cd ~/.hermes/hermes-agent && python -c "import pm; pm.sync_venv(['mcp'], explicit=True)"`; `node --version`; `npx -y @modelcontextprotocol/server-filesystem /path`; checar `mcp_servers` no config. (fonte: website/docs/reference/faq.md § MCP server not connecting)
- **Tools do MCP não aparecem** → discovery falhou/filtrado/capability ausente → logs; servidor responde `tools/list`; revisar `tools.include`, `tools.exclude`, `tools.resources`, `tools.prompts`, `enabled`; `/reload mcp` → `hermes config show | grep -A 12 mcp_servers`. (fonte: website/docs/reference/faq.md § Tools not showing up from MCP server)
- **Timeout de MCP** → servidor lento ou crashou (crash mid-request aparece como timeout) → aumentar timeout, checar processo, rede; ler logs do **próprio servidor MCP**. (fonte: website/docs/reference/faq.md § MCP timeout errors)
- **WSL2 controlando Chrome do Windows** → preferir `chrome-devtools-mcp` via `cmd.exe`/`powershell.exe` a `/browser connect`. (fonte: website/docs/reference/faq.md § I run Hermes in WSL2)

### 4.4 Gateway / mensageria

- **Bot não responde** → gateway parado, não autorizado ou usuário fora da allowlist → `hermes gateway status`; `hermes gateway start`; `cat ~/.hermes/logs/gateway.log | tail -50`. (fonte: website/docs/reference/faq.md § Bot not responding to messages)
- **Mensagens não entregues** → rede, token expirado, webhook → `hermes gateway setup`; logs; plataformas webhook (Slack, WhatsApp) precisam servidor público. (fonte: website/docs/reference/faq.md § Messages not delivering)
- **Quem pode falar com o bot?** → modos Allowlist / DM pairing / Open (não recomendado) em `config.yaml`. (fonte: website/docs/reference/faq.md § Allowlist confusion)
- **Gateway não inicia** → deps, conflito de porta, tokens → `cd ~/.hermes/hermes-agent && python -c "import pm; pm.sync_venv(['messaging'], explicit=True)"`; `lsof -i :8080`; `hermes config show`. (fonte: website/docs/reference/faq.md § Gateway won't start)
- **WSL: gateway cai / `hermes gateway start` falha** → systemd do WSL não confiável → `hermes gateway run`, `tmux new -s hermes 'hermes gateway run'`, ou `nohup hermes gateway run > ~/.hermes/logs/gateway.log 2>&1 &`; ou habilitar `[boot] systemd=true` em `/etc/wsl.conf`, `wsl --shutdown`, verificar `systemctl is-system-running` ("running"/"degraded"). (fonte: website/docs/reference/faq.md § WSL: Gateway keeps disconnecting)
- **macOS: `node not found`/`ffmpeg not found` no gateway** → launchd herda PATH mínimo → `hermes gateway install` (re-snapshot do PATH) + `hermes gateway start` → `PlistBuddy -c "Print :EnvironmentVariables:PATH" ~/Library/LaunchAgents/ai.hermes.gateway.plist`. Equivalente systemd para Linux: não documentado aqui (ver `shell_init_files` acima). (fonte: website/docs/reference/faq.md § macOS: Node.js / ffmpeg / other tools not found by gateway)
- **Dois perfis com o mesmo bot token** → não suportado: o segundo gateway falha ao conectar → um bot por perfil. (fonte: website/docs/reference/faq.md § Can two profiles share the same bot token?)
- **Vários agentes num número WhatsApp** → Baileys = uma sessão por número → um perfil com `/personality`/AGENTS.md, cron, números separados, ou Telegram/Discord. (fonte: website/docs/reference/faq.md § Running multiple agents on one WhatsApp number)
- **Telegram mostra logs/raciocínio** → `display.tool_progress: "off"` (ou `new`), restart do gateway. (fonte: website/docs/reference/faq.md § Controlling what shows up in Telegram)
- **Limite de 100 slash commands no Telegram / skills somem** → `skills.platform_disabled.telegram: [...]` via `hermes skills config`, **restart** (`hermes gateway restart`); descrições truncadas a 40 chars; pode ser limite de payload total. (fonte: website/docs/reference/faq.md § Managing skills on Telegram)
- **Thread compartilhada** → maioria das plataformas chaveia por usuário; Slack chaveia por thread; Discord por canal. (fonte: website/docs/reference/faq.md § Shared thread sessions)
- **Sem destino para cron/proativos** → `/sethome` no chat. (fonte: website/docs/guides/tips.md § Set a Home Channel)

### 4.5 Desktop / Webapp / SSH remoto

- **"Connection test failed"** → `hermes serve` parado, porta fechada, token velho → corrigir e **Test**. (fonte: website/docs/user-guide/multi-connection-desktop.md § Troubleshooting)
- **Agente aparece mas não abre** → perna WebSocket falha com HTTP OK: proxy/firewall/guard de origem bloqueando `/api/ws`. (fonte: mesmo §)
- **Gateway remoto some do roster** → backend fora; Desktop redial a cada 30 s. **"Update Hermes Desktop to chat with agents on other connections"** → atualizar app. **"Could not save the connection"** → Name ausente/duplicado, URL ou SSH host malformado. (fonte: mesmo §)
- **401 / "Invalid credentials"** → não bate com `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`/`_PASSWORD` (erro genérico, sem oráculo) → `curl .../api/status`. **Deslogado a cada restart** → `HERMES_DASHBOARD_BASIC_AUTH_SECRET` estável. **Secret literal `$(openssl rand -base64 32)`** (receita antiga) → `grep BASIC_AUTH_SECRET ~/.hermes/.env`, regenerar e reiniciar. **Connection refused/timeout** → bind em `127.0.0.1` (default) ou firewall → `0.0.0.0` ou IP tailscale. **Label "Sign in with your identity provider"** → probe falhou; não é bypass. (fonte: website/docs/user-guide/desktop.md § Troubleshooting; § On the backend)
- **`ssh timed out after 15000ms`** → aumentar `desktop.ssh_connect_timeout`/`ssh_forward_timeout` (≤120); valor inválido loga `desktop.ssh_connect_timeout was ignored`. `ConnectTimeout` do `~/.ssh/config` não vale. (fonte: website/docs/user-guide/desktop.md § SSH remote)
- **"The host key has CHANGED since you last connected"** → `ssh-keygen -R <host>`, **Retry**. (fonte: website/docs/user-guide/desktop.md § "The host key has CHANGED...")
- **SSH Test: "Hermes is not installed on the remote host"** → shell não interativo sem `hermes` no PATH → preencher **Hermes path**. Em login shell `zsh`, netos de probe travado podem ficar órfãos. (fonte: website/docs/user-guide/multi-connection-desktop.md § Adding a connection, step by step)
- **Chat parado mas "Connected"** → status bar → **Reconnect gateway**. (fonte: website/docs/user-guide/desktop.md § Reconnect without restarting the app)
- **"Hermes stopped working in the background" / "keeps crashing"** → backend local morreu (3 restarts em 2 min param o respawn) → ver traceback em `desktop.log`. (fonte: website/docs/user-guide/desktop.md § The local backend stopped in the background)
- **Webapp não servido** → porta ocupada, sign-in exigido sem provider, ou `webapp/session-token` ilegível → `hermes webapp --status`, corrigir, `hermes gateway restart` (porta ocupada também troca o sign-in: rodar `hermes webapp` de novo). (fonte: website/docs/user-guide/desktop.md § Use the Desktop workspace from a browser)
- **Chat antigo não continua no Webapp** → `hermes sessions adopt`. (fonte: mesmo §)
- **Cartão de erro por camada** (provider/model, endpoint, streaming, auth, billing, gateway, runtime local, disco): Retry, "Limit resets at HH:mm", Switch provider, Open logs (em remoto: "Open Desktop logs" — logs do agente ficam na máquina remota), Send diagnostics. (fonte: website/docs/user-guide/desktop.md § Failed turns name the failing layer)
- **Rate limit da API GitHub no check de update (source build)** → `GITHUB_TOKEN`/`GH_TOKEN` ou `gh auth token`. (fonte: website/docs/user-guide/desktop.md § Updating)
- **SSH client quebrado no Windows** → `desktop.ssh_path`. (fonte: website/docs/user-guide/desktop.md § Windows: the SSH client is missing or broken)

### 4.6 Memória / sessões

- **"Falei e ele esqueceu na mesma sessão"** → snapshot de memória congelado no início da sessão (gravado em disco imediatamente; visível na próxima sessão) → por design. (fonte: website/docs/guides/troubleshooting-agent-quality.md § 4)
- **Não lembra discussão da semana passada** → memória limitada (2.200 chars ~800 tokens MEMORY.md; 1.375 ~500 USER.md), só fatos curados → pedir `session_search`; `hermes journey list`; header `[67% — 1,474/2,200 chars]`. (fonte: § 5. Memory is bounded and curated)
- **Perdeu detalhe após sessão longa** → compressão (`protect_last_n` 20, `protect_first_n: 3`; `compression.in_place: true` arquiva soft e mantém id; `false` = nova sessão ligada, "my project #2") → `session_search`, `/compress focus <topic>`, `hermes -c "my project"`. (fonte: § 7. Compression side-effects)
- **Skills importadas não aparecem** → só em nova sessão; `/skills`. (fonte: website/docs/guides/migrate-from-openclaw.md § Skills not appearing after migration)
- **Dois agentes no mesmo perfil** → ambos escrevem memória e leem as escritas do outro; degrada → um agente por perfil; memória compartilhada via external memory provider. (fonte: website/docs/reference/faq.md § Do profiles share memory or sessions?)
- **Diretório em `profiles/` não listado** → sem arquivo de identidade → não é perfil; `-p` diz ausente; `profile create` recusa sobrescrever. (fonte: website/docs/reference/faq.md § How many profiles can I run?)
- **OpenClaw: "OpenClaw directory not found"** → `--source`. **"No provider API keys found"** → checar 4 locais; SecretRef file/exec via `hermes config set`. **TTS voice não migrou** → `hermes config set tts.elevenlabs.voice_id YOUR_VOICE_ID`. (fonte: website/docs/guides/migrate-from-openclaw.md § Troubleshooting)

### 4.7 Performance / custo

- **Respostas lentas** → modelo grande, latência, muitas tools → modelo menor; `hermes chat -t "terminal"`; VRAM suficiente. (fonte: website/docs/reference/faq.md § Slow responses)
- **Uso alto de tokens** → conversas longas, prompt fixo grande → `hermes prompt-size` (offline, quebra por bloco); `/compress`; `/usage`; desligar toolsets (`hermes tools`) e skills (`hermes skills`). (fonte: website/docs/reference/faq.md § High token usage)
- **Sessão longa demais** → `/compress`; `hermes chat`; `hermes chat --continue`. (fonte: website/docs/reference/faq.md § Session getting too long)
- **Custo sobe após troca de modelo** → `/model`, fallback automático ou rotação de credential pool invalidam o cache de prompt. (fonte: website/docs/guides/tips.md § Don't Break the Prompt Cache; website/docs/reference/faq.md § Using different models for different tasks)

### 4.8 Qualidade ("ficou mais burro") — checklist em ordem

| Sintoma | Primeiro comando | Causa provável |
|---|---|---|
| Tudo menos capaz | `/model` (ou `/status`) | Sessão em outro modelo (`/model <name>` é session-only salvo `model.persist_switch_by_default: true`; `--global` persiste; Models page do dashboard só vale para novas sessões) |
| Sessão longa degradando | `/usage`, `/context` | Pressão de contexto → `/compress`, `/compress here [N]`, `/new` |
| Limite cedo demais | linha de startup / `/usage` | Context length detectado errado (edições de `model.context_length`/`compression.*` valem na próxima mensagem do gateway, sem restart) |
| Esqueceu algo desta sessão | — | Snapshot congelado |
| Esqueceu semana passada | `session_search` | Memória limitada |
| Perdeu habilidade | `/skills`, `/reload skills`, `/tools list`, `/context all` | Skill/toolset não carregado (`/tools enable`) |
| Perdeu detalhe antigo | `/usage`, `/context` | Compressão |
(fonte: website/docs/guides/troubleshooting-agent-quality.md § Quick reference; §§ 1–7)

---

## 5. Boas práticas (aplicar por padrão)

- Prompts específicos e com contexto à frente (caminhos, erros, comportamento esperado); deixar o agente usar tools; checar skills antes de prompts longos. (fonte: website/docs/guides/tips.md § Getting the Best Results)
- `AGENTS.md` na raiz do projeto para regras recorrentes (top-level carregado no início; subdiretórios descobertos sob demanda via `subdirectory_hints.py`); `SOUL.md` para persona durável; `.cursorrules`/`.cursor/rules/*.mdc` também lidos. Manter enxutos: contam no budget de cada mensagem. (fonte: website/docs/guides/tips.md § Context Files)
- Memória = fatos ("what"); skills = procedimentos ("how"); criar skill para tarefas de 5+ passos repetidas; pedir "clean up your memory" perto da capacidade. (fonte: website/docs/guides/tips.md § Memory & Skills)
- Não quebrar o cache de prompt: evitar trocas frequentes de modelo em sessões longas; preferir delegação (`delegation.model`/`delegation.provider`) ou sessão nova. (fonte: website/docs/guides/tips.md § Don't Break the Prompt Cache; website/docs/reference/faq.md § Using different models for different tasks)
- `/compress` antes de bater no limite; `/usage` periódico; `/insights` (30 dias); `hermes prompt-size`. (fonte: website/docs/guides/tips.md § Use /compress Before Hitting Limits)
- `delegate_task` para trabalho paralelo; `execute_code` para operações em lote. (fonte: website/docs/guides/tips.md § Delegate for Parallel Work; § Use execute_code for Batch Operations)
- Mensageria: `/sethome`; `/title` para nomear sessões (`hermes sessions list`, `hermes -r "auth-refactor"`); DM pairing com `hermes pairing approve telegram XKGH5N7P`; `tool_progress` em `new`/`off`. Sessões persistem até `/new`/`/reset`. (fonte: website/docs/guides/tips.md § Messaging Tips)
- Segurança: backend Docker/Daytona para código não confiável (`TERMINAL_ENV=docker`, `TERMINAL_DOCKER_IMAGE=hermes-sandbox:latest` no `.env`); preferir "session" a "always" nas aprovações; não desligar approval em produção; nunca `GATEWAY_ALLOW_ALL_USERS=true` em bot com terminal; usar `TELEGRAM_ALLOWED_USERS`, `DISCORD_ALLOWED_USERS` ou `GATEWAY_ALLOWED_USERS`. (fonte: website/docs/guides/tips.md § Security)
- Worktrees: um por experimento; commits frequentes; checkpoints/`/rollback` como rede; não rodar Hermes na raiz do repo bare. (fonte: website/docs/user-guide/git-worktrees.md § Best Practices)
- Remoto: Webapp/serve via SSH tunnel, Tailscale ou VPN; user/senha só em rede confiável, OAuth para internet; HTTPS/WSS fora de rede privada. (fonte: website/docs/user-guide/desktop.md § Use the Desktop workspace from a browser; § In the app)
- Um agente por perfil; um bot token por perfil. (fonte: website/docs/reference/faq.md § Profiles)
- `hermes update` uma vez cobre todos os perfis e reinicia a frota de gateways (systemd `hermes-gateway*` / launchd `ai.hermes.gateway*`) com drain (SIGUSR1). (fonte: website/docs/reference/faq.md § What happens when I run `hermes update`?; website/docs/developer-guide/cli-internals.md § Update pipeline)
- Ao reportar bug: OS, `python3 --version`, `hermes --version`, erro completo. (fonte: website/docs/reference/faq.md § Still Stuck?)

---

## 6. Armadilhas e avisos

- Em backends de container (Docker, Modal, Daytona, Singularity) as checagens de comando perigoso são **puladas** — o container é a fronteira; travar as imagens. (fonte: website/docs/guides/tips.md § Command Approval Is Your Safety Net)
- "always" na aprovação grava permanentemente em `command_allowlist`. (fonte: website/docs/guides/tips.md § Review Before Choosing "Always"; website/docs/developer-guide/tools-runtime.md § The DANGEROUS_PATTERNS approval flow)
- Usuário logado no Webapp = comandos arbitrários como o usuário do SO que roda Hermes; nunca expor sem sign-in provider. Quem acessa o Webapp usa **todos** os gateways salvos naquela máquina com as credenciais salvas. (fonte: website/docs/user-guide/desktop.md § Use the Desktop workspace from a browser; § Reach your other gateways from one Webapp)
- `gateway-connections.json`/`gateway-connection-tokens.json` guardam segredos em texto plano (proteção = 0600); keychain não se aplica. (fonte: website/docs/user-guide/multi-connection-desktop.md § Security notes)
- Link de uso único do `hermes webapp --no-open` autentica quem o abrir primeiro. Tickets de gateway são credenciais — não logar. (fonte: website/docs/user-guide/desktop.md § Use the Desktop workspace from a browser; website/docs/developer-guide/gateway-ssh-clients.md § The WebSocket ticket)
- O nome `client` em `session.create` não é verificado — nunca conceder nada com base nele. (fonte: website/docs/developer-guide/gateway-local-sessions.md § Naming the client)
- Gateway iniciado por `ensure`/Desktop não tem idle shutdown; um iniciado por `attach --start` sai após ~10 min ocioso. (fonte: website/docs/user-guide/multi-connection-desktop.md § Agents across gateways; website/docs/developer-guide/gateway-ssh-clients.md § Client rules)
- "Update all instances" pula SSH anexado ao gateway do host (rodar `hermes update` no host) e Hermes Cloud; Docker/Nix recusam update. (fonte: website/docs/user-guide/multi-connection-desktop.md § Updating every instance at once)
- Mudanças de `display.*` e `skills.platform_disabled` exigem restart do gateway; menu do Telegram só reconstrói no startup. (fonte: website/docs/reference/faq.md § Managing skills on Telegram)
- `terminal.shell_init_files` definido remove o auto-source de `~/.bashrc`. (fonte: website/docs/reference/faq.md § Terminal commands say `node: command not found`)
- `hermes backup` inclui `.env`/`auth.json`; um arquivo pode existir com dados faltando — revisar o relatório de arquivos pulados antes de apagar a origem. (fonte: website/docs/reference/faq.md § `hermes backup` vs `hermes profile export`)
- Quick snapshots de update são recuperação de perda de arquivo, não rollback de código; rollback é `--backup` full. (fonte: website/docs/developer-guide/cli-internals.md § Update pipeline)
- Ignorados (`.env` copiados, caches) em worktrees são apagados no sweep sem arquivar. (fonte: website/docs/user-guide/git-worktrees.md § Stale worktree sweep and restore)
- WhatsApp exige re-pareamento QR após migração; idle/daily reset do OpenClaw não migram. (fonte: website/docs/guides/migrate-from-openclaw.md § After migration)
- `message_agent` não aparece em instalação headless sem os dois marcadores (título `Bot Chat` + `ui_meta.hermes-bots`). (fonte: website/docs/user-guide/bot-mode.md § What actually makes a chat a Bot Chat)
- Relay cross-machine de Bots depende do Desktop aberto (entrega até ~26/~52 min, depois `delivery_timeout`); para headless use `hermes peer`. `peer dm` que estoura a conexão já entregou — não reenviar. (fonte: website/docs/user-guide/bot-mode.md § Messaging across connected machines; § Bot-initiated DMs across machines)
- Docs: novos `HERMES_*` env vars para config não-secreta são rejeitados pelo projeto — comportamento vai em `config.yaml`. (fonte: AGENTS.md § Contribution rubric)

---

## 7. Lacunas e contradições

1. **Compressão e id de sessão**: agent-loop.md diz que a compressão gera "A new session lineage ID ... (compression creates a 'child' session)"; troubleshooting-agent-quality.md diz que com o default `compression.in_place: true` a sessão mantém um id durável (rotação só com `in_place: false`). (fontes: website/docs/developer-guide/agent-loop.md § What Happens During Compression; website/docs/guides/troubleshooting-agent-quality.md § 7)
2. **Nome da tool de tarefas**: `todo` (agent-loop.md § Agent-Level Tools) vs `todo_list` (tools-runtime.md § Agent-loop tools).
3. **Caminhos de código divergentes**: approval em `tools/approval.py` (architecture.md § Directory Structure) vs `approval/gate.py` (agent-loop.md, tools-runtime.md); backends em `tools/environments/` (architecture.md) vs `terminal_backends/*` (tools-runtime.md).
4. **Contagens**: tools 70+/~28 toolsets (architecture.md) vs 60+ (index.mdx) vs 40+ (README.md); diagrama "Terminal (7 backends)" vs texto "6 built-in + plugin"; plataformas 25+ (architecture.md, AGENTS.md) vs 20+ (index.mdx).
5. **DM pairing**: FAQ diz "First user to message in DM claims exclusive access"; tips.md descreve código de pareamento aprovado com `hermes pairing approve`. (fontes: website/docs/reference/faq.md § Allowlist confusion; website/docs/guides/tips.md § DM Pairing for Team Access)
6. **`gateway.log` e nohup**: FAQ sugere `nohup hermes gateway run > ~/.hermes/logs/gateway.log 2>&1 &`, mas `gateway.log` já é escrito por um `RotatingFileHandler` (5 MB × 3); stdout de gateway destacado vai, segundo o código, para `logs/gateway-stdio.log`. Interação entre os dois escritores: não documentado. (fontes: website/docs/reference/faq.md § WSL; hermes_logging.py)
7. **Porta 8080**: FAQ manda checar `lsof -i :8080` sem dizer qual componente usa 8080; serve usa 9119, Webapp 9120, `api_server` de exemplo 8377. Não documentado.
8. **Desktop remoto**: desktop.md diz "The desktop app does not start [`hermes serve`] for you", mas para SSH o app faz `attach --start` ou inicia `serve --isolated`. (fontes: website/docs/user-guide/desktop.md § Connecting to a remote backend; website/docs/user-guide/multi-connection-desktop.md § Adding a connection)
9. **Nome da página de settings**: "Settings → Gateways" (desktop.md, multi-connection-desktop.md) vs "Settings → Connections" (bot-mode.md) vs "Settings → Gateway" (desktop.md § host key).
10. **Retomar por título**: `hermes -r "..."` (tips.md) vs `hermes -c "my project"` (troubleshooting-agent-quality.md); `/resume` ou `hermes chat --resume` (agent-loop.md); `hermes chat --continue` (faq.md).
11. **Restart após config**: `display.*`/skills exigem restart do gateway; `model.context_length`/`compression.*` não. Regra geral de quais chaves são hot-reload: não documentado.
12. **Iteration budget**: default 500 (`agent.max_turns`), mas a migração OpenClaw limita o valor importado a 200 — nada explica o motivo. (fontes: agent-loop.md § Iteration Budget; migrate-from-openclaw.md § Agent behavior)
13. **systemd no Linux**: unit `hermes-gateway` aparece (`systemctl --user restart hermes-gateway`; updater reinicia `hermes-gateway*`), mas criação/conteúdo da unit e como o gateway sob systemd captura PATH (equivalente ao re-snapshot do macOS) não estão nestes arquivos.
14. **Env var para nível de log**: não documentado (só `logging.level` no config e `-v`).
15. **Local de `jobs.json`, venv e `guest_handoff.json`** ("beside the shared Nous store"): não documentado nestes arquivos.
16. **Dois processos no host remoto**: desktop.md trata `hermes serve` e o gateway de mensageria como processos separados, enquanto `How it works` e bot-mode.md dizem que um gateway por host serve CLI, TUI, Desktop e mensageria. Quando usar `serve` vs só o gateway (com Webapp/attach) para um homelab: não explicitado.
17. **Telemetria**: FAQ diz "does not collect telemetry"; desktop.md menciona "optional metrics" no setup guide e "Send diagnostics" (com consentimento). Escopo das métricas opcionais: não documentado aqui.
