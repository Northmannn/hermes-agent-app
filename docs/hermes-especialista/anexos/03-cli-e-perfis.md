# 03 — CLI, TUI, slash commands e perfis (Hermes Agent)

Escopo: superfície de linha de comando (`hermes …`), slash commands (CLI/TUI/gateway de mensagens) e perfis. Fontes lidas integralmente (repo `NousResearch/hermes-agent`, commit a58c96e):
`website/docs/reference/cli-commands.md`, `reference/slash-commands.md`, `reference/profile-commands.md`, `reference/cli-symbols.md`, `user-guide/cli.md`, `user-guide/tui.md`, `user-guide/profiles.md`. Caminhos de fonte abaixo são relativos a `website/docs/`.

---

## 1. Modelo mental

### 1.1 Forma geral do comando
- Sintaxe: `hermes [global-options] <command> [subcommand/options]`. (fonte: reference/cli-commands.md § Global entrypoint)
- Opções globais (verbatim):

| Opção | Efeito |
|---|---|
| `--version`, `-V` | Mostra versão e sai |
| `--profile <name>`, `-p <name>` | Seleciona o perfil só nesta invocação; sobrepõe o default "sticky" de `hermes profile use` |
| `--resume <session>`, `-r <session>` | Retoma sessão por ID ou título; `latest` = mais recente (escopo de workspace, igual a `-c`) |
| `--continue [name]`, `-c [name]` | Retoma a mais recente, ou a mais recente com aquele título |
| `--in <dir>` | `cd` para `<dir>` antes; escopa `--resume latest`/`-c` ao workspace desse diretório |
| `--worktree`, `-w` | Inicia em git worktree isolado |
| `--yolo` | Ignora prompts de aprovação de comandos perigosos |
| `--pass-session-id` | Injeta o session ID no system prompt |
| `--ignore-user-config` | Ignora `~/.hermes/config.yaml` (usa defaults embutidos); `.env` continua carregado |
| `--ignore-rules` | Não injeta `AGENTS.md`, `SOUL.md`, `.cursorrules`, memória e skills pré-carregadas |
| `--tui` | Lança a TUI (equivale a `HERMES_TUI=1`; sempre vence `display.interface`) |
| `--cli` | Força o REPL clássico prompt_toolkit (sobrepõe `display.interface: tui`) |
| `--dev` | Com `--tui`: roda fontes TypeScript via `tsx` (contribuidores) |

(fonte: reference/cli-commands.md § Global options)
- `-p` funciona "em qualquer posição": `hermes chat -p coder -q "hello"`; também `hermes --profile=coder doctor`. (fonte: user-guide/profiles.md § The `-p` flag)
- Binário legado `hermes-agent`: runner de query única (`hermes-agent --query "…"`); para scripts usar `hermes -z <prompt>`. (fonte: reference/cli-commands.md § `hermes-agent` (legacy single-query runner))

### 1.2 Famílias de comandos (visão rápida)
- Conversa: `hermes` / `hermes chat`, `hermes -z`.
- Modelo/provedor: `hermes model`, `hermes fallback`, `hermes moa`, `hermes auth`, `hermes usage`, `hermes portal`, `hermes proxy`.
- Gateway/mensageria: `hermes gateway …`, `hermes whatsapp`, `hermes whatsapp-cloud`, `hermes slack`, `hermes send`, `hermes pairing`, `hermes peer`, `hermes webhook`.
- Config/estado: `hermes setup`, `hermes config`, `hermes tools`, `hermes skills`, `hermes bundles`, `hermes curator`, `hermes mcp`, `hermes plugins`, `hermes memory`, `hermes hooks`, `hermes secrets`, `hermes connectors`.
- Diagnóstico: `hermes doctor`, `hermes status`, `hermes dump`, `hermes debug`, `hermes logs`, `hermes prompt-size`, `hermes security audit`, `hermes insights`.
- Dados: `hermes sessions`, `hermes backup`, `hermes import`, `hermes checkpoints`, `hermes cron`, `hermes kanban`, `hermes project`.
- Ciclo de vida: `hermes update`, `hermes uninstall`, `hermes pm`, `hermes completion`, `hermes profile`.
(fonte: reference/cli-commands.md § Top-level commands)

### 1.3 CLI clássica vs TUI vs gateway
- **A CLI clássica é cliente do gateway.** `hermes chat` (e `hermes` com `display.interface: cli`) "no longer runs the agent inside your terminal process": descobre/inicia o gateway do perfil (`hermes gateway ensure`), cria/retoma a sessão lá e se conecta via WebSocket local. Fechar o terminal **destaca** (`Detached; accepted work continues at the gateway.`), não cancela o turno; `/exit`, `/quit`, `/new` e Ctrl+D encerram e param subagentes. (fonte: user-guide/cli.md § Interface Layout)
- Flags congeladas na criação da sessão: diretório de trabalho, `--model`, `--provider`, `--reasoning`, `--toolsets`, `--max-turns`, `--skills`, `--checkpoints`, `--yolo`, `--accept-hooks`, `--pass-session-id`, `--ignore-rules`, `--base-url`/`--api-key`, `--safe-mode`/`--ignore-user-config`; `--resume` pode repeti-las mas não mudá-las. (fonte: user-guide/cli.md § Interface Layout)
- Flags recusadas nesse modo (exit 2, `Unsupported gateway CLI options: …`): `--image`, `--worktree`/`-w`, `--no-restore-cwd`, `--run-budget`, `--verbose`/`-v`, `--compact`, e `--create-if-missing` sem `-c <name>`. Slash commands aceitos nesse modo: `/stop`, `/approve <id> <choice>`, `/answer <id> <text>`, `/discard <admission_id>`, `/branch [title]`, `/model <model> [--provider name]`, `/compress [here [N] | <focus>] [--preview]`, `/yolo [on|off]`, `/help`, `/quit`; os demais imprimem `Unsupported gateway CLI command; use /help.` — "Use the TUI (`hermes --tui`) for the full slash registry". (fonte: user-guide/cli.md § Interface Layout) — ver contradições na §7.
- **TUI** = front-end moderno, "the recommended way to run Hermes interactively"; mesmo runtime Python, mesmas sessões, mesmos slash commands. A CLI clássica continua sendo o default enviado. Ativação: `hermes --tui`, `HERMES_TUI=1`, ou `display.interface: tui` em `config.yaml`; `hermes --cli` volta ao clássico por uma invocação. (fonte: user-guide/tui.md § Launch; § Reverting to the classic CLI)
- Requisitos da TUI: Node.js ≥ 20 (verificado por `hermes doctor`), TTY; na 1ª execução instala deps em `ui-tui/node_modules`; bundle pré-construído externo via `HERMES_TUI_DIR` (precisa conter `dist/entry.js`). Se falhar (sem Node, bundle ausente, TTY), imprime diagnóstico e faz fallback. (fonte: user-guide/tui.md § Requirements; § External prebuild; § Reverting to the classic CLI)
- A TUI anexa ao gateway compartilhado do perfil via WebSocket local `/api/ws` (protocolo `hermes-gateway-v1`, ticket de uso único). Sem gateway rodando, a TUI inicia um que se auto-encerra após ociosidade. `HERMES_TUI_GATEWAY_URL` é detalhe interno do dashboard, não knob de remote-attach; apontá-lo para a porta do `api_server` dá 404. (fonte: user-guide/tui.md § How the TUI talks to its gateway)
- Sessões compartilhadas entre TUI e clássica em `~/.hermes/state.db`. (fonte: user-guide/tui.md § Sessions; user-guide/cli.md § Session Storage)

### 1.4 Perfil: o que é e o que isola
- Perfil = um diretório home Hermes separado, com seu próprio `config.yaml`, `.env`, `SOUL.md`, memórias, sessões, skills, cron jobs e banco de estado. Um diretório em `~/.hermes/profiles/` só é reconhecido se tiver um arquivo de identidade (`config.yaml`, `.env`, `SOUL.md`, `profile.yaml`, `auth.json`, `state.db`). (fonte: user-guide/profiles.md § What are profiles?)
- Mecanismo: variável `HERMES_HOME`. O alias `coder` seta `HERMES_HOME=~/.hermes/profiles/coder`; escopa config, sessões, memória, skills, state DB, PID do gateway, logs e cron. O perfil default é o próprio `~/.hermes`. (fonte: user-guide/profiles.md § How it works)
- Onde mora: default `~/.hermes`; nomeados `~/.hermes/profiles/<name>/`; alias em `~/.local/bin/<name>` (`<name>.bat` no Windows); logs em `~/.hermes/logs/` ou `<profile>/logs/`; descrição/display name em `profile.yaml`. (fonte: user-guide/profiles.md § Command aliases; reference/profile-commands.md § `hermes profile alias`; reference/cli-commands.md § `hermes logs`; user-guide/profiles.md § Naming the default profile)
- **Não isola**: perfil não é sandbox; no backend `local` o agente tem o mesmo acesso de arquivos do usuário. Diretório de trabalho é `terminal.cwd` (separado do perfil; `cwd: "."` = diretório de lançamento). `HOME` real é mantido por padrão para subprocessos (git, ssh, gh, Claude Code, Codex compartilham credenciais); `terminal.home_mode: profile` faz `HOME={HERMES_HOME}/home`; `HERMES_REAL_HOME` exposto. Backends de container usam `{HERMES_HOME}/home`. (fonte: user-guide/profiles.md § Profiles vs workspaces vs sandboxing; § How it works)
- Regra de ouro: nunca dois processos de agente no mesmo perfil (ambos escrevem memória e se contaminam). (fonte: user-guide/profiles.md § What are profiles?)
- Prompt mostra `coder ❯`, banner mostra `Profile: coder`. (fonte: user-guide/profiles.md § Knowing where you are)

---

## 2. Procedimentos

### 2.1 Primeira configuração
```bash
hermes setup --portal          # caminho mais fácil: OAuth Nous Portal + Nous como provedor + Tool Gateway
hermes setup                   # wizard completo (1ª vez) / reconfigure completo (instalação existente)
hermes setup model|tts|terminal|gateway|tools|agent   # seção específica
hermes setup --quick           # só itens faltantes
hermes setup --non-interactive # defaults/env sem prompts
```
- `--reset` reseta config antes; `--reconfigure` é alias de compatibilidade. Na 1ª execução detecta `~/.openclaw`, `~/.claude`, `~/.codex`, `~/.cursor` e oferece importar (instala plugin `agent-importers`). (fonte: reference/cli-commands.md § `hermes setup`)
- Mensageria: `hermes gateway setup` (interativo), `hermes whatsapp` (Baileys/QR), `hermes whatsapp-cloud` (Meta Cloud API, exige webhook público). (fonte: reference/cli-commands.md § `hermes gateway`; § Top-level commands; § `hermes whatsapp`)
- Completion: `hermes completion bash >> ~/.bashrc` (zsh/fish análogo) ou `eval "$(hermes completion bash)"`. (fonte: reference/cli-commands.md § `hermes completion`; user-guide/profiles.md § Tab completion)

### 2.2 Saúde e versão
```bash
hermes --version            # ou -V; /version dentro do chat
hermes doctor               # diagnóstico; exit 0 = sem problemas, 1 = algo pendente
hermes doctor --fix         # tenta reparos automáticos
hermes status               # resumo de 1 tela
hermes status --full        # (--all) todas as seções, chaves redigidas
hermes status --deep        # checagens mais lentas, implica --full
hermes dump                 # resumo texto p/ suporte (--show-keys mostra prefixos)
hermes update --check       # há atualização? sem aplicar
hermes update --plan        # plano read-only (tipo de instalação, serviços, como reiniciar)
```
(fonte: reference/cli-commands.md § `hermes doctor`; § `hermes status`; § `hermes dump`; § `hermes update`)

### 2.3 Modelo e provedor
- Adicionar provedor/chave/OAuth/endpoint custom: **somente** `hermes model` no terminal, fora de sessão. `/model` só alterna entre provedores já configurados. (fonte: reference/cli-commands.md § `hermes model`)
- Por execução: `hermes chat --provider openrouter --model anthropic/claude-sonnet-4.6`; `hermes -z "…" --provider … --model …` ou `HERMES_INFERENCE_MODEL=… hermes -z "…"`. (fonte: reference/cli-commands.md § `hermes chat`; § `hermes -z <prompt>`)
- Endpoint local/OpenAI-compatível isolado: `hermes chat --safe-mode --provider custom --base-url http://127.0.0.1:8000/v1 --model local -q "…"` (a chave via `--api-key` fica só na memória do gateway). (fonte: reference/cli-commands.md § `hermes chat`)
- Mid-session: `/model <nome>` (só sessão), `/model <nome> --global` (persiste em `config.yaml`), `model.persist_switch_by_default: true` torna todo switch persistente; `/model reset` volta ao modelo do config. Trocar modelo zera o prompt cache. (fonte: reference/slash-commands.md § Configuration)
- Via config: `hermes config set model.provider <provider>` limpa `model.base_url`/`model.api_mode` de outro provedor. (fonte: reference/cli-commands.md § `hermes config`)
- Aliases: `model_aliases:` (forma completa com `model`, `provider`, `base_url`, `api_key`/`key_env`) ou `hermes config set model.aliases.fav anthropic/claude-opus-4.6`. Exemplo de modelo local: `provider: custom`, `base_url: http://localhost:11434/v1`. (fonte: reference/slash-commands.md § Custom model aliases)
- Fallback: `hermes fallback list|add|remove|clear|check [--live] [--json]`. (fonte: reference/cli-commands.md § `hermes fallback`)
- Limites de conta: `hermes usage [--provider openai-codex|anthropic|openrouter] [--json]`. (fonte: reference/cli-commands.md § `hermes usage`)

### 2.4 Serviço do gateway
```bash
hermes gateway install      # serviço systemd (Linux) / launchd (macOS)
hermes gateway start        # inicia o serviço instalado
hermes gateway stop         # para serviço (ou processo foreground)
hermes gateway restart      # reinicia
hermes gateway status       # status do serviço
hermes gateway list         # todos os perfis + se o gateway roda (PID)
hermes gateway uninstall    # remove o serviço
hermes gateway run          # foreground — recomendado em WSL, Docker, Termux
hermes -p coder gateway install   # serviço por perfil: hermes-gateway-coder
hermes gateway restart --all      # todos os perfis
```
- `--all` em start/restart/stop; `-y/--yes` (alias `--interrupt`) pula confirmação quando há turnos/cron/delegações em andamento — sem TTY recusa sem `--yes`; `--detach` em restart sem serviço instalado. (fonte: reference/cli-commands.md § `hermes gateway`)
- Logs do gateway: **não há** `hermes gateway logs`; usar `hermes logs gateway [-f] [-n N]`. (fonte: reference/cli-commands.md § `hermes gateway`; § `hermes logs`)
- Reinício pelo chat: `/restart` (só mensageria) drena e reinicia, confirmando no chat. (fonte: reference/slash-commands.md § Messaging slash commands)
- Gateway multiplexado: `hermes gateway migrate [--dry-run] [-y]` consolida gateways por perfil em um gateway do host (`hermes update` roda automaticamente salvo bloqueio); `hermes gateway migrate-legacy` remove unidades `hermes.service` antigas. (fonte: reference/cli-commands.md § `hermes gateway`)
- Pausa global: `hermes pause` / `hermes resume` (ou `/pause [reason|off]`). (fonte: reference/cli-commands.md § Top-level commands; reference/slash-commands.md § Session)

### 2.5 Config
```bash
hermes config show | edit | path | env-path | check | migrate
hermes config get model.default [--json] [--raw]
hermes config set <dotted.key> <value> [--force]
hermes config set OPENROUTER_API_KEY sk-...    # UPPER_SNAKE vai para .env
hermes config unset <key>
```
- Chaves com ponto literal: escapar `'providers.p.models.grok-4\.7.context_length'`. Listas/mapas: passar literal YAML/JSON (`hermes config set custom_providers '[{name: x, base_url: https://...}]'`). (fonte: reference/cli-commands.md § `hermes config`; § Dots inside key names)
- `/reload` (bare) recarrega `.env` na sessão em execução sem reiniciar. (fonte: reference/slash-commands.md § Tools & Skills)

### 2.6 Logs
```bash
hermes logs                       # últimas 50 de agent.log
hermes logs -f                    # follow
hermes logs gateway -n 100
hermes logs --level WARNING --since 1h
hermes logs --session tg-12345
hermes logs errors --since 30m -f
hermes logs list                  # arquivos e tamanhos (inclui rotacionados)
```
(fonte: reference/cli-commands.md § `hermes logs`)

### 2.7 Sessões
```bash
hermes sessions                    # picker (TTY) / list (não-TTY)
hermes sessions list [--all] | browse | stats
hermes sessions export out.jsonl [--session-id ID]
hermes sessions rename <id> <title> | delete <id>
hermes sessions prune --older-than 30d --dry-run   # default sem filtro: >90 dias
hermes sessions optimize | optimize-storage | repair | recover
hermes --resume <id|title> | -c | --resume latest --in ./dir
```
(fonte: reference/cli-commands.md § `hermes sessions`; user-guide/cli.md § Resuming Sessions)

### 2.8 Cron
```bash
hermes cron list | status | doctor | tick
hermes cron create ... [--skill X] [--reasoning-effort high]
hermes cron edit|pause|resume|run|remove <job>
```
- Gatilho plugável via `cron.provider` (vazio = ticker embutido; `chronos`; ou provider custom). (fonte: reference/cli-commands.md § `hermes cron`)
- Flags de `create` além de `--skill`/`--reasoning-effort`: não documentado nesse arquivo.

### 2.9 Skills
```bash
hermes skills browse|search|inspect|install|list|check|update|audit|uninstall|config
hermes skills install official/mcp/fastmcp
hermes skills reset <skill> [--restore --yes]
hermes skills opt-out [--remove --yes] | opt-in [--sync]
hermes bundles list|show|create|delete|reload
hermes curator status | run [--dry-run|--background] | rollback [--list|--id]
```
(fonte: reference/cli-commands.md § `hermes skills`; § `hermes bundles`; § `hermes curator`). Em chat: `/reload skills`. (fonte: reference/slash-commands.md § Tools & Skills)

### 2.10 MCP
```bash
hermes mcp                         # lista + subcomandos
hermes mcp add <name> --url URL [--auth oauth|header]
hermes mcp add <name> --command CMD --args ...   # --args por último
hermes mcp test <name> | configure <name> | login <name> | reauth --all | remove <name>
```
- `hermes mcp install|catalog|picker` foram removidos; `hermes mcp serve` → plugin `mcp-serve` (`hermes plugins install mcp-serve`, depois `hermes mcp-serve`). Em chat: `/mcp` (CLI-only), `/reload mcp`. Log: `hermes logs mcp` (`mcp-stderr.log`). (fonte: reference/cli-commands.md § `hermes mcp`; § `hermes logs`; reference/slash-commands.md § Tools & Skills)

### 2.11 Ferramentas e plugins
- `hermes tools` (UI interativa por plataforma) / `hermes tools --summary`. Em chat: `/tools [list|disable|enable]` (dispara reset de sessão), `/toolsets`. (fonte: reference/cli-commands.md § `hermes tools`; reference/slash-commands.md § Tools & Skills)
- `hermes plugins` (UI), `install <id> [--force] [--ref SHA]`, `enable|disable|remove|list|update [--yes]|config <name>|doctor`. (fonte: reference/cli-commands.md § `hermes plugins`)

### 2.12 Autenticação
```bash
hermes auth                                   # wizard
hermes auth list [provider]
hermes auth add openrouter --api-key sk-or-v1-xxx
hermes auth add anthropic --type oauth
hermes auth add openai-codex --browser        # PKCE em localhost:1455
hermes auth remove <prov> <idx> | priority | reset <prov> [idx] | refresh | status <prov> | logout <prov>
```
- `hermes login`/`logout` removidos → `hermes auth`. Em chat: `/login` (conta Nous; em mensageria só DM pareada). Contas de conectores hospedados (Gmail via tool gateway Nous): `hermes connectors list|accounts|connect <app>|rename|disconnect`. (fonte: reference/cli-commands.md § `hermes auth`; § `hermes login` / `hermes logout`; § `hermes connectors`; reference/slash-commands.md § Messaging slash commands)
- Pareamento de usuários de mensageria: `hermes pairing list | approve <platform> <code> | revoke <platform> <user-id> | clear-pending`. (fonte: reference/cli-commands.md § `hermes pairing`)

### 2.13 Update
```bash
hermes update [--check] [--plan] [--backup|--no-backup] [--yes]
hermes update --set-channel stable|main
hermes update --force          # Linux/macOS: para gateways sem drenar
```
- Docker, Nix, Termux e bundles Desktop mantêm o dono externo de update. Após update reinicia gateways de todos os perfis do mesmo home; recibos em `~/.hermes/logs/update_receipts/` (`latest.json`). Exit: `0` ok, `1` erro pull/install, `2` mudanças no working tree bloqueando pull. (fonte: reference/cli-commands.md § `hermes update`)
- Em chat: `/update`. Rodar `hermes slack manifest --write` de novo após update. (fonte: reference/slash-commands.md § Info; reference/cli-commands.md § `hermes slack`)

### 2.14 Backup / restauração
```bash
hermes backup                              # ~/hermes-backup-<timestamp>.zip
hermes backup -o ~/backups/hermes.zip
hermes backup --quick [--label pre-upgrade]   # config.yaml, state.db, .env, auth, cron
hermes backup -k 5                         # retém 5 zips (default 3)
hermes import <zip> [--force]              # PARE o gateway antes
hermes profile export <name> [-o f.tar.gz] # por perfil, sem credenciais
```
- Seguro com Hermes rodando (SQLite `backup()`). Exit `0` completo, `1` incompleto, `2` outro backup rodando. (fonte: reference/cli-commands.md § `hermes backup`; § `hermes import`)
- Em chat (CLI-only): `/backup snapshot [create|restore <id>|prune]`, `/backup export`, `/backup import`. (fonte: reference/slash-commands.md § Session; § Configuration)

### 2.15 Desinstalação
- `hermes uninstall [--full] [--gui] [--data] [--dry-run] [--yes]` — `--full` remove também dados; `--data` remove dados de usuário sem apagar código; `--dry-run` mostra escopo. (fonte: reference/cli-commands.md § Maintenance commands)

### 2.16 Perfis
```bash
hermes profile create coder                 # + alias ~/.local/bin/coder
hermes profile create work --clone          # config/.env/SOUL/skills/MEMORY.md/USER.md
hermes profile create backup --clone-all
hermes profile create work2 --clone-from work [--clone-all]
hermes profile create x --no-credentials | --isolated-auth | --no-skills | --description "…"
hermes profile list | show <name>
hermes profile use work        # sticky; "hermes profile use default" para voltar
hermes -p work chat -q "…"     # pontual
hermes profile rename old new  # remove serviço do nome antigo; reinstalar
hermes profile delete <name> [-y]
hermes profile alias <name> [--name X | --remove]
hermes profile export <name> -o f.tar.gz ; hermes profile import f.tar.gz --name y
coder gateway install          # serviço hermes-gateway-coder
```
(fonte: reference/profile-commands.md § `hermes profile create`; § `hermes profile use`; § `hermes profile rename`; § `hermes profile delete`; user-guide/profiles.md § Quick start; § Persistent services)

---

## 3. Parâmetros

### 3.1 Subcomandos top-level de `hermes`

| Comando | Propósito | Flags mais úteis |
|---|---|---|
| `hermes` / `hermes chat` | Chat interativo ou one-shot | `-q/--query`, `--query-file PATH\|-`, `--oneshot`, `-m/--model`, `--provider`, `-t/--toolsets`, `-s/--skills`, `-Q/--quiet`, `--format stream-json`, `--image`, `--checkpoints`, `--yolo`, `--safe-mode`, `--base-url`/`--api-key`, `--source <tag>`, `--max-turns N` |
| `hermes -z <prompt>` | One-shot para scripts (só resposta final) | `-m`, `--provider`, `--usage-file <path>` |
| `hermes model` | Wizard de provedor/modelo/chaves/OAuth | — |
| Outros (periféricos ao homelab) | `hermes lsp`, `kanban`, `project`, `journey`, `computer-use`, `pets`, `clipboard image`, `desktop`/`gui`, `codex-runtime`, `peer`, `moa`, `portal` | ver seções homônimas na fonte |
| `hermes fallback` | Cadeia de provedores de fallback | `list`, `add`, `remove`, `clear`, `check [--live] [--json]` |
| `hermes gateway` | Rodar/gerenciar gateway | `run`, `start`, `stop`, `restart`, `status`, `list`, `install`, `uninstall`, `setup`, `migrate`, `migrate-legacy`, `ensure`, `attach`, `tickets`, `enroll`; `--all`, `-y`, `--detach`, `--no-supervise`, `--external-supervisor` |
| `hermes proxy` | Proxy OpenAI-compatível com OAuth | `start --provider nous\|xai --host 127.0.0.1 --port 8645`, `status`, `providers` |
| `hermes egress` | Firewall de injeção de credenciais (iron-proxy), desabilitado por padrão | `install`, `setup`, `start`, `stop`, `restart`, `reload`, `status [--show-tokens]`, `disable`, `config` |
| `hermes setup` | Wizard | `[model\|tts\|terminal\|gateway\|tools\|agent]`, `--portal`, `--quick`, `--non-interactive`, `--reset` |
| `hermes whatsapp` / `whatsapp-cloud` | Pareamento Baileys / Meta Cloud API | — |
| `hermes slack` | Manifesto do app Slack | `manifest [--write [PATH]] [--slashes-only]` |
| `hermes auth` | Credenciais / pools | `add`, `list`, `remove`, `reset`, `priority`, `refresh`, `status`, `logout` |
| `hermes login` / `logout` | **Removido/obsoleto** → `hermes auth` | — |
| `hermes send` | Mensagem one-shot para plataforma (sem LLM) | `-t/--to`, `-f/--file`, `-s/--subject`, `-l/--list`, `-q`, `--json` |
| `hermes secrets` | Bitwarden Secrets Manager | `bitwarden\|bw setup\|status\|token\|sync [--apply]\|install\|disable` |
| `hermes migrate` | Importar de outro agente / reescrever config | `<agent>`, `xai`, `relay`; `--apply`, `--no-backup`, `--dry-run` |
| `hermes status` | Status de agente/auth/plataformas | `--full`/`--all`, `--deep` |
| `hermes usage` | Janelas de rate-limit da conta | `--provider`, `--json` |
| `hermes cron` | Agendador | `list`, `create/add`, `edit`, `pause`, `resume`, `run`, `remove`, `status`, `runs`, `incidents`, `doctor`, `tick` |
| `hermes pause` / `resume` | Parada de emergência global | — |
| `hermes webhook` | Assinaturas dinâmicas de webhook | `subscribe/add`, `list`, `remove`, `test` |
| `hermes hooks` | Hooks shell do config | `list`, `test <event>`, `revoke`, `doctor` |
| `hermes doctor` | Diagnóstico | `--fix` |
| `hermes security audit` | Auditoria supply-chain (OSV.dev) | `--json`, `--fail-on <level>`, `--skip-venv`, `--skip-plugins`, `--skip-mcp` |
| `hermes approvals` | Minerar histórico de aprovações em propostas de allowlist | não documentado além disso |
| `hermes dump` | Resumo para suporte | `--show-keys` |
| `hermes prompt-size` | Bytes do system prompt + schemas (offline) | `--platform <name>`, `--json` |
| `hermes debug` | Relatório de debug | `share [--lines N] [--expire D] [--nous] [--local] [--no-redact] [--yes]` |
| `hermes backup` | Zip do home | `-o`, `-q/--quick`, `-l/--label`, `-k/--keep` |
| `hermes checkpoints` | Store de `/rollback` | `status`, `list`, `prune`, `clear [-f]`, `clear-legacy` |
| `hermes import` | Restaura backup zip | `-f/--force`, `--keep-host`, `--messaging-off`, `--routines-paused` |
| `hermes logs` | Ver/seguir logs | `[agent\|errors\|gateway\|gui\|desktop\|mcp\|update\|handoff\|list]`, `-n`, `-f`, `--level`, `--session`, `--since`, `--component` |
| `hermes config` | Config | `show`, `edit`, `get`, `set`, `unset`, `path`, `env-path`, `check`, `migrate` |
| `hermes skin` | Skins | não detalhado |
| `hermes console` | "safe Hermes command console" | não documentado além disso |
| `hermes pairing` | Códigos de pareamento | `list`, `approve`, `revoke`, `clear-pending` |
| `hermes skills` / `bundles` / `curator` | Skills | ver §2.9 |
| `hermes memory` | Provedor de memória externo | `setup`, `status`, `off` |
| `hermes acp` | Servidor ACP (editores) | — |
| `hermes mcp` | Servidores MCP | ver §2.10 |
| `hermes connectors` | Contas de conectores hospedados | `list`, `accounts`, `connect`, `rename`, `disconnect` |
| `hermes plugins` | Plugins | `install`, `search`, `update`, `remove`, `enable`, `disable`, `config`, `list`, `doctor`, `pack …` |
| `hermes tools` | Ferramentas por plataforma | `--summary` |
| `hermes sessions` | Sessões | ver §2.7 |
| `hermes insights` | Analytics | `--days N` (30), `--source <platform>` |
| `hermes claw` / `import-agent` | Import OpenClaw/Claude Code/Codex/Cursor (plugin `agent-importers`) | `--dry-run`, `--preset`, `--migrate-secrets`, `--overwrite`, `--no-backup` |
| `hermes dashboard` | Web dashboard — **obsoleto** | `--port 9119`, `--host 127.0.0.1`, `--no-open`, `--isolated`, `--stop`, `--status`; `password`, `register` |
| `hermes serve` | Backend headless — **obsoleto** para hospedar chats | mesmas de `dashboard` |
| `hermes webapp` | Workspace Desktop no navegador (servido pelo gateway) | `--no-open`, `--status`, `--sign-out`, `--skip-build`, `--force-build`, `--build-only` |
| `hermes profile` | Perfis | ver §3.3 |
| `hermes completion` | Scripts de completion | `bash\|zsh\|fish` |
| `hermes pm` | Deps/ferramentas fixadas (não atualiza o app) | `doctor`, `status`, `repair`, `install [chromium]` |
| `hermes update` | Atualizar | `--check`, `--plan`, `--backup`, `--no-backup`, `-y`, `--force`, `--set-channel`, `--channel`, `--branch`, `--install-id`, `--gateway` (interno) |
| `hermes uninstall` | Remover | `--full`, `--gui`, `--data`, `--dry-run`, `--yes` |
| `hermes worktree` | Gerenciar worktrees `.worktrees/` | `list [--json]`, `prune [--dry-run] [--older-than N] [--trees-only\|--branches-only]`, `restore <name> [--path DIR]` |

(fonte: reference/cli-commands.md § Top-level commands e seções de cada comando; `hermes worktree`: user-guide/cli.md § Worktree cleanup)

Códigos de saída notáveis: `chat` one-shot `0`/`1`/`130` (`75` p/ worker kanban com falha transitória); `-z` `0` ok, `2` falha/parcial ou erro de uso, `1` turno completo sem texto, `130` interrompido; CLI clássica sai `3` se um turno perde o dono enquanto a query está na fila; `send`/`peer` `0`/`1`/`2`; `serve` porta ocupada `75`, porta do próprio gateway `78`. (fonte: reference/cli-commands.md § Exit codes for one-shot runs; § `hermes -z <prompt>`; § `hermes send`; § `hermes serve`; user-guide/cli.md § Interface Layout)

### 3.2 Slash commands

Legenda: CLI = clássica; TUI; GW = gateway de mensageria. "Ambos" segundo a seção Notes = CLI e GW.

| Comando | Onde | Efeito |
|---|---|---|
| `/new [name]` (`/reset`) | CLI, GW | Nova sessão; `now`/`--yes`/`-y` pula confirmação |
| `/clear` | CLI | Limpa tela + nova sessão (destrutivo) |
| `/history` | CLI | Histórico |
| `/save <json\|md\|html> [file] [redact]` | CLI, TUI, GW | Exporta sessão; em GW envia arquivo no chat |
| `/prompt` (`/compose`) | CLI | Compor no `$EDITOR` |
| `/retry`, `/undo` | CLI, GW | Reenviar / remover última troca |
| `/rewind [N\|fork N]` | CLI, TUI | Backtrack/fork (também `Esc Esc`) |
| `/title [name]` | CLI, GW | Título da sessão |
| `/compress [here [N]\|focus]` | CLI, GW | Compressão manual |
| `/rollback [n]` | CLI, GW | Checkpoints de arquivos |
| `/diff [staged\|all\|session] [--stat]` | CLI, GW | Mudanças git |
| `/backup snapshot\|export\|import` | **CLI only** | Snapshots de estado / arquivo de perfil |
| `/stop` | CLI, GW | Interrompe turno, mata processos bg e subagentes da sessão/chat |
| `/pause [reason\|off]` | CLI, GW | Parada global (cron, kanban, turnos de gateway) |
| `/discard [<admission_id>]` | CLI (com id), GW (bare) | Descarta turno perdido num restart |
| `/queue` (`/q`), `/steer`, `/goal`, `/loop` | CLI, GW | Fila, injeção mid-run, meta persistente (`goals.max_turns` 20), loops (`loops.max_ticks` 100) |
| `/refine`, `/review`, `/moa` | CLI, GW | Auto-revisão, subagente revisor, MoA one-shot |
| `/resume [...]` | CLI, TUI, GW | Volta a sessão anterior; GW `all` só admin |
| `/redraw` | CLI | Repinta UI |
| `/status` | CLI, GW | Info da sessão + recap (+ bloco egress) |
| `/context [all]` (`/ctx`) | CLI, TUI, GW | Uso de contexto; lista arquivos de contexto carregados/bloqueados |
| `/agents` (`/tasks`) | CLI, TUI, GW | Agentes/tarefas ativos |
| `/bg`, `/btw` | CLI, GW | Sessão de fundo / pergunta lateral |
| `/branch [--here] [name]` (`/fork`) | CLI, GW | Ramifica sessão |
| `/worktree [new\|list]` | **CLI only** | Worktrees mid-session |
| `/handoff <platform>` | **CLI only** | Passa sessão p/ Telegram/Discord/…; exige gateway rodando + `/sethome` |
| `/journey` | CLI, TUI, Desktop (não GW) | Timeline de aprendizado |
| `/config` | CLI only | Mostra config |
| `/model …` | CLI, TUI, GW | Ver §2.3; flags `--global`, `--session`, `--once`, `--refresh`, `--provider`, `--reasoning`, `--runtime` |
| `/personality` | CLI, GW | Overlay de personalidade |
| `/verbose [...]` | CLI; GW só com `display.tool_progress_command: true` | Nível de detalhe; `focus`, TUI `details`/`density` |
| `/fast`, `/reasoning`, `/footer`, `/busy` | CLI, GW | Fast mode, esforço de raciocínio, rodapé, modo ocupado |
| `/skin`, `/statusbar` (`/sb`) | CLI only | Tema, barra de status |
| `/voice [...]` | CLI, GW | Voz (`join/channel/leave` só Discord) |
| `/yolo` | CLI, GW | Liga/desliga YOLO; em GW exige admin em DM/sessão por usuário |
| `/approvals [manual\|smart\|off]` | CLI, GW | Modo persistente de aprovação |
| `/autoprune [on\|off\|later\|status]` | CLI, TUI, Desktop, GW | Poda automática (`sessions.auto_prune`) |
| `/timestamps`, `/wake` | CLI only | Timestamps / wake word |
| `/tools`, `/toolsets`, `/mcp`, `/browser` | CLI only | Ferramentas, MCP picker, CDP |
| `/skills` | CLI (busca/instalação); GW só subcomandos de aprovação | Skills + gate `skills.write_approval` |
| `/memory [...]` | CLI, GW | Gate `memory.write_approval` |
| `/bundles`, `/learn`, `/plan`, `/init` | CLI, TUI, GW | Bundles, destilar skill, plano em `.hermes/plans/`, gerar `AGENTS.md` |
| `/cron` | CLI only | Tarefas agendadas |
| `/suggestions` (`/suggest`), `/blueprint` (`/bp`), `/curator`, `/kanban` | CLI, GW | Automação/curadoria/kanban (`/kanban` ignora guarda de agente rodando em GW) |
| `/connectors` | **TUI only** | Contas de conectores |
| `/reload [mcp\|skills]` | bare = CLI/TUI (`.env`); `mcp`/`skills` = ambos | Recarregar |
| `/plugins`, `/pet` | CLI only | Plugins / mascote |
| `/help [page\|skills]`, `/whoami`, `/version`, `/usage`, `/insights` | CLI, GW | Info |
| `/palette` (Ctrl+P) | CLI clássica | Paleta fuzzy (TUI não oferece) |
| `/billing`, `/login` | CLI, GW | Saldo Nous / login Nous (GW: só DM pareada) |
| `/update` | CLI, GW | Atualiza Hermes |
| `/platforms [list\|pause\|resume]` | todos (pause/resume só em chat) | Status de adaptadores |
| `/paste`, `/copy`, `/image` | CLI only | Clipboard/imagens |
| `/debug [upload\|nous upload\|local]` | CLI; GW só `upload` | Relatório de debug |
| `/profile` | CLI | Nome e home do perfil ativo |
| `/quit` (`/exit`) | CLI | Sair; `--delete` apaga a sessão |
| `/mouse [...]` | TUI | Preset de mouse (`display.mouse_tracking`) |
| `/terminal-setup` | TUI | Bindings VS Code/Cursor/Windsurf |
| `/start`, `/sethome`, `/restart`, `/topic` (Telegram DM), `/mute [dur]` | **GW only** | Handshake, canal home, reinício, tópicos, silenciar |
| `/approve [session\|always]`, `/deny` | GW (+ TUI/Desktop quando há aprovação pendente) | Aprovar/negar comando perigoso |
| `/<skill-name>` | todos | Carrega skill (built-in vence colisão; usar `/skill <name>`) |

(fonte: reference/slash-commands.md § Session; § Configuration; § Tools & Skills; § Info; § Exit; § Messaging slash commands; § Notes; user-guide/tui.md § Slash commands; § Keybindings)

- Prefix matching: `/h` → `/help`, `/mod` → `/model`; ambíguo → primeiro na ordem do registro. (fonte: reference/slash-commands.md § Alias Resolution)
- Slack em threads: usar prefixo `!` (`!stop`, `!new`). Slack usa `/hermes <cmd>` para vários comandos. (fonte: reference/slash-commands.md § Messaging slash commands)
- Quick commands: `quick_commands:` com `type: exec` (shell) ou `type: alias` (outro slash); sem LLM; valem em CLI e mensageria. (fonte: reference/slash-commands.md § Quick Commands; user-guide/cli.md § Quick Commands)
- Controle admin/usuário por plataforma: `allow_admin_from`, `user_allowed_commands`, `group_allow_admin_from`, `group_user_allowed_commands` no bloco `extra:`; piso sempre permitido `/help` e `/whoami`; sem `allow_admin_from` = modo irrestrito. Chaves separadas: `goal-add`, `model-runtime`, `status-egress`, `help-pages`. (fonte: reference/slash-commands.md § Permissions and admin/user split)

### 3.3 Comandos de perfil

| Comando | Efeito / flags |
|---|---|
| `hermes profile list` | Lista; ativo marcado `*`; coluna `Distribution`; avisa bot token idêntico ao default |
| `hermes profile use <name>` | Default sticky (`default` volta) |
| `hermes profile create <name>` | `--clone`, `--clone-all`, `--clone-from <p>`, `--clone-channels`, `--sync-imports`, `--isolated-auth`, `--no-credentials`, `--no-alias`, `--no-skills`, `--description "<text>"` |
| `hermes profile describe [<name>]` | `--text`, `--auto` (`auxiliary.profile_describer`), `--overwrite`, `--all` |
| `hermes profile delete <name>` | `-y/--yes`; apaga diretório inteiro; `default` não pode |
| `hermes profile show <name>` | Path, modelo, gateway, skills, `.env`, `SOUL.md`, alias |
| `hermes profile alias <name>` | `--name <alias>`, `--remove` |
| `hermes profile rename <old> <new>` | Move dir + alias; remove serviço do nome antigo; `rename default X` só define `display_name` |
| `hermes profile migrate-identity <old> <new>` | Re-tenta migração de identidade de sessão/roteamento |
| `hermes profile purge-identity <name>` | Re-tenta purge de identidade após delete |
| `hermes profile export <name>` | `-o/--output` (default `<name>.tar.gz`); exclui `auth.json`, `.env` |
| `hermes profile import <archive>` | `--name`; não sobrescreve, não importa como `default` |
| `hermes profile install <source>` | git URL ou dir com `distribution.yaml`; `--name`, `--alias`, `--force`, `-y` |
| `hermes profile update <name>` | `--force-config` (reseta `config.yaml`), `-y` |
| `hermes profile info <name>` | Manifesto da distribuição |
| `hermes -p <name> …` / `--profile` | Perfil pontual |

(fonte: reference/profile-commands.md (todas as seções); reference/cli-commands.md § `hermes profile`; user-guide/profiles.md § Creating a profile; § Messaging channels are never cloned; § Naming the default profile)

O que cada clone copia:
- Default (sem flag): chaves de API do perfil ativo (sem bot tokens/allowlists) + modelo; logins **compartilhados** do default (de perfil nomeado, copiados). `--isolated-auth` copia `auth.json`; `--no-credentials` não copia chaves/logins/modelo. (fonte: user-guide/profiles.md § Blank profile)
- `--clone`: `config.yaml`, `.env`, `SOUL.md`, skills, `memories/MEMORY.md`, `memories/USER.md`, config do `memory.provider`, `plugins/`. Não: sessões, `state.db`, cron. (fonte: user-guide/profiles.md § Clone config only (`--clone`); reference/profile-commands.md § `hermes profile create`)
- `--clone-all`: tudo exceto sessões, `state.db`, `backups/`, `state-snapshots/`, `checkpoints/`, cron jobs; do default pula `models/`, `runtimes/`, `node/`, `portal-recovery/`, `lost+found/`; OAuth de refresh único descartado. (fonte: user-guide/profiles.md § Clone everything (`--clone-all`))
- Nenhum clone copia canais de mensageria (`TELEGRAM_BOT_TOKEN`, `DISCORD_ALLOWED_USERS`, `WHATSAPP_ENABLED`, `API_SERVER_KEY`, `WEBHOOK_SECRET`, seções `platforms:`/`telegram:`/`discord:`, `gateway.multiplex_profiles`/`profile_routes`, `GATEWAY_ALLOW_ALL_USERS`, `GATEWAY_ALLOWED_USERS`, `GATEWAY_RELAY_*`) salvo `--clone-channels`. (fonte: user-guide/profiles.md § Messaging channels are never cloned (`--clone-channels` to opt in))

### 3.4 Variáveis de ambiente citadas nestes arquivos
`HERMES_HOME`, `HERMES_REAL_HOME`, `HERMES_TUI`, `HERMES_TUI_DIR`, `HERMES_TUI_THEME`, `HERMES_TUI_RESUME`, `HERMES_TUI_GATEWAY_URL` (interno), `HERMES_INFERENCE_MODEL`, `HERMES_YOLO_MODE`, `HERMES_IGNORE_RULES`, `HERMES_GATEWAY_NO_SUPERVISE`, `HERMES_KANBAN_BOARD`, `HERMES_KANBAN_TASK`, `HERMES_NONINTERACTIVE`, `HERMES_CUA_DRIVER_CMD`, `HERMES_PEER_<NAME>_KEY`, `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`/`_PASSWORD`/`_PASSWORD_HASH`, `HERMES_DASHBOARD_OAUTH_CLIENT_ID`, `HERMES_DASHBOARD_PORTAL_URL`, `GATEWAY_RELAY_ID`/`_SECRET`/`_DELIVERY_KEY`/`_URL`/`_WAKE_URL`, `COLORFGBG`. (fonte: reference/cli-commands.md (várias seções); user-guide/tui.md § Light-terminal detection, § Auto-resume, § External prebuild; user-guide/profiles.md § How it works; user-guide/cli.md § Persistent auto-load via config)

---

## 4. Armadilhas e avisos

### 4.1 Comandos destrutivos
- `hermes profile delete <name>`: apaga diretório inteiro (config, memórias, sessões, skills, `state.db`), para o gateway, remove serviço systemd/launchd e alias; `--yes` pula confirmação (sem ele pede para digitar o nome). (fonte: reference/profile-commands.md § `hermes profile delete`; user-guide/profiles.md § Deleting a profile)
- `hermes profile rename`: remove o serviço instalado sob o nome antigo — reinstalar com `hermes -p <new> gateway install`. (fonte: reference/profile-commands.md § `hermes profile rename`)
- `hermes import <zip>`: sobrescreve todos os arquivos do home; `--keep-host` é **substituição, não merge** (arquivos ausentes no backup são removidos). Importar backup mais antigo substitui sessões mais novas (aviso `Session data replaced by older backup contents`). Bot tokens vêm junto: parar o gateway na máquina antiga ou usar `--messaging-off`. (fonte: reference/cli-commands.md § `hermes import`; § `--keep-host`; § SQLite databases)
- `hermes checkpoints clear [-f]` irreversível; `hermes sessions prune` (default >90 dias), `sessions delete`, `sessions repair-prompts <session_id>` (override destrutivo), `kanban boards rm --delete`, `curator rollback`, `skills opt-out --remove`, `hermes uninstall --full/--data`, `hermes setup --reset`. (fonte: reference/cli-commands.md § `hermes checkpoints`; § `hermes sessions`; § `hermes kanban`; § `hermes skills`; § Maintenance commands; § `hermes setup`)
- Slash destrutivos com modal (Approve Once / Always Approve / Cancel): `/clear`, `/new`/`/reset`, `/undo`, `/exit --delete`/`/quit --delete` (apaga histórico SQLite e transcrições). "Always Approve" grava `approvals.destructive_slash_confirm: false`. (fonte: reference/slash-commands.md § Confirmation prompts for destructive commands)
- `hermes update` em modo interativo: responder "no" a "Keep these changes after updating?" **apaga** mudanças locais na hora; `updates.non_interactive_local_changes: discard` descarta em updates não interativos. `--force` interrompe turnos/subagentes e mata gateways após ~12 s. (fonte: reference/cli-commands.md § `hermes update`)
- `hermes claw cleanup` renomeia diretórios OpenClaw para `*.pre-migration` (OpenClaw para de funcionar). (fonte: reference/cli-commands.md § OpenClaw: `hermes import-agent openclaw`)

### 4.2 Docker
- Use `hermes gateway run` em Docker. `--no-supervise` (ou `HERMES_GATEWAY_NO_SUPERVISE=1`) desativa auto-supervisão s6 na imagem s6-overlay (no-op fora dela). (fonte: reference/cli-commands.md § `hermes gateway`)
- Na imagem oficial, `hermes profile create <name>` registra slot s6 em `/run/hermes-service/gateway-<name>/`; `hermes -p <name> gateway start/stop/restart` despacha para `s6-svc`; crashes reiniciam e `docker restart` preserva o conjunto. Rename move o slot s6. (fonte: user-guide/profiles.md § Persistent services; reference/profile-commands.md § `hermes profile rename`)
- Em Docker o gateway é dono do `state.db`: `hermes import` simples recusa o banco de sessões enquanto o gateway roda; `--keep-host` pausa/reinicia o gateway sozinho (marca o slot s6 run-once). (fonte: reference/cli-commands.md § `--keep-host`: replace an agent but keep its host's setup)
- `hermes update` não atualiza instalações Docker (dono externo); `--plan` informa o comando externo correto. (fonte: reference/cli-commands.md § `hermes update`)
- `!comando` (shell mode) roda **no host onde o Hermes roda**, não no `terminal.backend` (`docker`, `ssh`); o autocompletar de caminho segue o backend. (fonte: user-guide/cli.md § `!` Shell Mode)
- Sob NixOS container mode todo subcomando `hermes` roda dentro do container (ex.: `clipboard` não vê o host). (fonte: reference/cli-commands.md § `hermes clipboard`)

### 4.3 systemd / serviços
- `gateway install` cria `hermes-gateway.service` / `hermes-gateway-<profile>.service` (systemd user — o updater verifica com `systemctl --user is-active`). Unidade legada `hermes.service` provoca aviso de flap-loop; remover com `hermes gateway migrate-legacy`. (fonte: reference/cli-commands.md § `hermes update`; § `hermes gateway`; user-guide/profiles.md § Persistent services)
- `--external-supervisor` (quando `sudo`, `env -i` ou wrapper remove o marcador de ambiente do systemd/launchd): restart sai com status `75`; o supervisor precisa relançar — `Restart=on-failure` ou `Restart=always`, sem `75` em `RestartPreventExitStatus`; senão o gateway fica parado. (fonte: reference/cli-commands.md § `hermes gateway`)
- `hermes serve`/`dashboard` sob systemd: exit `78` em conflito com o gateway; usar `RestartPreventExitStatus=78`. (fonte: reference/cli-commands.md § `hermes serve`)
- `stop`/`restart` sem TTY (scripts, cron) recusam se houver trabalho em curso, salvo `--yes`. (fonte: reference/cli-commands.md § `hermes gateway`)
- WSL: systemd não confiável → `hermes gateway run` em tmux (`tmux new -s hermes 'hermes gateway run'`). (fonte: reference/cli-commands.md § `hermes gateway`)
- `hermes backup` com exit `1` em backup parcial — timers systemd/cron não reportam sucesso falso. (fonte: reference/cli-commands.md § `hermes backup`)

### 4.4 SSH / remoto
- Queda de SSH = desconexão, não cancelamento: subagentes continuam; retomar com `hermes --resume`/`-c`. Ctrl+D com turno rodando sai e deixa o turno terminar no gateway. (fonte: user-guide/cli.md § Interface Layout; § Keybindings)
- TUI: `HERMES_TUI_RESUME=1` re-anexa à última sessão TUI após queda de SSH. (fonte: user-guide/tui.md § Auto-resume)
- Cliente remoto via SSH com porta encaminhada: `hermes gateway tickets (--probe|--serve) [--json]`. (fonte: reference/cli-commands.md § Local runtime discovery and startup)
- `/save` grava o arquivo na máquina do usuário mesmo com gateway remoto. (fonte: reference/slash-commands.md § Session)
- `hermes webapp` em macOS via SSH pode abrir navegador na tela do Mac: usar `--no-open`. (fonte: reference/cli-commands.md § `hermes webapp`)
- Imagens inline via SSH caem para half-blocks. (fonte: user-guide/cli.md § Inline Images)

### 4.5 Renomeados / obsoletos
- CLI: `hermes login`/`logout` → `hermes auth`; `hermes dashboard` obsoleto (→ `hermes webapp`/Desktop); `hermes serve` obsoleto para hospedar chats; `dashboard --insecure` é no-op; `hermes mcp serve` → `hermes mcp-serve` (plugin); `hermes mcp install|catalog|picker` removidos; `hermes setup --reconfigure` é alias. (fonte: reference/cli-commands.md § Top-level commands; § `hermes dashboard`; § `hermes serve`; § `hermes mcp`; § `hermes setup`)
- Slash: `/set-home`→`/sethome`; `/platform`,`/gateway`→`/platforms`; `/snapshot`,`/snap`→`/backup snapshot`; `/export`→`/backup export`; `/import`→`/backup import`; `/sessions`,`/session`,`/switch`→`/resume`; `/reload-mcp`→`/reload mcp`; `/reload-skills`→`/reload skills`; `/focus`→`/verbose focus`; `/battery`→`/statusbar battery`; `/indicator`→`/statusbar indicator`; `/egress`→`/status`; `/codex-runtime`→`/model --runtime`; `/hatch`,`/generate-pet`→`/pet hatch`; `/subgoal`→`/goal add`; `/commands`→`/help`; `/topup`→`/billing topup`; `/subscription`,`/upgrade`→`/billing upgrade`; `/details`,`/density` (TUI)→`/verbose details|density`; `/heartbeat`,`/hb`→`/loop … --later --forever`; `/proactive`→`/loop`. O nome antigo não executa nada. `_` = `-`. (fonte: reference/slash-commands.md § Renamed commands)

### 4.6 Flags fáceis de usar errado
- `hermes model` ≠ `/model` (este não adiciona provedores). (fonte: reference/cli-commands.md § `hermes model`)
- `hermes chat -q` em TTY **não sai**: semeia sessão interativa; para responder e sair use `--oneshot`, `-Q` ou `hermes -z`. (fonte: reference/cli-commands.md § `hermes chat`)
- `--format stream-json` exige `-q`/`--query-file`, não combina com `--tui`. (fonte: reference/cli-commands.md § `--format stream-json`)
- `--ignore-user-config`: só comandos que não alteram settings rodam; `gateway run` ainda lê plataformas e `gateway:` do `config.yaml`. `--safe-mode` exige `--model` explícito. (fonte: reference/cli-commands.md § `hermes chat`)
- `hermes update --gateway` NÃO reinicia gateway (modo interno do `/update`). (fonte: reference/cli-commands.md § `hermes update`)
- `hermes config set` grava `UPPER_SNAKE` em `.env`, nunca em `config.yaml`; strings parecendo lista são recusadas; listas armazenadas como string quoted são ignoradas silenciosamente (doctor acusa). (fonte: reference/cli-commands.md § `hermes config`; § `hermes doctor`)
- `webhook subscribe --route-profile` ≠ `-p/--profile` global. (fonte: reference/cli-commands.md § `hermes webhook subscribe`)
- `hermes egress disable` não para proxy em execução; `egress restart` necessário para mudanças de segredo. (fonte: reference/cli-commands.md § `hermes egress`)
- `hermes profile create` não muda `terminal.cwd`; `hermes profile show` mostra o home Hermes, não o cwd. (fonte: reference/profile-commands.md § `hermes profile create`; § `hermes profile show`)
- Se o diretório do perfil sticky for apagado à mão, Hermes recusa comandos comuns; só rodam `hermes profile list`, `hermes profile use default`, e `hermes uninstall` sem `--data`/`--full`. (fonte: user-guide/profiles.md § Sticky default (`hermes profile use`))
- Mesmo bot token em dois perfis: segundo gateway bloqueado (Telegram, Discord, Slack, WhatsApp, Signal). (fonte: user-guide/profiles.md § Safety: token locks)
- Perfil cujo `config.yaml` não parseia quebra a preparação de dependências do `hermes update` para a instalação inteira. (fonte: user-guide/profiles.md § Updating)
- `hermes curator`: primeira passada adiada um `interval_hours` (7 dias). (fonte: reference/cli-commands.md § `hermes curator`)
- Trocar modelo mid-session reseta prompt cache (custo). (fonte: reference/slash-commands.md § Configuration)
- No Windows Terminal `Alt+Enter` não chega ao Hermes; usar `Ctrl+J`/`Ctrl+Enter`. (fonte: user-guide/cli.md § Keybindings)

---

## 5. Diagnóstico

### 5.1 O que cada comando verifica
- **`hermes doctor [--fix]`** — "Diagnose config and dependency issues". Documentado: exit `0`/`1` (inclui problemas não reparados por `--fix`); seção **API Connectivity** com check `IPv6 route` (conexão TCP IPv6 de 2 s; blackhole → aviso sugerindo `network.force_ipv4: true`; sem rota IPv6 = OK; pulado se `force_ipv4` já setado); checks de endpoint custom: `custom_providers` não-lista (erro) e entrada legada de `custom_providers` sem `providers:` correspondente; **Config Structure** acusa lista/mapa gravado como string quoted (`plugins.enabled: '["a","b"]'`) e sugere `hermes config set <key> '<literal>'` — `--fix` não reescreve nenhum destes. Também verifica Node.js ≥ 20 para TUI e lista aliases órfãos de perfis. Lista completa de checks: não documentado. (fonte: reference/cli-commands.md § `hermes doctor`; user-guide/tui.md § Requirements; reference/profile-commands.md § `hermes profile alias`)
- `--ack` aparece citado (`doctor` sem `--fix` ou `--ack` roda com `--ignore-user-config`), mas não documentado. (fonte: reference/cli-commands.md § `hermes chat`)
- **`hermes status`** — modelo, provedor ativo, provedores com credencial, estado do gateway, plataformas que o gateway iniciaria, jobs agendados; nunca imprime valores de chave. `--full`: chaves redigidas, auth providers, backend de terminal, sessões…; `--deep`: checagens mais lentas. (fonte: reference/cli-commands.md § `hermes status`)
- **`hermes dump`** — versão/commit, OS/Python/SDK OpenAI, perfil e `HERMES_HOME`, modelo/provedor, backend de terminal, presença de 22 chaves, toolsets/MCP/memória, gateway (ex. `running (systemd)`) e plataformas, cron/skills, overrides de config (credenciais redigidas). "dump p/ compartilhar; doctor p/ diagnóstico interativo; status p/ visão geral". (fonte: reference/cli-commands.md § `hermes dump`)
- **`hermes debug share`** — público (paste.rs, fallback dpaste.com): só resumo allowlisted (versões, nomes de chaves, contagens de erros), nunca linhas de log; `--nous`: bundle privado com logs redigidos (512 KB/arquivo), expira em 14 dias; `--local` imprime sem enviar. Único subcomando documentado: `share`. (fonte: reference/cli-commands.md § `hermes debug`)
- **`hermes logs`** — arquivos: `agent.log` (default, INFO+), `errors.log` (WARNING+), `gateway.log`, `gui.log`, `desktop.log`, `mcp-stderr.log`, `update.log` (causa raiz de falhas de update/deps), `desktop-update-handoff.log`; rotação `agent.log.1`… (fonte: reference/cli-commands.md § `hermes logs`)
- Outros: `hermes cron doctor` (runs/entregas falhas, `next_run_at` atrasado, scripts/workdirs faltando; exit ≠0), `hermes hooks doctor`, `hermes plugins doctor [--ci]`, `hermes computer-use doctor`, `hermes pets doctor`, `hermes pm doctor`, `hermes fallback check [--live]`, `hermes security audit`, `hermes prompt-size`, `hermes gateway list`, `hermes egress status`, `hermes proxy status`, `hermes secrets bw status`, `hermes update --plan`, `hermes dashboard --status`, `hermes webapp --status`. Em chat: `/status`, `/context` (explica "why is my CLAUDE.md ignored?"), `/usage`, `/platforms`, `/debug`. (fonte: reference/cli-commands.md (seções respectivas); reference/slash-commands.md § Session; § Info)

### 5.2 Sintoma → causa → correção
| Sintoma | Causa | Correção | Fonte |
|---|---|---|---|
| `/model` só mostra modelos OpenRouter | Só OpenRouter configurado | Sair e rodar `hermes model` | reference/cli-commands.md § `/model` slash command (mid-session) |
| Gateway cai/`gateway start` falha no WSL | systemd do WSL não confiável | `hermes gateway run` em tmux | reference/cli-commands.md § `hermes gateway` |
| Restart pedido deixa gateway parado | Wrapper sem política de relaunch após exit 75 | `Restart=on-failure/always`; não pôr 75 em `RestartPreventExitStatus` | reference/cli-commands.md § `hermes gateway` |
| Flap-loop do serviço | Unidade legada `hermes.service` | `hermes gateway migrate-legacy` | reference/cli-commands.md § `hermes update`; § `hermes gateway` |
| Plugins não montam / exclusão ignorada | Lista salva como string quoted | `hermes config set <key> '<literal>'` | reference/cli-commands.md § `hermes doctor` |
| Endpoints custom ignorados | `custom_providers` não é lista | Regravar como lista YAML | reference/cli-commands.md § `hermes doctor` |
| Erro de credencial citando provedor errado | `base_url` de outro provedor sobrou | `hermes config set model.provider …` limpa | reference/cli-commands.md § `hermes config` |
| Timeouts IPv6 | Prefixo IPv6 blackhole | `network.force_ipv4: true` | reference/cli-commands.md § `hermes doctor` |
| Sessões somem / `table messages_fts already exists` | Schema do `state.db` malformado | `hermes sessions repair` (faz backup) / `recover` | reference/cli-commands.md § `hermes sessions` |
| Chat "volta no tempo" após restart | Sessão perdeu identidade de roteamento | `hermes sessions repair-routing --apply` (parar gateway) | reference/cli-commands.md § `hermes sessions` |
| Estado em perfil errado | Cruzamento entre perfis | `hermes sessions repair-profiles --apply` | reference/cli-commands.md § `hermes sessions` |
| Mudança em SOUL/skills não aparece em sessões contínuas | Prompt armazenado | `hermes sessions refresh-prompts` | reference/cli-commands.md § `hermes sessions` |
| `Backup incomplete` por `gateway.sock` | Socket no home (corrigido: sockets excluídos) | — | reference/cli-commands.md § `hermes backup` |
| Import pula banco | Processo segura `state.db` | Parar processos e reexecutar | reference/cli-commands.md § SQLite databases |
| `BACKEND_PORT_IN_USE port=…` exit 75/78 | Porta 9119 ocupada / pelo próprio gateway | `--port 0` ou outra porta; migrar backend | reference/cli-commands.md § `hermes serve` |
| Rename avisa que gateway não migrou identidade | Gateway vivo recusou | Reiniciar gateway, `hermes profile migrate-identity old new` | reference/profile-commands.md § `hermes profile migrate-identity` |
| Delete com purge pendente | idem | `hermes profile purge-identity <name>` | reference/profile-commands.md § `hermes profile purge-identity` |
| CLI sai com código 3 | Turno perdeu dono com query na fila | Retomar, `/discard <admission_id>`, não reenviar | user-guide/cli.md § Interface Layout |
| `Unsupported gateway CLI options` exit 2 | Flag de agente in-process na CLI clássica | Usar flag da TUI / chave de config indicada | user-guide/cli.md § Interface Layout |
| tmux spam "No image in clipboard" | Eventos hover do mouse | `/mouse wheel` / `display.mouse_tracking: wheel` | user-guide/tui.md § Slash commands; § Configuration |
| Tela embaralhada após resize tmux | Drift do terminal | `/redraw` | reference/slash-commands.md § Session |
| Modal de confirmação não renderiza (PowerShell) | issue #30768 | Sufixo `now`/`--yes`/`-y` | reference/slash-commands.md § Confirmation prompts for destructive commands |
| Gateway em código antigo após update | Restart pendente | Rodar comando de restart impresso; próximo update re-tenta | reference/cli-commands.md § `hermes update` |
| Comandos novos não aparecem no Slack | Manifesto antigo | `hermes slack manifest --write` após update | reference/cli-commands.md § `hermes slack` |
| TUI via `HERMES_TUI_GATEWAY_URL` dá 404 | Aponta p/ `api_server` | Não usar; TUI anexa sozinha | user-guide/tui.md § How the TUI talks to its gateway |
| cua-driver não reparado | Override `HERMES_CUA_DRIVER_CMD` | Atualizar binário custom ou remover override | reference/cli-commands.md § `hermes computer-use` |

---

## 6. Segurança

### 6.1 Bypass de aprovação
- `--yolo` (global e `chat`), `/yolo`, `HERMES_YOLO_MODE=1`: pulam todos os prompts de comando perigoso; badge `⚠ YOLO` na barra e no banner. Em mensageria, ligar `/yolo` exige admin do gateway em DM/sessão por usuário; recusado em chats compartilhados. `HERMES_YOLO_MODE` está na denylist de `hermes config set`. (fonte: reference/cli-commands.md § Global options; § `hermes config`; reference/slash-commands.md § Messaging slash commands; user-guide/cli.md § Status Bar; reference/cli-symbols.md § Status-bar symbols)
- `/approvals [manual|smart|off]` (modo persistente), `/approve always` (allowlist permanente), `approvals.destructive_slash_confirm: false` (sem confirmação de slash destrutivo). (fonte: reference/slash-commands.md § Configuration; § Messaging slash commands; § Confirmation prompts for destructive commands)
- `!` shell mode **não** é bypass: aprovações se aplicam. (fonte: user-guide/cli.md § `!` Shell Mode)
- `--accept-hooks` existe como flag congelada na sessão; semântica não documentada nestes arquivos. (fonte: user-guide/cli.md § Interface Layout)

### 6.2 Exposição de segredos / superfície
- Revelam segredos: `hermes config get --raw` (ou `security.redact_secrets: false`), `hermes dump --show-keys` (prefixo/sufixo 4 chars), `hermes egress status --show-tokens`, `hermes debug share --no-redact` (com `--nous`/`--local`). (fonte: reference/cli-commands.md § `hermes config`; § `hermes dump`; § `hermes egress`; § `hermes debug`)
- Exposição de rede: `hermes proxy start --host 0.0.0.0` (LAN); `dashboard`/`serve` em bind não-loopback sempre exigem auth (`--insecure` no-op); `webapp.host: 0.0.0.0` ativa gate de sign-in; link do `hermes webapp` é de uso único, 60 s — manter privado. (fonte: reference/cli-commands.md § `hermes proxy`; § `hermes dashboard`; § `hermes webapp`)
- Senha do dashboard só via prompt ou `--password-stdin` (nunca em argv): `hermes dashboard password --username admin --password-stdin < /run/secrets/dashboard_password`. (fonte: reference/cli-commands.md § `hermes dashboard password`)
- Supply-chain: `hermes plugins install --allow-removed` (DANGEROUS, ignora blocklist); `hermes skills install --force` sobrepõe bloqueios não-perigosos (não sobrepõe veredito `dangerous`); URLs cruas de plugin = fonte não revisada. (fonte: reference/cli-commands.md § `hermes plugins`; § `hermes skills`)
- Webhooks: `--deliver-only` (sem agente), `--mirror-to-session` só para fontes confiáveis; segredo HMAC em `webhook_subscriptions.json`. (fonte: reference/cli-commands.md § `hermes webhook subscribe`)
- `--base-url/--api-key` ficam só na memória do gateway. `hermes send` reusa credenciais de `~/.hermes/.env` + `config.yaml`. (fonte: reference/cli-commands.md § `hermes chat`; § `hermes send`)
- `/save … redact` e `/backup export` removem credenciais (`auth.json`, `.env`). Backup zip exclui perfis de navegador (Cookies/Login Data), mas **inclui** `.env` e auth (o `--quick` lista `.env`, auth). (fonte: reference/slash-commands.md § Session; § Configuration; reference/cli-commands.md § `hermes backup`)
- Ctrl+S stash de rascunho fica só em memória (rascunhos podem conter segredos). (fonte: user-guide/cli.md § Keybindings)

### 6.3 Perfis e isolamento de credenciais
- Cada perfil tem `.env` e `auth.json` próprios; mas por padrão um perfil novo **copia as chaves de API** do perfil ativo e **compartilha logins** do default. `--no-credentials` para isolamento total; `--isolated-auth` para cópia própria. (fonte: user-guide/profiles.md § Blank profile)
- OAuth com refresh token de uso único (Anthropic Claude Pro/Max, OpenAI Codex, xAI) nunca é copiado: perfis leem `~/.hermes/auth.json` raiz e refreshes são gravados na raiz. Login próprio: `hermes -p <name> auth add <provider>`. (fonte: user-guide/profiles.md § Clone everything (`--clone-all`))
- Bot tokens/allowlists nunca são clonados (salvo `--clone-channels`). (fonte: user-guide/profiles.md § Messaging channels are never cloned (`--clone-channels` to opt in))
- Perfis **não** são fronteira de segurança: mesmo usuário do SO lê todos; `dashboard --isolated` "not a security boundary" — isolar tenants com usuários de SO ou containers. Ferramentas compartilham `HOME` (ssh, gh, git, nuvem) salvo `terminal.home_mode: profile`. (fonte: reference/cli-commands.md § `hermes dashboard`; user-guide/profiles.md § Profiles vs workspaces vs sandboxing; § How it works)
- Distribuições/exports nunca levam `auth.json`/`.env`; `.env.EXAMPLE` lista variáveis requeridas. (fonte: reference/profile-commands.md § Distribution commands; § `hermes profile install`)
- Mensageria: controle admin/usuário (`allow_admin_from`, `user_allowed_commands`); sem `allow_admin_from` todo usuário permitido roda todo comando. `/resume all` só admin; `/login` só DM pareada. (fonte: reference/slash-commands.md § Permissions and admin/user split; § Messaging slash commands)

---

## 7. Lacunas e contradições

1. **CLI clássica restrita vs. referência de slash commands.** user-guide/cli.md § Interface Layout diz que a CLI clássica (cliente do gateway) aceita só ~10 slash commands e recusa `--worktree/-w`, `--image`, `--verbose/-v` (exit 2). Mas reference/slash-commands.md lista dezenas de comandos "CLI-only" (`/tools`, `/cron`, `/skin`, `/worktree`, `/handoff`…), reference/cli-commands.md § `hermes chat` lista `--image`, `--worktree`, `-v`, e o próprio user-guide/cli.md § Running the CLI / § Quiet Mode mostra `hermes -w`, `hermes chat --verbose`. Não fica claro se "CLI" na referência significa hoje a TUI.
2. **`/approve` na CLI.** slash-commands.md § Notes: `/approve`/`/deny` são messaging-only (e TUI/Desktop) e na CLI apenas avisam; cli.md § Interface Layout lista `/approve <id> <choice>` e `/answer <id> <text>` como aceitos na CLI clássica. `/answer` não aparece em slash-commands.md.
3. **Default de `display.busy_input_mode`.** cli.md § Busy Input Mode: `"interrupt"` (default); tui.md § Keybindings: `queue` é "the TUI default". Não explica se há default por interface.
4. **`/export` / `/import` em chat.** profile-commands.md § `hermes profile export`/`import` e profiles.md § Managing profiles / § Sharing a profile dizem que existem `/export` e `/import`; slash-commands.md § Renamed commands diz que foram renomeados para `/backup export`/`/backup import` e que nomes antigos não executam nada.
5. **`hermes profile` sem subcomando.** profile-commands.md § `hermes profile`: "shows help"; profiles.md § Knowing where you are: mostra nome, caminho, modelo e status do gateway do perfil atual.
6. **Flags de `profile create` dispersas.** cli-commands.md lista `--isolated-auth`, `--no-credentials`, `--sync-imports` (sem `--description`, `--no-skills`, `--clone-channels`); profile-commands.md lista `--description`, `--no-skills` (sem `--isolated-auth`, `--no-credentials`, `--clone-channels`, `--sync-imports`); `--clone-channels` só em profiles.md. Além disso profile-commands.md rotula `hermes profile create mybot` como "Blank profile — needs full setup", enquanto profiles.md/cli-commands.md dizem que herda chaves de API, modelo e logins por padrão. `describe`, `migrate-identity`, `purge-identity` ausentes da tabela de cli-commands.md.
7. **`--clone` e plugins.** profiles.md diz que `--clone` copia `plugins/`; profile-commands.md não menciona plugins para `--clone` (só para `--clone-all`).
8. **Um gateway por perfil vs. gateway multiplexado.** profiles.md § Running gateways: "Each profile runs its own gateway as a separate process"; cli-commands.md § `hermes gateway` (`migrate`): `--multiplex` é "the only mode" e `hermes update` consolida automaticamente os gateways por perfil em um gateway do host.
9. **`hermes login`.** Tabela top-level: "Deprecated"; seção própria: "has been removed".
10. **Quick commands de exemplo usam nomes problemáticos.** cli.md § Quick Commands usa `target: /gateway restart`, mas `/gateway` foi renomeado para `/platforms` (e `/platforms` não reinicia nada). Exemplos usam `systemctl status hermes-agent`, mas os serviços documentados chamam-se `hermes-gateway.service`/`hermes-gateway-<profile>.service`. Também usam o nome `status`, colidindo com built-in `/status`; a precedência quick command vs. built-in não é documentada (só para skills: built-in vence).
11. **Comandos referenciados mas não documentados nestes arquivos:** `hermes backup restore --state pre-update` e `hermes snapshot list` (citados em `hermes update`/`hermes import`, mas `hermes backup` não documenta subcomando `restore` e não há `hermes snapshot`); `hermes update --force-venv`; `hermes doctor --ack`; `hermes approvals`, `hermes console`, `hermes skin` (só uma linha); `hermes cron create` (flags de agenda/entrega); `--tui-native`, `--reasoning`, `--accept-hooks`, `--run-budget`, `--compact`, `--no-restore-cwd`, `--create-if-missing` (fora da tabela de opções globais); `hermes worktree` e `hermes pm` fora da tabela top-level.
12. **`hermes update` sinopse incompleta.** A linha de uso não inclui `--force`, `--set-channel`, `--channel`, `--branch`, `--install-id`, documentados na tabela.
13. **Tabela de manutenção quebrada.** Em cli-commands.md § Maintenance commands, a linha de `hermes uninstall` está separada da tabela por linha em branco (renderiza fora da tabela); `/update` aparece duas vezes em slash-commands.md § Info.
14. **`/debug` em mensageria.** Tabela de mensageria lista só `/debug [upload]`; § Info diz que `/debug nous upload` é recusado fora da CLI clássica; consistente, mas `local` em mensageria não é mencionado.
15. **Gateway logs/diagnóstico.** Não existe `hermes gateway logs`; a lista exaustiva do que `hermes doctor` checa não é documentada (só trechos). `hermes debug` só documenta `share`.
16. **Compressão.** cli.md § Context Compression: `compression.threshold: 0.50` default; o exemplo de `hermes dump` mostra `compression.threshold: 0.85` como override (exemplo, não contradição real).
17. **`/profile` vs `hermes profile`.** `/profile` (slash) mostra nome e home; não há slash para trocar de perfil — troca de perfil mid-session: não documentado.
18. **Docker-específico para perfis:** depende de user-guide/docker.md (não lido nesta fatia); aqui só consta o slot s6 `/run/hermes-service/gateway-<name>/`.
