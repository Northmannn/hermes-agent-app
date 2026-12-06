# 01 — Guia de configuração do Hermes Agent (extrato de `website/docs/user-guide/configuration.md`)

Fonte única: `website/docs/user-guide/configuration.md` (repo NousResearch/hermes-agent, commit a58c96e). Lido integralmente (linhas 1–3537). Tudo abaixo vem desse arquivo; o que ele não diz está marcado "não documentado". Abreviação das citações: `(fonte: § <seção>)` = `(fonte: configuration.md § <seção>)`.

---

## 1. Modelo mental

### 1.1 Onde a configuração vive

Diretório padrão `~/.hermes/` (o doc usa `HERMES_HOME`/`$HERMES_HOME` como equivalente por perfil):

| Caminho | Conteúdo |
|---|---|
| `config.yaml` | Configurações não secretas (model, terminal, TTS, compression etc.) |
| `.env` | API keys e segredos |
| `auth.json` | Credenciais OAuth de providers (Nous Portal etc.) |
| `SOUL.md` | Identidade primária do agente (slot #1 do system prompt) |
| `memories/` | Memória persistente (`MEMORY.md`, `USER.md`) |
| `skills/` | Skills criadas pelo agente (via tool `skill_manage`) |
| `cron/` | Jobs agendados |
| `sessions/` | Sessões do gateway |
| `logs/` | Logs (`errors.log`, `gateway.log` — segredos auto-redigidos) |

(fonte: § Directory Structure)

Outros caminhos citados ao longo do arquivo: `state.db` (SQLite: sessões, mensagens, roteamento do gateway — fonte: § Database Settings); `backups/config/config.yaml.<reason>.<timestamp>`, `state-snapshots/`, `backups/` (fonte: § Update Behavior); `~/.hermes/cache/terminal`, `~/.hermes/cache/scratch`, `~/.hermes/logs/scratch-prune.log` (fonte: § Terminal Backend Configuration); `$HERMES_HOME/cache/spillover/`, `$HERMES_HOME/cache/pruned/` (fonte: § Tool-Result Spillover Budget; § Context Compression); `cache/prompt_cache_routes.json` (fonte: § Keeping the prompt cache warm); `cache/reasoning_caps.json` (fonte: § The universal config pattern); `~/.hermes/verification_evidence.db` (fonte: § Verify-on-Stop); `~/.hermes/modal_snapshots.json` (fonte: § Modal Backend); `~/.hermes/pending/skills/` (fonte: § Write approval for skill writes); `<HERMES_HOME>/locales/<lang>.yaml` (fonte: § UI language for static messages); `TERMINAL_SANDBOX_DIR/docker` (padrão `sandboxes/docker` no home do perfil) (fonte: § Docker Backend).

Administradores podem fixar valores de config/segredos que o usuário não sobrescreve via diretório gerenciado em nível de sistema ("Managed Scope"; detalhes em outro doc) (fonte: § Credentials written by Hermes, tip "Org deployments").

### 1.2 Precedência

Ordem declarada (maior prioridade primeiro):
1. **Argumentos de CLI** (ex.: `hermes chat --model anthropic/claude-sonnet-4`) — override por invocação.
2. **`~/.hermes/config.yaml`** — arquivo primário para tudo que não é segredo.
3. **`~/.hermes/.env`** — fallback para env vars; **obrigatório** para segredos.
4. **Defaults embutidos.**

Regra prática: segredos em `.env`; o resto em `config.yaml`. Quando ambos definem algo não secreto, `config.yaml` vence. (fonte: § Configuration Precedence)

**Exceções documentadas (env var vence o config)** — o arquivo contradiz a regra geral nestes casos:
- `HERMES_RESTART_DRAIN_TIMEOUT` sobrescreve `agent.restart_drain_timeout` (fonte: § Gateway Restart Drain).
- `HERMES_VERIFY_ON_STOP` sobrescreve `agent.verify_on_stop` (fonte: § Verify-on-Stop).
- `HERMES_TIMEZONE` sobrescreve `timezone` (fonte: § Timezone).
- `HERMES_LANGUAGE` sobrescreve `display.language` (fonte: § UI language for static messages).
- `MALLOC_ARENA_MAX` / `GLIBC_TUNABLES=glibc.malloc.arena_max=…` vencem `runtime.malloc_arena_max` (fonte: § Runtime Limits).
- Todo key em `terminal:` tem override `TERMINAL_<KEY_UPPERCASE>` (fonte: § Environment variable overrides).
- `HERMES_STREAM_READ_TIMEOUT` explícito é sempre usado (fonte: § API Timeouts).
- `GIT_SSH_COMMAND` explícito vence o default interno `ssh -o BatchMode=yes` (fonte: § SSH authentication).
- Ao contrário: `providers.<id>.request_timeout_seconds` vence o legado `HERMES_API_TIMEOUT`; `providers.<id>.stale_timeout_seconds` vence `HERMES_API_CALL_STALE_TIMEOUT` (fonte: § Provider Timeouts).

Precedência de reasoning: (1) override de sessão `/reasoning --session` (só gateway) → (2) `agent.reasoning_overrides` → (3) `agent.reasoning_effort` → (4) default do provider (fonte: § Per-Model Reasoning Overrides / Resolution priority).

Precedência de delegação: `delegation.base_url` → `delegation.provider` → provider do pai; `delegation.model` → modelo do pai (fonte: § Delegation).

Perfis: em gateway multiplexado multi-perfil, `${VAR}` no `config.yaml` de um perfil resolve contra o `.env` **daquele perfil**, não o ambiente do processo (fonte: § Environment Variable Substitution). Containers Docker são isolados por perfil (label `hermes-profile`) (fonte: § Container lifecycle).

### 1.3 Edição: `hermes config ...`

```bash
hermes config              # ver config atual
hermes config edit         # abrir config.yaml no editor
hermes config get KEY      # imprimir valor resolvido
hermes config set KEY VAL  # definir valor
hermes config unset KEY    # remover valor definido pelo usuário
hermes config check        # opções faltando e seleções salvas obsoletas
hermes config migrate      # adicionar opções faltantes interativamente
hermes config show         # (citado) mostra também "Skill Settings"
```
(fonte: § Managing Configuration; § Skill Settings)

Roteamento automático do `config set`:
- Nome `UPPER_SNAKE` → sempre `.env` (nunca `config.yaml`); nomes desconhecidos em `UPPER_SNAKE` também vão para `.env` (exportados ao processo para plugins/skills).
- Nomes na denylist do writer (`HERMES_YOLO_MODE`, `PATH`, …) são **recusados**.
- Chaves pontuadas → `config.yaml`.
- Chave conhecida sob prefixo errado (`gateway.discord.foo` quando `discord.foo` existe) é recusada com did-you-mean; `--force` grava mesmo assim.
- Caminho desconhecido sob seção conhecida (typo como `agent.max_turnz`) é **gravado** com aviso did-you-mean; `config get` desse caminho imprime o valor + aviso em stderr de que o Hermes talvez não o leia.
(fonte: § Managing Configuration, tip)

Pontos em nomes de modelo: escapar com `\` — `hermes config set 'agent.reasoning_overrides.ollama-local/qwen3\.6:27b-q4_k_m' low` (fonte: § Per-Model Reasoning Overrides, note).

Atalho `platforms.<p>.streaming` é redirecionado para `display.platforms.<p>.streaming`; `gateway.platforms.telegram.enabled` é redirecionado para top-level `platforms.telegram.enabled` (top-level vence em chaves compartilhadas) (fonte: § Per-platform progress overrides).

### 1.4 Substituição de variáveis

- `${VAR_NAME}` em `config.yaml`; múltiplas por valor (`"${HOST}:${PORT}"`). Variável ausente → placeholder mantido literal + warning. `$VAR` (sem chaves) **não** é expandido.
- `${env:VAR}` (estilo Cursor) = `${VAR}`. `${file:...}`, `${vault:...}`, `${bitwarden:...}` **não** são resolvidos inline; backends externos injetam via bloco `secrets:` e devem ser referenciados como `${env:NAME}`. Prefixos desconhecidos: warning único, ficam literais.
(fonte: § Environment Variable Substitution)

### 1.5 O que exige restart / quando a mudança vale

| Mudança | Quando vale | Fonte |
|---|---|---|
| Nova chave salva em `.env` | Gateway relê `.env` no início de **cada turno**; processos não dirigidos por turnos de gateway precisam `/reload` ou restart | § Credentials written by Hermes |
| Variável **removida** do `.env` | No perfil de lançamento do gateway ainda resolve ao valor carregado no start → restart para descartar | § Environment Variable Substitution |
| `${VAR}`, `provider_routing`, `prefill_messages_file` (sessão local servida pelo gateway) | Próxima sessão nova; sessões abertas mantêm valores da criação | § Environment Variable Substitution |
| `model.context_length`, `compression.*` | Próxima mensagem (gateway reconstrói agente) | § Context Compression, tip |
| API keys, tool/skill config | "caminhos de reload usuais" (não detalhado) | § Context Compression, tip |
| `compression.progress_notices`, `hygiene_hard_message_limit` | Próxima mensagem | § Full reference |
| Bloco `streaming:` (`enabled`, `transport`, `edit_interval`, `buffer_threshold`, `cursor`, `fresh_final_after_seconds`) | **Restart do gateway** | § Gateway Streaming, note |
| `display.platforms.<p>.streaming` | Relido a cada mensagem, sem restart | § Gateway Streaming, note |
| `gateway.sessiondb_loop_guard` | Próximo start do gateway | § Gateway SessionDB Loop Guard |
| `agent.restart_drain_timeout` (aumentado) | Re-rodar `hermes gateway install` (TimeoutStopSec do unit) | § Gateway Restart Drain |
| `agent.codex_request_compression` | Restart do Hermes, inclusive gateway | § Iteration Budget |
| `webapp.enabled` | `hermes gateway restart` | § Webapp |
| `hosted_rooms.discussion.*` | Restart de todo processo que compartilha o room store | § Native Hosted-Room Discussion Limits |
| `dashboard.sessions` | Lido uma vez no start do serve | § Dashboard |
| `skills.auto_load`, `skills.index_desc_limit` | Próxima sessão | § Auto-loading skills every session |
| `display.status_bar.fields` | Próximo start de sessão | § Status-bar field selection |
| `display.vim_mode` | Lido no startup | § Display Settings |
| `security.website_blocklist` | Cache de 30 s, sem restart | § Website Blocklist |
| Plugin Sprites instalado | Restart do Hermes | § Sprites Backend |
| Dependências Python | Reativar checkout e reiniciar | intro do arquivo |
| `docker_image` / mounts / `HERMES_HOME` / `docker_network` | Container persistido é recriado na próxima chamada | § Docker Backend |

---

## 2. Procedimentos

### 2.1 Setup inicial mais curto
`hermes setup --portal` — um OAuth dá provider de modelo + 4 ferramentas do Tool Gateway sem editar YAML (fonte: intro, tip).

### 2.2 Definir modelo / chave
```bash
hermes config set model anthropic/claude-opus-4
hermes config set OPENROUTER_API_KEY sk-or-...   # vai para .env
hermes config set model.api_key <valor>          # grava HERMES_MODEL_API_KEY no .env e ${HERMES_MODEL_API_KEY} no config
```
Migrar credencial inline existente: `hermes config set <field> <value>` reescreve como referência (fonte: § Credentials written by Hermes).

### 2.3 Trocar backend de terminal
```bash
hermes config set terminal.backend docker
hermes config unset terminal.backend
docker version                                     # validar Docker
hermes config set terminal.backend local           # fallback se Docker falhar
```
(fonte: § Managing Configuration; § Common Terminal Backend Issues)

### 2.4 Docker com workspace do host e exports para o gateway
```yaml
terminal:
  backend: docker
  docker_mount_cwd_to_workspace: true      # bind do diretório de lançamento em /workspace
  docker_run_as_host_user: true            # arquivos no host com seu UID (perde apt install)
  docker_volumes:
    - "/home/user/projects:/workspace/projects"
    - "/home/user/.hermes/cache/documents:/output"
  docker_forward_env: ["GITHUB_TOKEN"]
```
Para enviar arquivos via `MEDIA:` no gateway: escrever em `/output/...` dentro do container e emitir o **caminho do host** (`MEDIA:/home/user/.hermes/cache/documents/report.txt`); nunca `/workspace/...`/`/output/...` a menos que exista no host (fonte: § Docker Volume Mounts).

Podman: `HERMES_DOCKER_BINARY=podman` (fonte: § Docker Backend).

### 2.5 Isolar comandos foreground do gateway systemd (Linux)
Requer sessão systemd de usuário: `sudo loginctl enable-linger <gateway-user>` (+ `XDG_RUNTIME_DIR` / `DBUS_SESSION_BUS_ADDRESS` no unit para instalações system-level), depois reiniciar o gateway. Sem isso, o comando roda no cgroup do gateway e é logado **um** warning por processo (fonte: § Foreground command isolation).

### 2.6 Drenar turnos em restart
```yaml
agent:
  restart_drain_timeout: 60
```
Depois `hermes gateway install` (recalcula `TimeoutStopSec`) (fonte: § Gateway Restart Drain).

### 2.7 Converter `state.db` de WAL para delete (NFS/CIFS/SMB/sshfs)
Definir `database.journal_mode: delete`, parar **todos** os processos Hermes do perfil, rodar `hermes sessions set-journal-mode delete` (recusa se algo ainda segura o arquivo) (fonte: § Database Settings).

### 2.8 Modelo auxiliar barato
Interativo: `hermes model` → "Configure auxiliary models". Ou:
```yaml
auxiliary:
  compression:
    provider: openrouter
    model: google/gemini-2.5-flash
    reasoning_effort: low
    max_concurrency: 2
  vision:
    provider: openrouter
    model: openai/gpt-4o
```
(fonte: § Auxiliary Models; § Common setups; § Limiting auxiliary concurrency)

### 2.9 Endpoint local (Ollama/vLLM/llama.cpp) para tarefa auxiliar
```yaml
auxiliary:
  vision:
    provider: ollama          # ou vllm, llamacpp, llama.cpp
    base_url: http://127.0.0.1:11434   # host:port ganha /v1 automaticamente
    api_key: ""
```
(fonte: § The universal config pattern)

### 2.10 Streaming no Telegram
```yaml
streaming:
  enabled: true      # master switch (default false)
```
Telegram já vem com `display.platforms.telegram.streaming: true`; Discord `false`. Reiniciar gateway (fonte: § Gateway Streaming, note). Em multiplex: `hermes -p <profile> config set streaming.enabled true`.

### 2.11 Ajustes de reasoning em runtime
```
/reasoning high            # só sessão
/reasoning high --global   # persiste em agent.reasoning_effort
/reasoning show|hide
/fast normal|fast|ultrafast|auto|cold [--global]
```
(fonte: § Reasoning Effort; § Fast Mode)

### 2.12 Quick commands sem LLM (ex.: checagem do servidor via Telegram)
```yaml
quick_commands:
  status: {type: exec, command: systemctl status hermes-agent}
  disk:   {type: exec, command: df -h /}
  restart: {type: alias, target: /gateway restart}
```
Timeout 30 s; tipos `exec` e `alias` apenas (fonte: § Quick Commands).

### 2.13 Desligar browser / toolsets
`hermes tools disable browser [--platform NAME]` (não há switch de config) (fonte: § Browser). Global: `agent.disabled_toolsets: [memory, web]` (fonte: § Global Toolset Disable).

### 2.14 Instalar backends plugin
```bash
hermes plugins install singularity
hermes plugins install NousResearch/hermes-plugin-sprites --enable
hermes config set terminal.backend sprites
```
(fonte: § Singularity/Apptainer Backend; § Sprites Backend)

### 2.15 Extras opcionais
- Vercel: `python -c "import pm; pm.sync_venv(['vercel'], explicit=True)"` (fonte: § Vercel Sandbox Backend).
- STT local: `python -c "import pm; pm.sync_venv(['stt-whisper'], explicit=True)"` (fonte: § Speech-to-Text).
- Chromium: `hermes pm install chromium` (fonte: § Browser).

---

## 3. Parâmetros (por seção)

### 3.1 `runtime:`
| Key | Default | Valores | Efeito |
|---|---|---|---|
| `runtime.nofile_soft_limit` | `4096` | int; `0`/`false`/`null` desliga | Soft `RLIMIT_NOFILE` no start do gateway e `hermes serve --isolated`; clampado ao hard limit; nunca reduz |
| `runtime.malloc_arena_max` | `4` | int; `0`/`false`/`null` = default glibc | Só Linux/glibc; gateway, `hermes serve`, `hermes dashboard`; não afeta filhos |
(fonte: § Runtime Limits)

### 3.2 `database:`
| Key | Default | Valores | Efeito |
|---|---|---|---|
| `database.journal_mode` | `wal` | `wal`, `delete` | Auto-`delete` para DBs novos em virtiofs/9p e NFS/CIFS/SMB/sshfs (Linux) se a chave não estiver definida; `wal` força WAL lá |
| `database.synchronous` | unset (default de compilação do SQLite) | `OFF`,`NORMAL`,`FULL`,`EXTRA` / `0-3` | macOS: abaixo de `FULL` recusado |
| `database.wal_autocheckpoint` | unset | int (páginas) | |
| `database.journal_size_limit` | unset | int (bytes) | |
(fonte: § Database Settings)

### 3.3 `updates:`
| Key | Default | Valores | Efeito |
|---|---|---|---|
| `updates.pre_update_backup` | `quick` | `quick`, `full`, `off`; legado `true`→`full`, `false`→`off` | `quick` = snapshot em `state-snapshots/` (pula >1 GiB); `full` = + zip de `HERMES_HOME` em `backups/` |
| `updates.backup_keep` | `5` | int | Zips full mantidos |
| `updates.non_interactive_local_changes` | `stash` | `stash`, `discard` | Para updates não interativos (desktop, gateway, `--yes`) |
| `updates.auto_switch_parked_branch` | `true` | bool | Volta branch limpa/mergeada para main |
Checagem passiva: no máximo 1×/24 h (falha re-tenta após 1 h); `hermes update --check` ignora cache (fonte: § Update Behavior).

### 3.4 Providers / modelo principal
| Key | Default | Efeito |
|---|---|---|
| `providers.<id>.request_timeout_seconds` | unset → `HERMES_API_TIMEOUT=1800`s (Anthropic nativo 900 s) | Timeout de request por provider |
| `providers.<id>.models.<model>.timeout_seconds` | unset | Override por modelo |
| `providers.<id>.stale_timeout_seconds` | unset → `HERMES_API_CALL_STALE_TIMEOUT=90`s | Detector stale não-streaming; também deadline de stream stale (default 180 s) |
| `providers.<id>.models.<model>.stale_timeout_seconds` | unset | Override por modelo |
| `providers.<name>.extra_body` | — | Mesclado em todo request para aquele provider (ex.: `service_tier` de gateway próprio) |
| `model.streaming` | `true` | `false` força não-streaming (pai e subagentes) |
| `model.context_length` | não documentado | Hot-reload no gateway |
| `model.provider` | — | `custom` para endpoint OpenAI-compatible; **`main` inválido aqui** |
| `credential_pool_strategies.<provider>` | `fill_first` | `fill_first`, `round_robin`, `least_used`, `random` |
Bedrock: timeout resolvido = read timeout do socket boto3 (`bedrock_converse`) e AnthropicBedrock; connect fixo (60 s Converse, 10 s AnthropicBedrock); unset = 60 s / 900 s (fonte: § Provider Timeouts; § Disabling API streaming; § Credential Pool Strategies; § The universal config pattern).

### 3.5 `terminal:` (geral)
| Key | Default | Efeito |
|---|---|---|
| `terminal.backend` | `local` | `local`, `docker`, `ssh`, `modal`, `daytona`, `vercel_sandbox`, plugin (`singularity`, `sprites`) |
| `terminal.cwd` | `"."` | Diretório de trabalho do gateway/cron (CLI sempre usa dir de lançamento); gateway sem valor → `~` |
| `terminal.temp_dir` | `""` | Vazio = `TMPDIR`/`TMP`/`TEMP` ou `~/.hermes/cache/terminal` (auto-prune 24 h ocioso); caminho do usuário nunca é podado |
| `terminal.font_family` | `""` | Fonte do terminal no Desktop |
| `terminal.timeout` | `180` | Timeout por comando (s); foreground cap 600 s |
| `terminal.home_mode` | `auto` | `auto`, `real`, `profile` |
| `terminal.env_passthrough` | `[]` | Nomes repassados a terminal + `execute_code` (SSH via `SendEnv`) |
| `terminal.client_env_passthrough` | `[]` | Nomes não secretos de toolchain (ex.: `GEM_HOME`) para sessão local CLI/TUI |
| `terminal.sync_back_max_bytes` | `2147483648` | Teto de arquivo de sync-back (backends remotos) |
| `terminal.persistent_shell` | `true` | SSH: carrega env exportado entre comandos |
| `terminal.modal_image` / `terminal.daytona_image` | `"nousresearch/hermes-sandbox:desktop"` | Imagens |
| `terminal.container_persistent` | `true` | Ver por backend |
| `terminal.lifetime_seconds` | `300` | Janela do idle reaper; 2× = limiar do orphan reaper |
| `desktop.font_family` | vazio = fonte do tema | Fonte da UI Desktop |
(fonte: § Terminal Backend Configuration; § Docker Backend; § Persistent Shell; § Working Directory)

`home_mode`: `auto` = HOME real no host, `{HERMES_HOME}/home` em containers; `real` = força HOME real; `profile` = `{HERMES_HOME}/home` (sem `~/.ssh`, `~/.gitconfig`, gh, Claude/Codex auth etc.), define `HERMES_REAL_HOME` (fonte: § `terminal.home_mode`).

Shell persistente: SSH = `TERMINAL_SSH_PERSISTENT` senão `terminal.persistent_shell` (`TERMINAL_PERSISTENT_SHELL`); local = `TERMINAL_LOCAL_PERSISTENT`; ambos default `true`; Docker/Modal/Daytona/Vercel/plugins ignoram (fonte: § Persistent Shell).

### 3.6 `terminal:` Docker
| Key | Default | Env | Efeito |
|---|---|---|---|
| `docker_image` | `"nousresearch/hermes-sandbox:desktop"` | `TERMINAL_DOCKER_IMAGE` | Gravar a chave recria container persistido de outra imagem |
| `docker_mount_cwd_to_workspace` | `false` | `TERMINAL_DOCKER_MOUNT_CWD_TO_WORKSPACE` | Bind do cwd em `/workspace` |
| `docker_run_as_host_user` | `false` | `TERMINAL_DOCKER_RUN_AS_HOST_USER` | `--user $(id -u):$(id -g)` |
| `docker_snap_compat` | `false` | `TERMINAL_DOCKER_SNAP_COMPAT` | Remove `--init` e `no-new-privileges` |
| `docker_forward_env` | `[]` | `TERMINAL_DOCKER_FORWARD_ENV` (JSON array) | Repassa do shell, depois `.env` |
| `docker_env` | `{}` | `TERMINAL_DOCKER_ENV` (JSON dict) | Literais KEY=value |
| `docker_volumes` | `[]` | `TERMINAL_DOCKER_VOLUMES` (JSON array) | `host:container[:ro]` |
| `docker_extra_args` | `[]` | `TERMINAL_DOCKER_EXTRA_ARGS` (JSON array) | Anexado por último ao `docker run` |
| `docker_network` | `true` | `TERMINAL_DOCKER_NETWORK` | `false` = `--network=none` |
| `container_cpu` | `1` | `TERMINAL_CONTAINER_CPU` | `0` = ilimitado |
| `container_memory` | `5120` (MB) | `TERMINAL_CONTAINER_MEMORY` | `0` = ilimitado |
| `container_disk` | `51200` (MB) | `TERMINAL_CONTAINER_DISK` | Requer overlay2 em XFS+pquota |
| `container_persistent` | `true` | `TERMINAL_CONTAINER_PERSISTENT` | `false` = container novo por sessão |
| `docker_persist_across_processes` | `true` | `TERMINAL_DOCKER_PERSIST_ACROSS_PROCESSES` | `false` = stop+rm a cada cleanup |
| `docker_shared_container_key` | `""` | `TERMINAL_DOCKER_SHARED_CONTAINER_KEY` | Identidade compartilhada entre perfis confiáveis |
| `docker_orphan_reaper` | `true` | `TERMINAL_DOCKER_ORPHAN_REAPER` | Varre Exited > `2 × lifetime_seconds` |
| — | — | `HERMES_DOCKER_BINARY` | Força binário docker/podman |
Hardening fixo: `--cap-drop ALL` (+`DAC_OVERRIDE`,`CHOWN`,`FOWNER`), `--security-opt no-new-privileges`, `--pids-limit 256`, tmpfs `/tmp` 512MB, `/var/tmp` 256MB, `/run` 64MB. Labels: `hermes-agent=1`, `hermes-task-id`, `hermes-profile`, `hermes-environment`. Sem `--restart=always` (fonte: § Docker Backend; § Container lifecycle; § Environment variable overrides).

### 3.7 Outros backends
| Backend | Config/ENV obrigatório | Notas |
|---|---|---|
| SSH | `TERMINAL_SSH_HOST`, `TERMINAL_SSH_USER`; opcionais `TERMINAL_SSH_PORT` (`22`), `TERMINAL_SSH_KEY`, `TERMINAL_SSH_PERSISTENT` | ControlMaster 5 min; `BatchMode=yes`, `StrictHostKeyChecking=accept-new`; passthrough exige `AcceptEnv` no `sshd_config` |
| Modal | `MODAL_TOKEN_ID` + `MODAL_TOKEN_SECRET` ou `~/.modal.toml` (só perfil único) | Snapshots retidos indefinidamente |
| Daytona | `DAYTONA_API_KEY` | Disco máx. 10 GiB (capado com warning); nomes `hermes-{task_id}` |
| Vercel | `VERCEL_TOKEN`, `VERCEL_PROJECT_ID`, `VERCEL_TEAM_ID` (OIDC só dev) | `terminal.vercel_image` default `vercel/sandbox/universal:latest`; `cwd: /vercel/sandbox`; `container_disk` ≠ `51200` falha; `vercel_runtime` deprecado, não combina com image |
| Singularity (plugin) | plugin + `apptainer`/`singularity` no PATH | `singularity_image`; scratch: `TERMINAL_SCRATCH_DIR` → `/scratch/$USER/hermes-agent` → `TERMINAL_SANDBOX_DIR/singularity`; `--containall --no-home` |
| Sprites (plugin) | `SPRITES_TOKEN` em `.env` | `plugins.entries.sprites.settings`: `name_prefix`, `scope` (`session`/`instance`), `image`, `max_cpus`, `max_ram_gb`, `max_disk_gb` |
(fonte: § SSH Backend; § Modal Backend; § Daytona Backend; § Vercel Sandbox Backend; § Singularity/Apptainer Backend; § Sprites Backend)

### 3.8 `skills:` e `memory:`
| Key | Default | Efeito |
|---|---|---|
| `skills.config.<skill>.<key>` | — | Settings não secretos declarados por skills |
| `skills.auto_load` | — | Lista de skills carregadas em toda sessão; `--ignore-rules` / `HERMES_IGNORE_RULES=1` suprime |
| `skills.index_desc_limit` | `60` | Faixa 60–1024 |
| `skills.guard_agent_created` | `false` | Scanner de conteúdo em writes de `skill_manage` |
| `skills.write_approval` | `false` | `true` = stage em `~/.hermes/pending/skills/`; `/skills pending|diff|approve|reject`, `/skills approval on|off` |
| `memory.memory_enabled` | `true` | |
| `memory.user_profile_enabled` | `true` | |
| `memory.memory_char_limit` | `2200` (~800 tokens) | |
| `memory.user_char_limit` | `1375` (~500 tokens) | |
| `memory.write_approval` | `false` | `/memory pending|approve|reject`, `/memory approval on|off` |
(fonte: § Skill Settings; § Memory Configuration)

### 3.9 Limites de contexto/arquivos/saída (top-level)
| Key | Default | Efeito |
|---|---|---|
| `context_file_max_chars` | `null` (dinâmico, piso 20K, teto 500K chars) | Cap por arquivo de contexto (SOUL.md, AGENTS.md…) |
| `context_file_read_timeout` | `5.0` s | Arquivo lento é pulado com warning |
| `file_read_max_chars` | `100000` | Cap por `read_file` |
| `tool_output.max_bytes` | `50000` | Saída do terminal (mantém 40% início / 60% fim) |
| `tool_output.max_lines` | `2000` | Teto de `limit` do `read_file` |
| `tool_output.max_line_length` | `2000` | Cap por linha |
| `tool_budget.mcp_result_size_chars` | `50000` | Spillover de tools `mcp_*` (genérico: 100,000 chars, escalado) |
| `agent.disabled_toolsets` | `[]` | Remove toolsets em todas as plataformas (aplicado após `platform_toolsets`) |
| `worktree` | `false` | `true` = sempre worktree (= `hermes -w`) em `.worktrees/` |
| `worktree_sync` | `true` | `false` = branch do HEAD local |
| `sessions.retention_days` | `90` (mín. 24 h) | Retenção de spillover/pruned não referenciados |
| `sessions.auto_prune` | off | Sem ele, arquivos de archive nunca são removidos |
(fonte: § Context File Truncation; § File Read Safety; § Tool Output Truncation Limits; § Tool-Result Spillover Budget; § Global Toolset Disable; § Git Worktree Isolation; § Context Compression)

### 3.10 `compression:` / `context:`
| Key | Default | Efeito |
|---|---|---|
| `compression.enabled` | `true` | Desligar também desliga o prune de cache expirado |
| `compression.progress_notices` | `false` | Notícias de rotina nas plataformas de chat |
| `compression.threshold` | `0.50` | % do contexto |
| `compression.threshold_tokens` | `null` | Cap absoluto (usa o menor) |
| `compression.target_ratio` | `0.20` | Fração do threshold preservada |
| `compression.tail_mode` | `lean` | `lean` / `legacy` |
| `compression.protect_last_n` | `20` | |
| `compression.protect_first_n` | `3` | `0` = só system prompt |
| `compression.in_place` | `true` | `false` = rotaciona session id (legado) |
| `compression.idle_compact_after_seconds` | `0` | Opt-in; override por canal em `platforms.<p>.channel_overrides.<id>.idle_compact_after_seconds` |
| `compression.prepare_ahead` | `false` | Resumo preparado em background |
| `compression.hygiene_hard_message_limit` | `5000` | Válvula do gateway por contagem |
| `compression.hygiene_timeout_seconds` | `30` | Inatividade do resumo de hygiene |
| `compression.hygiene_total_ceiling_seconds` | `600` | Teto total (≥ timeout) |
| `compression.hygiene_max_turn_hold_seconds` | `10` | Quanto o turno espera a hygiene |
| `compression.hygiene_failure_cooldown_seconds` | `300` | Escada ×1/×3/×9, máx. 1 h |
| `compression.context_timeout_seconds` | `120` | Inatividade in-agent; `0` desliga |
| `compression.context_total_ceiling_seconds` | `600` | Teto pré-commit |
| `compression.proactive_prune_tokens` | `0` | Prune sem LLM (0 = off) |
| `compression.proactive_prune_min_result_chars` | `8000` (≥200) | |
| `compression.proactive_prune_min_reclaim_tokens` | `4096` | |
| `compression.checkpoint_required` | não documentado | Quando on, o prune nunca roda |
| `context.engine` | `compressor` | Plugin (ex.: `lcm`) nunca auto-ativado |
(fonte: § Context Compression; § Context Engine)

### 3.11 `agent:` (limites, gateway, liveness)
| Key | Default | Efeito |
|---|---|---|
| `agent.max_turns` | `none` (ilimitado) | `"none"/"null"/"unlimited"/"inf"/"infinity"/"infinite"/0/-1` = sem limite |
| `agent.budget_warning_ratio` | `null` | Entre 0 e 1, com `max_turns` finito |
| `agent.api_max_retries` | `3` | `0` = fallback imediato |
| `agent.auto_recovery_cycles` | `5` | Backoff 15/30/60/60/60 s; `Retry-After` até 120 s; `0` = off |
| `agent.codex_request_compression` | `true` | zstd para Codex `/responses` (Python 3.14+) |
| `agent.run_budget_seconds` | `null` | Orçamento wall-clock; CLI `--run-budget 850` |
| `agent.verify_on_stop` | `false` | `true`/`false`/`"auto"` |
| `agent.verify_guidance` | `true` | |
| `agent.max_verify_nudges` | `3` | |
| `agent.coding_instructions` | `""` | |
| `agent.gateway_turn_lease_timeout` | `5` | Não positivo = 5 |
| `agent.restart_drain_timeout` | `0` | Interrompe turnos já |
| `agent.cron_drain_timeout` | `30` | Piso p/ cron e api_server |
| `agent.restart_after_turn_timeout` | `1800` | `/restart` espera ociosidade; avisa a cada N s |
| `agent.session_stall_timeout` | `300` | Watchdog só notifica; `0` off |
| `agent.gateway_timeout` | não documentado | Cancela run após inatividade prolongada; limita setup do turno |
| `agent.reconnect_attention_after` | `7200` | Flag `needs_attention` em `hermes status`; `0` off |
| `agent.agent_cache.max_size` | `128` | |
| `agent.agent_cache.idle_ttl_secs` | `3600` | |
| `agent.agent_cache.memory_high_mb` | `auto` | número, `auto`, `0`/off |
| `agent.agent_cache.max_evictions_per_pass` | `16` | |
| `agent.agent_cache.protect_recent` | `8` | |
| `agent.stall_guards` | `true` | |
| `agent.turn_liveness.timeout_s` | `600.0` | ≤0 desliga |
| `agent.turn_liveness.poll_s` | `15.0` | |
| `agent.clarify_timeout` | `90` | ≤0 ilimitado; legado `clarify.timeout` |
| `agent.local_stream_stale_timeout` | 900 s (teto) | Também `HERMES_LOCAL_STREAM_STALE_TIMEOUT` |
| `agent.stream_max_lifetime` | `0` (off) | Só Chat Completions/Anthropic |
| `agent.stream_drain_timeout` | 2 s | Codex/Responses; `0` pula |
| `goals.max_turns` | `20` | Turnos de continuação de `/goal` |
(fonte: § Iteration Budget; § Wall-Clock Run Budget; § Verify-on-Stop; § Gateway Turn Lease Timeout; § Gateway Restart Drain; § Session Stall Watchdog; § Reconnect Attention Escalation; § Gateway Agent Cache; § Runtime anti-stall guards; § Turn liveness watchdog; § Clarify; § API Timeouts; § Standing Goals)

### 3.12 Timeouts de API
| Timeout | Default | Locais | Config/env |
|---|---|---|---|
| Socket read | 120 s | 1800 s | `HERMES_STREAM_READ_TIMEOUT` |
| Stale stream | 180 s | teto 900 s | `HERMES_STREAM_STALE_TIMEOUT` |
| Stream max lifetime | `0` | igual | `agent.stream_max_lifetime` |
| Stale non-stream | 90 s | auto-desligado se implícito | `providers.<id>.stale_timeout_seconds` / `HERMES_API_CALL_STALE_TIMEOUT` |
| Responses first-event | 120 s | 900 s | `HERMES_CODEX_TTFB_TIMEOUT_SECONDS` (`0` desliga) |
| API call non-streaming | 1800 s | igual | `providers.<id>.request_timeout_seconds` / `HERMES_API_TIMEOUT` |
| Drain pós-terminal | 2 s | igual | `agent.stream_drain_timeout` |
Também: `HERMES_STREAM_STALE_GIVEUP` (circuit breaker). (fonte: § API Timeouts)

### 3.13 Reasoning / Fast / guidance (`agent:`)
| Key | Default | Valores |
|---|---|---|
| `agent.reasoning_effort` | `""` = medium | `none`,`minimal`,`low`,`medium`,`high`,`xhigh`,`max`,`ultra`; ou dict `{enabled, effort}` |
| `agent.reasoning_overrides.<model>` | — | mesmo; spelling-tolerant |
| `agent.text_verbosity` | `""` (não enviado) | `low`,`medium`,`high` (só Responses) |
| `agent.daybreak` | `false` | só `openai-codex` |
| `agent.service_tier` | `""` | `normal`,`fast`,`priority`,`ultrafast`,`auto`,`cold` |
| `agent.fast_auto_seconds` | `60` | janela de auto/cold |
| `agent.tool_use_enforcement` | `"auto"` | `true`/`false`/lista de substrings |
| `agent.execution_guidance` | `"auto"` | idem |
Fast só vai a endpoints first-party (`api.openai.com`/Codex, `api.anthropic.com`, `api.x.ai`) (fonte: § Reasoning Effort; § Fast Mode; § Tool-Use Enforcement; § Execution-Discipline Guidance).

### 3.14 `tool_loop_guardrails:`
`warnings_enabled: true`; `hard_stop_enabled: false`; `non_interactive_hard_stop_enabled: true`; `warn_after: {exact_failure: 2, same_tool_failure: 3, idempotent_no_progress: 2}`; `hard_stop_after: {exact_failure: 5, same_tool_failure: 8, idempotent_no_progress: 5}`; `loop_caps: {max_web_searches: 50, max_subagents: 50}` (`0` = ilimitado; sempre ativos) (fonte: § Tool-Loop Guardrails; § Per-turn runaway-loop caps).

### 3.15 `prompt_caching:` / `vision:`
| Key | Default | Efeito |
|---|---|---|
| `prompt_caching.cache_ttl` | `"auto"` | `"5m"`,`"1h"`, off (`"off"`,`false`,`none`,`disabled`,`no`); outro = `"5m"` |
| `prompt_caching.route_ttl_ceilings` | `{}` | cap por provider (ex.: `{nous: "5m"}`) |
| `vision.embed_target_bytes` | `262144` (64 KiB..4 MiB) | |
| `vision.max_calls_per_image` | unset (3 em subagentes; ilimitado no principal; `0` = ilimitado) | |
| `vision.replay_recent_images` | `3` (`0` off) | |
Warm-up de cache não é configurável ("nothing to configure") (fonte: § Prompt caching; § Keeping the prompt cache warm; § Native vision embed budgets).

### 3.16 `auxiliary:`
Tarefas listadas: `vision`, `approval`, `tts_audio_tags`, `compression`, `title_generation`, `mcp`, `triage_specifier`, `kanban_decomposer`, `profile_describer`, `voice_chat`, `background_review`, `curator`, `group_router`, `moa_reference`/`moa_aggregator`. Chaves comuns: `provider` (`"auto"`), `model` (default do provider/""=principal), `base_url`, `api_key`, `timeout`, `reasoning_effort`, `extra_body`, `fallback_chain`, `max_concurrency` (ilimitado), `no_progress_timeout` (60 s).

| Key | Default |
|---|---|
| `auxiliary.vision.timeout` / `download_timeout` / `max_concurrency` | `120` / `30` / núm. de núcleos (mín. 1) |
| `auxiliary.approval.timeout` | `30` |
| `auxiliary.compression.timeout` | `120` |
| `auxiliary.title_generation.enabled` / `model_upgrade_enabled` / `timeout` / `language` | `true` / `true` / `30` / `""` |
| `auxiliary.triage_specifier.timeout` | `120` |
| `auxiliary.group_router` timeout | 20 s |
| demais tarefas | `30` |
| `auxiliary.stream_only_base_urls` | — (`copilot.tencent.com` sempre stream-only) |
Env legadas: `AUXILIARY_VISION_PROVIDER`, `AUXILIARY_VISION_MODEL`, `AUXILIARY_VISION_BASE_URL`, `AUXILIARY_VISION_API_KEY`; compressão e fallback são só config; `AUXILIARY_WEB_EXTRACT_*` obsoletas (fonte: § Auxiliary Models; § Full auxiliary config reference; § Environment Variables (legacy); § Native Hosted-Room Discussion Limits).

Tabela `provider`×`base_url` (compression): `auto`+sem base_url = auto-detect; provider nomeado = usa auth dele; qualquer + `base_url` = endpoint direto, provider ignorado (fonte: § How the three knobs interact).

### 3.17 `tts:`, `stt:`, `voice:`
- `tts.provider` `"edge"` (`edge`,`elevenlabs`,`openai`,`minimax`,`mistral`,`gemini`,`xai`,`neutts`,`kittentts`,`piper`,`deepinfra`); `tts.speed` `1.0`; `tts.keep_warm_seconds` `60`; sub-blocos por provider (ex.: `tts.openai.base_url`, `pcm_sample_rate: 24000`). Velocidade: provider → global → `1.0` (fonte: § TTS Configuration).
- `stt.enabled` `true`; `stt.echo_transcripts` `true`; `stt.provider` `"local"`; `stt.language` `"en"`; `stt.streaming` `false`; `stt.cloud_trim_silence` `true`; `cloud_trim_threshold_db` `-40`; `cloud_trim_keep_ms` `300`; `stt.prompt`; `stt.local.model` `"base"`, `vad` `true`, `vad_min_silence_ms` `500`, `no_speech_prob_threshold` `0.6`, `logprob_threshold` `-1.0`, `unload_after_idle_seconds` `0`; `stt.openai.model` `"whisper-1"`, `timeout` `60`, `max_retries` `1`; `stt.xai.model` `"grok-voice-transcribe-2.0"`. Env: `STT_GROQ_MODEL`, `STT_OPENAI_MODEL`, `STT_XAI_MODEL`, `GROQ_BASE_URL`, `STT_OPENAI_BASE_URL`, `GROQ_API_KEY`, `VOICE_TOOLS_OPENAI_KEY`, `HERMES_LOCAL_STT_LANGUAGE`. Idioma: `stt.<provider>.language` → `stt.language` → `HERMES_LOCAL_STT_LANGUAGE` → sem hint. Auto-detect (só se nunca selecionado): `local` → `groq` → `openai` (fonte: § Speech-to-Text).
- `voice.record_key` `"ctrl+b"`; `max_recording_seconds` `120`; `auto_tts` `false`; `auto_tts_mode` `"all"` (`voice_only`); `beep_enabled` `true`; `beep_volume` `0.3`; `silence_threshold` `200`; `silence_duration` `3.0` (fonte: § Voice Mode).

### 3.18 `display:`
Principais: `tool_progress` `all` (`off`,`new`,`all`,`verbose`); `tool_progress_command` `false` (habilita `/verbose` no gateway); `focus_view` `false`; `platforms` `{}`; `interim_assistant_messages` `true`; `suppress_warning_notifications` `false`; `show_commentary` `true`; `show_reasoning` `true`; `streaming` `false` (CLI); `show_cost` `false`; `runtime_footer.enabled` `false`, `fields` `["model","context_pct","cwd"]` (+ opt-in `latency`, `served_model`); `status_bar.fields` `[]`; `file_mutation_verifier` `true` (env `HERMES_FILE_MUTATION_VERIFIER=0`); `credits_notices` `true`; `language` `en`. Restantes (nomes): `skin`, `personality` (legado), `compact`, `cli_multiline_shortcuts`, `resume_display`, `bell_on_complete`, `bell_on_prompt`, `program_status`, `program_resume`, `vim_mode`, `timestamps`, `timestamp_format`, `tool_preview_length`, `turn_summary`, `spinner_token_flow`, `cli_rebuild_scrollback_on_redraw`, `focus_saved_tool_progress` (interno). Chaves por plataforma válidas: `telegram`, `discord`, `slack`, `signal`, `whatsapp`, `matrix`, `mattermost`, `email`, `sms`, `feishu`, `wecom`, `weixin`, `bluebubbles`, `qqbot` + plugins (fonte: § Display Settings; § Per-platform progress overrides; § Runtime-metadata footer; § File-mutation verifier).

### 3.19 `streaming:` (gateway)
`enabled` `false`; `transport` `auto` (`edit`,`off`); `edit_interval` `0.8`; `buffer_threshold` `24`; `cursor` `" ▉"`; `fresh_final_after_seconds` `0`. Overflow ~4096 chars → nova mensagem (fonte: § Gateway Streaming).

### 3.20 Gateway / mensageria (top-level)
| Key | Default | Efeito |
|---|---|---|
| `max_concurrent_sessions` | `null` (ilimitado) | Cap de sessões ativas (CLI+TUI+gateway); fallback `gateway.max_concurrent_sessions` (top-level vence) |
| `group_sessions_per_user` | `true` | `false` = sessão compartilhada por sala |
| `unauthorized_dm_behavior` | `pair` (Email: `ignore`) | `pair`,`ignore`,`decline`; override por plataforma (`whatsapp:`/`platforms.<p>.`) |
| `unauthorized_dm_decline_message` | não documentado | Texto do decline |
| `hosted_rooms.discussion.max_rounds` / `max_messages` | `3` / `10` | Inteiros positivos; inválido = default |
| `gateway.sessiondb_loop_guard` | `off` | `warn`, `raise` |
| `human_delay.mode` / `min_ms` / `max_ms` | `"off"` / `800` / `2500` | `natural`, `custom` |
| `privacy.redact_pii` | `false` | WhatsApp/Signal/Telegram apenas |
| `discord.require_mention` / `free_response_channels` / `auto_thread` / `free_response_auto_thread` | `true` / `""` / `true` / `false` | |
| `quick_commands.<nome>` | — | `type: exec|alias` |
(fonte: § Group Chat Session Isolation; § Unauthorized DM Behavior; § Native Hosted-Room Discussion Limits; § Gateway SessionDB Loop Guard; § Human Delay; § Privacy; § Discord; § Quick Commands)

### 3.21 Ferramentas
- `code_execution.mode` `project` (`strict`); `timeout` `300`; `max_tool_calls` `50` (fonte: § Code Execution).
- `web.backend` `firecrawl` (`searxng`,`parallel`,`tavily`,`perplexity`,`keenable`,`exa`; `nous` via Tool Gateway); `web.search_backend`, `web.extract_backend`; `web.keyless_fallback` `true`; `web.keyless_rescue` `true`; `web.provider_tier.{parallel,exa}` `free|paid`. Env: `FIRECRAWL_API_KEY`, `FIRECRAWL_API_URL`, `SEARXNG_URL`, `PARALLEL_API_KEY`, `PARALLEL_SEARCH_MODE` (`agentic` default), `TAVILY_API_KEY`, `PERPLEXITY_API_KEY`, `EXA_API_KEY`, `KEENABLE_API_KEY` (fonte: § Web Search Backends).
- `browser.inactivity_timeout` `120`; `command_timeout` `30`; `headed` `false`; `engine` `auto` (`lightpanda`); `executable_path` `""`; `user_data_dir` `""`; `chromium_args` `[]`; `cloud_provider` `local` (`browserbase`,`browser-use`,`firecrawl`,`nous`, plugin); `auto_local_for_private_urls` `true`; `allow_private_urls` `false` (alias legado de `security.allow_private_urls`); `cdp_url` `""`; `use_real_profile` `false`; `dialog_policy` `must_respond` (`auto_dismiss`,`auto_accept`); `dialog_timeout_s` `300` (fonte: § Browser).
- `checkpoints.enabled` `false`; `max_snapshots` `20` (fonte: § Checkpoints).

### 3.22 `delegation:`
`backend` `default`; `backends.<nome>`; `model`/`provider`/`base_url`/`api_key`/`api_mode` (vazio = herda / auto-detect; `api_mode` ∈ `chat_completions`,`codex_responses`,`anthropic_messages`); `compression_threshold_tokens` `0` (≥16000); `request_overrides`; `max_iterations` `null` (ilimitado); `max_concurrent_children` `10`; `prefix_stagger_seconds` `0` (máx. 60); `worktree_isolation` `false`; `max_spawn_depth` `1`; `orchestrator_enabled` `true`; `oneshot_max_children` `2`; `resumable_ttl_hours` `48`; `max_resumable` `32`; `auto_resume` `false`; `auto_resume_deadline_minutes` `360`; `gateway_mode` `auto` (`inline`,`background`); `fallback_providers` (null = herda; `[]` = desliga); `surface_child_process_notifications` (default suprimido); `child_timeout_seconds` (opt-in, default não documentado) (fonte: § Delegation; § Iteration Budget).

### 3.23 Segurança/approvals
`security.redact_secrets` `true`; `security.redact_phone_numbers` `true`; `security.website_blocklist.{enabled: false, domains: [], shared_files: []}`; `approvals.mode` `smart` (`manual`,`off`); `approvals.denial_breaker_threshold` `3`; `approvals.deny` (globs); `approvals.smart_policy` (fonte: § Security; § Website Blocklist; § Smart Approvals).

### 3.24 Diversos
- `timezone` `""` (IANA) (fonte: § Timezone).
- `network.force_ipv4` `false` (fonte: § Network).
- `onboarding.profile_build` `"ask"` (`"off"`); `seen` `{}`; `run` `null`; `step` `null` (fonte: § Onboarding).
- `webapp.enabled` `false`; `host` `127.0.0.1`; `port` `9120`; `public_url` `""` (fonte: § Webapp).
- `dashboard.theme` `"default"`; `show_token_analytics` `false`; `public_url` `""` (env `HERMES_DASHBOARD_PUBLIC_URL`); `trusted_proxies` `[]`; `oauth.{client_id, portal_url}`; `basic_auth.{username, password_hash, password, secret, session_ttl_seconds: 0 (=12h)}`; `drain_auth.{scope: "drain", min_secret_chars: 43}` (segredo via `HERMES_DASHBOARD_DRAIN_SECRET`); `ws_ping_interval` `20.0`; `ws_ping_timeout` `20.0`; `ws_orphan_reap_grace_s` `20.0`; `ssh_isolated_idle_grace_s` `900.0`; `ws_orphan_activity_stale_s` `600.0`; `startup_orphan_sweep` `true`; `sessions` `gateway` (`legacy`). Env `HERMES_TUI_SESSION_TTL_S` (6 h), `HERMES_TUI_WS_ORPHAN_REAP_GRACE_S` (fonte: § Dashboard).

---

## 4. Armadilhas e avisos

1. **Chaves YAML duplicadas sobrescrevem silenciosamente** — mesclar em um único `docker_volumes:` (fonte: § Docker Volume Mounts, warning). O próprio exemplo de referência do doc repete `title_generation:` duas vezes sob `auxiliary:` (fonte: § Full auxiliary config reference) — copiar literalmente perde o primeiro bloco (`enabled`, `language`...).
2. **`"main"` só vale em `auxiliary:`, `compression:` e fallback**; não em `model.provider` (use `custom`) (fonte: § The universal config pattern, warning).
3. **Modelo de resumo com contexto menor que o principal** → falha e os turnos do meio são **descartados sem resumo**, silenciosamente (fonte: § Stream progress timeout, warning "Summary model context length requirement").
4. **Agente local tem o mesmo acesso a arquivos que seu usuário** — usar `hermes tools` ou Docker (fonte: § `terminal.home_mode`, warning).
5. **`docker_forward_env`** torna o valor visível dentro do container (fonte: § Docker Credential Forwarding, warning).
6. **`docker_extra_args`** que conflitem com o hardening enfraquecem o isolamento silenciosamente (fonte: § Docker Backend).
7. **`docker_network: false`** com container antigo em rede → container removido e recriado; processos em background perdidos (fonte: § Docker Backend).
8. **Container compartilhado (`docker_shared_container_key`)**: o primeiro perfil que cria define imagem/volumes/shm; diferenças nos outros são ignoradas até recriar (fonte: § Container lifecycle).
9. **Upgrade com label `hermes-environment`**: primeiro start após upgrade cria container novo (fonte: § Container lifecycle). Sandboxes antigos `*_ws_*` e `default` de perfil nomeado deixam de ser usados — copiar dados manualmente (fonte: § Docker Backend).
10. **Subagentes paralelos compartilham o container** — `cd`, env e escritas colidem (fonte: § Container lifecycle).
11. **Reboot do host deixa container `Exited`**; processos em background perdidos (fonte: § Container lifecycle).
12. **Docker snap (AppArmor)**: `exec /sbin/docker-init: operation not permitted` / `exec /usr/bin/sleep: operation not permitted`. Preferir Docker do apt; `docker_snap_compat: true` remove reap de zumbis e permite setuid recuperar privilégios (fonte: § Snap-packaged Docker, LP#1908448).
13. **`docker_run_as_host_user: true`**: container não consegue `apt install` nem escrever em `/root/.npm` (fonte: § Running the Container as Your Host User).
14. **SSH env passthrough sem `AcceptEnv`** → variáveis descartadas silenciosamente; credenciais de provider nunca repassadas (fonte: § SSH Backend).
15. **Shell persistente**: só vars `export` persistem; funções/aliases do profile somem após o 1º comando com setting ligado (fonte: § Persistent Shell).
16. **Sync-back remoto** cobre só `~/.hermes/`, não arquivos de trabalho — copiar artefatos antes do teardown (fonte: § Remote-to-Host State Sync).
17. **Vercel**: `container_disk` ≠ `51200` falha; `vercel_runtime` deprecado e incompatível com `vercel_image`; OIDC só dev (fonte: § Vercel Sandbox Backend).
18. **Modal em gateway multiplexado** exige `MODAL_TOKEN_ID`+`MODAL_TOKEN_SECRET` no `.env` do perfil; `~/.modal.toml` só serve perfil único (fonte: § Modal Backend).
19. **WAL nunca é rebaixado ao vivo**; `hermes doctor` avisa `<db> is in WAL mode despite database.journal_mode=delete` (fonte: § Database Settings).
20. **`config.yaml` quebrado**: Hermes serve a cópia `good` mais nova e avisa em todo start; arquivo quebrado nunca é modificado (fonte: § Update Behavior).
21. **`updates.non_interactive_local_changes: discard`** descarta edições locais — só para instalações gerenciadas. Lockfiles `package-lock.json` do bridge WhatsApp/Photon são restaurados antes do stash (fonte: § Update Behavior).
22. **Variável `${VAR}` ausente** fica literal; tarefa auxiliar com chave recém-salva pode enviar `${VAR}` como chave até `/reload`/restart (fonte: § Credentials written by Hermes).
23. **`agent.restart_drain_timeout` aumentado sem `hermes gateway install`** → systemd SIGKILL no meio do drain. `TimeoutStopSec` = max(`restart_drain_timeout`, `cron_drain_timeout`+10 s) + 30 s, mínimo 60 s; launchd limita a 60 s (fonte: § Gateway Restart Drain, caution).
24. **Default `restart_drain_timeout: 0`** interrompe turnos em restart/update; turno não é re-executado (reenviar) (fonte: § Gateway Restart Drain).
25. **Lease de turno expirado** → mensagem rejeitada, usuário precisa reenviar; sem requeue (fonte: § Gateway Turn Lease Timeout).
26. **Chaves renomeadas/migradas**: `compression.summary_model|summary_provider|summary_base_url` → `auxiliary.compression.*` (config version 17) (fonte: § Context Compression, info); `display.tool_progress_overrides` → `display.platforms` (fonte: § Per-platform progress overrides); `clarify.timeout` → `agent.clarify_timeout` (fonte: § Clarify); `MESSAGING_CWD`/`TERMINAL_CWD` em `.env` → `terminal.cwd` (fonte: § Working Directory); `browser.backend` removido; `snapshot_threshold`, `record_sessions`, `allow_unsafe_evaluate`, `restrict_evaluate` sem efeito; `AGENT_BROWSER_*` não lidas (migradas no update; `AGENT_BROWSER_PROFILE` relativo vira absoluto) (fonte: § Browser); `tirith_*` removidas (fonte: § Security); `AUXILIARY_WEB_EXTRACT_*` obsoletas (fonte: § Environment Variables (legacy)); `prompt_caching.cache_ttl: "5m"` do template antigo removido na migração v54 (config sem `_config_version` não migra) (fonte: § Prompt caching); `verify_on_stop` desligado pela migração (fonte: § Verify-on-Stop); singularity saiu do core para plugin (fonte: § Singularity/Apptainer Backend).
27. **`agent.max_turns` ilimitado por default** — custo sem teto por turno; aviso de orçamento 70/90% foi removido (abril 2026) (fonte: § Iteration Budget).
28. **`no_progress_timeout` maior que o orçamento do host** é cortado silenciosamente; subir só `timeout` não amplia a janela de progresso (fonte: § Stream progress timeout).
29. **Valor custom de reasoning como string fora da escada** → `Unknown reasoning_effort '<value>', using default (medium)`; usar forma dict (fonte: § Custom reasoning tier names).
30. **`background_review.reasoning_effort`** ignorado em review same-model (fonte: § The universal config pattern).
31. **`provider_routing` e `openrouter.min_coding_score` não propagam** para tarefas auxiliares — usar `extra_body` por tarefa (fonte: § OpenRouter routing & Pareto Code).
32. **`provider: "main"` em vision** exige endpoint multimodal (fonte: § Common Setups, warning).
33. **Fast mode** nunca enviado via OpenRouter, Nous Portal, Azure, Bedrock ou `base_url` custom; janelas `auto`/`cold` reescrevem o cache Anthropic (fonte: § Fast Mode).
34. **Streaming master switch off por default**; per-plataforma só restringe; perfil servido em multiplex sem bloco `streaming:` próprio não faz stream (fonte: § Gateway Streaming, note).
35. **Signal não suporta progress bubbles** — manter `tool_progress: off` (fonte: § Per-platform progress overrides).
36. **`approvals.deny`**: globs devem estar entre aspas (`*` inicial nu = erro de parse) (fonte: § Deny rules).
37. **`hosted_rooms.*` no perfil errado** não tem efeito — vai no `config.yaml` do home com `shared-state.db` (fonte: § Native Hosted-Room Discussion Limits).
38. **`timezone` inválido** (ex.: `Asia/Tokio`) cairia silenciosamente em hora local; `hermes doctor` reporta. Logs sempre na hora local da máquina. No Windows, `execute_code` não herda o `TZ` (fonte: § Timezone).
39. **`stt.language` default é `"en"`** — deixar só o provider vazio ainda resolve inglês; auto-detect exige limpar ambos e `HERMES_LOCAL_STT_LANGUAGE` (fonte: § Speech-to-Text).
40. **`stt.prompt` é enviado ao provider** com o áudio — não colocar segredos (fonte: § Transcription prompt, warning).
41. **Provider STT explícito indisponível** = erro, sem troca automática (fonte: § Speech-to-Text).
42. **Seleção web existente**: adicionar chave ao `.env` não muda a rota (fonte: § Web Search Backends).
43. **`max_concurrent_sessions`** falha aberto; não serve para `$HERMES_HOME` compartilhado entre máquinas (fonte: § Group Chat Session Isolation).
44. **Writes em estado do Hermes falhando**: checar `HERMES_WRITE_SAFE_ROOT`; usar `cronjob_manage`/`hermes cron edit` em vez de patch em `jobs.json` (fonte: § File-mutation verifier).
45. **`HERMES_CODEX_TTFB_TIMEOUT_SECONDS` / stale explícitos** são usados como estão, inclusive em endpoints locais — podem matar prefill longo (fonte: § API Timeouts).
46. **`auto_resume: true`** gasta tokens sem supervisão (fonte: § Delegation).
47. **Delegation backend com plugin ausente** falha fechado (tool error) (fonte: § Delegation).

---

## 5. Diagnóstico (sintoma → causa → correção → verificação)

| Sintoma | Causa provável | Correção | Verificar |
|---|---|---|---|
| Comandos de terminal falham imediatamente / tool desabilitada | Backend mal configurado | Docker: `docker version`; SSH: definir `TERMINAL_SSH_HOST`+`TERMINAL_SSH_USER`; Modal/Daytona/Sprites: tokens; voltar a `terminal.backend local` | `hermes doctor` (fonte: § Common Terminal Backend Issues) |
| Container morre ao iniciar com `operation not permitted` | Docker via snap/AppArmor | Docker do apt ou `docker_snap_compat: true` | Warning logado no start do container (fonte: § Snap-packaged Docker) |
| Arquivos root-owned em bind mounts | Container roda como root | `docker_run_as_host_user: true` | Dono dos arquivos no host (fonte: § Running the Container as Your Host User) |
| Variáveis de skill não chegam no host SSH | `sshd` sem `AcceptEnv` | Adicionar `AcceptEnv` e recarregar sshd | Remote shell vê a var (fonte: § SSH Backend) |
| Gateway cai junto com build pesado / OOM | Sem sessão systemd de usuário → comando no cgroup do gateway | `sudo loginctl enable-linger <user>` + restart | Ausência do warning por processo; scopes `hermes-fg-*` (fonte: § Foreground command isolation) |
| Systemd mata gateway durante drain | `TimeoutStopSec` antigo | `hermes gateway install` | Unit atualizado (fonte: § Gateway Restart Drain) |
| Plataforma "retrying" para sempre | Token revogado / intents faltando | Corrigir credencial | `hermes status` mostra `needs_attention: true`, `retrying_since`; erros `telegram_auth_error`, `discord_intents_required`, `SIDECAR_DEPS_MISSING`, `SIDECAR_NODE_MISSING` (fonte: § Reconnect Attention Escalation) |
| "⚠️ Agent session appears stalled…" | Agente sem atividade ≥ `session_stall_timeout` com follow-up pendente | `/new`, `/stop` ou esperar | Log WARNING (fonte: § Session Stall Watchdog) |
| "Turn setup stalled … Please resend your message" | Setup excedeu `agent.gateway_timeout` | Reenviar | — (fonte: § Session Stall Watchdog) |
| Telegram derruba conexão em turno longo / parece congelado | Hygiene de compressão segurando o turno | Ajustar `hygiene_max_turn_hold_seconds` (default 10) | — (fonte: § Context Compression) |
| Contexto perdido após compressão | Modelo de resumo com janela menor | Usar modelo com janela ≥ principal | — (fonte: § Stream progress timeout, warning) |
| `... stream stalled: no new output for Ns` | `no_progress_timeout` (60 s) | Subir `auxiliary.<task>.no_progress_timeout` | Log (fonte: § Stream progress timeout) |
| `Auxiliary <task>: request to <base_url> timed out after <N>s` | Modelo local lento | Subir `auxiliary.<task>.timeout` | Log (fonte: § Full auxiliary config reference, tip) |
| Tarefa auxiliar roda no modelo principal | Bloco `auxiliary.<task>` não resolvível | Corrigir provider/credencial | `hermes doctor` lista os blocos que falham; warning em `agent.log` (fonte: § The universal config pattern) |
| `400 Unrecognized request argument supplied: reasoning_effort` | Endpoint não aceita reasoning | Automático: retry sem campo | — (fonte: § The universal config pattern) |
| `400 Unsupported parameter: 'reasoning.effort'` | Modelos chat-era OpenAI | Hermes já não envia | — (fonte: § Reasoning Effort, note) |
| Tool calls vazios / delegações sem efeito em vLLM | Caminho de tool-call em streaming quebrado | `model.streaming: false` | — (fonte: § Disabling API streaming) |
| Endpoint rejeita requests não-streaming (`Non-stream chat request is currently not supported`) | Endpoint stream-only | `auxiliary.stream_only_base_urls` | — (fonte: § Stream-only endpoints) |
| Modelo descreve ações em vez de agir | Sem enforcement | `agent.tool_use_enforcement: true` ou lista | — (fonte: § Tool-Use Enforcement) |
| Rodapé "File-mutation verifier: N file edit(s) FAILED" | Patches/writes falharam (denylist, `HERMES_WRITE_SAFE_ROOT`, `old_string`, syntax gate) | Corrigir; confiar no rodapé, não no resumo | `git status` / `read_file` (fonte: § File-mutation verifier) |
| Mensagem de limite de sessões | `max_concurrent_sessions` atingido | Liberar/aumentar | `hermes status --full` (fonte: § Group Chat Session Isolation) |
| Gateway trava todas as plataformas | I/O síncrono de `state.db` no event loop | `gateway.sessiondb_loop_guard: warn` | Call sites no log (fonte: § Gateway SessionDB Loop Guard) |
| `<db> is in WAL mode despite database.journal_mode=delete` / `cannot prove the database is quiet` | DB em WAL com processos abertos | Parar processos listados (`<db> is held by PID <n>`), `hermes sessions set-journal-mode delete` | `hermes doctor` (fonte: § Database Settings) |
| Conexões travam ~timeout em IPv6 quebrado | AAAA preferido | `network.force_ipv4: true` (Happy Eyeballs já mitiga) | `hermes doctor` check `IPv6 route` (fonte: § Network) |
| Gateway consome muita memória | Cache de agentes | `agent.agent_cache.memory_high_mb` | Log `Agent cache pressure: anon RSS ... evicting ...` (fonte: § Gateway Agent Cache) |
| Webapp não abre remotamente | `host` sem sign-in provider / porta ocupada / IP inválido | Configurar provider de sign-in, corrigir host, restart | `hermes webapp --status` (fonte: § Webapp) |
| Prompt cache não aquece | Janela `unknown`/`assumed`, preço desconhecido, prompt < 1,024 tokens, thinking com budget | — | `/context`, `agent.log` `prompt cache warming stopped: <reason>` (fonte: § Keeping the prompt cache warm) |
| "Prompt cache: expired…" | Pausa > TTL | `cache_ttl` / `auto` | `/context`, `/usage`, status bar `● live` / `○ cold` (fonte: § Prompt caching) |
| `/tmp`/disco cheio com scratch | Entradas com arquivos root-owned de container | Rodar o `sudo rm -rf '<path>'` logado | `~/.hermes/logs/scratch-prune.log`, `hermes doctor` (fonte: § Terminal Backend Configuration) |
| Typo de chave aceito | Caminho desconhecido sob seção conhecida | Corrigir | `hermes config get` mostra aviso em stderr; `hermes config check` (fonte: § Managing Configuration) |
| Sprites/plugin com setting inválido não inicia | Valor inválido em `plugins.entries.sprites.settings` | Corrigir | `hermes doctor` (fonte: § Sprites Backend) |

---

## 6. Segurança

- **Segredos**: sempre em `.env`; credenciais escritas pelo Hermes vão para `.env` com referência `${...}` no config. Variáveis `HERMES_MODEL_API_KEY`, `AUXILIARY_<TASK>_API_KEY`, `HERMES_DELEGATION_API_KEY`, `HERMES_CUSTOM_*_API_KEY`, `HERMES_PROVIDER_*_API_KEY` são **sempre removidas** dos ambientes de terminal/subprocesso, mesmo com `env_passthrough`/`inherit_credentials`. Com backend de config remoto, valores ficam como dados (sem `.env` compartilhado) (fonte: § Credentials written by Hermes).
- **`security.redact_secrets: true`** (default) redige padrões de chave em saída de tool e logs; leitura de arquivos com segredo (`.env`, rc de shell, `~/.aws/credentials`, `.netrc`, `.pgpass`, `.npmrc`, `.pypirc`, `.git-credentials`, o `config.yaml` do Hermes e `backups/config/`) mascara atribuições com `«redacted-secret»` (fonte: § Security).
- **`security.redact_phone_numbers: true`** mascara E.164 em respostas no chat; `false` só em setup de operador único confiável (fonte: § Security).
- **`privacy.redact_pii`** (hash de IDs) só WhatsApp/Signal/Telegram; Discord/Slack excluídos (fonte: § Privacy).
- **Approvals**: `mode: off` = `HERMES_YOLO_MODE=true`, desliga toda checagem — só em ambiente sandboxed confiável. `approvals.deny` bloqueia mesmo sob `--yolo`/`/yolo`/`off`. `smart_policy` vai no canal confiável do guardião. Breaker de negações default 3 (fonte: § Smart Approvals).
- **Blocklist de sites**: off por default; cobre `web_extract`, navegação do browser, URLs de `vision_analyze`/`video_analyze`, downloads do skills hub; **não** cobre resultados de `web_search`, anexos kanban, monitores cron, downloads de mídia do gateway (só checagem SSRF). Redirect de `web_extract` é pego após o fetch (host bloqueado já viu a request) (fonte: § Website Blocklist).
- **Browser privado**: `allow_private_urls` default `false`; `auto_local_for_private_urls: true` abre LAN/localhost em Chromium local quando há cloud provider (fonte: § Browser).
- **Isolamento de terminal**: `local` = sem isolamento; Docker com hardening; `docker_mount_cwd_to_workspace: false` preserva a fronteira; `container_persistent: false` quando o sandbox é fronteira entre conversas; `docker_network: false` para air-gap; `home_mode: profile` para isolar credenciais de CLI por perfil (fonte: § Backend Overview; § Docker Backend; § Optional: Mount the Launch Directory; § `terminal.home_mode`).
- **`code_execution`**: scrubbing de `*_API_KEY`, `*_TOKEN`, `*_SECRET`, `*_PASSWORD`, `*_CREDENTIAL`, `*_PASSWD`, `*_AUTH` em ambos os modos (fonte: § Code Execution).
- **Skills/memória**: `skills.write_approval`, `memory.write_approval`, `skills.guard_agent_created` (off); review em background sempre escaneado. Gates não cobrem edições via file tools genéricas ou terminal (fonte: § Skill Settings; § Memory Configuration).
- **DMs desconhecidas**: `unauthorized_dm_behavior` `pair` (default), `ignore`, `decline` (fonte: § Unauthorized DM Behavior).
- **Exposição de rede**: `webapp.host` `0.0.0.0`/`::`/IP local ou `public_url` exige sign-in do dashboard; sem provider serve apenas clientes nativos. Clientes nativos nunca fazem sign-in. Em container usar `0.0.0.0`. `dashboard.trusted_proxies` controla `X-Forwarded-*` (wildcards e `/0` rejeitados; loopback sempre confiável). `dashboard.oauth` engaja com `--host` e sem `--insecure`. Preferir `basic_auth.password_hash` (scrypt) a `password` em texto; `secret` vazio = aleatório por processo (fonte: § Webapp; § Dashboard).
- **Git interno**: `ssh -o BatchMode=yes` por default (sem prompts) (fonte: § SSH authentication).
- **Daybreak** não é enviado a mensageria, cron, subagentes, ACP etc.; não concede acesso (fonte: § OpenAI Daybreak).
- **STT prompt** enviado ao provider hospedado (fonte: § Transcription prompt).

---

## 7. Lacunas e contradições

1. **Precedência**: a lista declara `config.yaml` > `.env`, mas várias env vars sobrescrevem o config (`HERMES_RESTART_DRAIN_TIMEOUT`, `HERMES_VERIFY_ON_STOP`, `HERMES_TIMEZONE`, `HERMES_LANGUAGE`, `TERMINAL_*`, `MALLOC_ARENA_MAX`). Não há regra geral sobre env var exportada no processo vs. `.env` vs. config (fonte: § Configuration Precedence vs. seções citadas).
2. **`context_file_max_chars`**: default `null` dinâmico (piso 20K, teto 500K) em § Context File Truncation vs. "default 20,000" em § Context Files.
3. **`loop_caps`**: defaults `50`, mas o texto diz que espelha Claude Code "which also default to 200" (fonte: § Tool-Loop Guardrails; § Per-turn runaway-loop caps).
4. **Web backends**: "five backend providers", mas a config lista 7 (`firecrawl`, `searxng`, `parallel`, `tavily`, `perplexity`, `keenable`, `exa`) e a tabela 6 (sem Keenable) (fonte: § Web Search Backends).
5. **Bloco `title_generation` duplicado** na referência auxiliar (fonte: § Full auxiliary config reference).
6. **`auxiliary.compression.timeout`**: default `120` na referência, mas § Context Compression fala em "`auxiliary.compression.timeout`, minimum 300s" / "itself at least 300s".
7. **Raise por tamanho de contexto**: § Provider Timeouts cita 240 s >50k / 300 s >100k (stream); § API Timeouts cita 150 s >50k / 240 s >100k (non-stream) — detectores diferentes, mas o doc não reconcilia.
8. **`display.language`**: comentário YAML não lista `ar`; texto lista `ar` (fonte: § Display Settings vs. § UI language).
9. **Exemplo de runtime footer** (`12 tool calls · 2m 14s · $0.042`) não corresponde aos campos suportados (`model`, `context_pct`, `latency`, `served_model`, `cwd`) (fonte: § Runtime-metadata footer).
10. **Delegation**: "All configured providers are supported" mas lista só `openrouter`, `nous`, `zai`, `kimi-coding`, `minimax`, `minimax-cn` (fonte: § Delegation).
11. **Não documentados nesta página**: default de `agent.gateway_timeout`; default de `delegation.child_timeout_seconds`; chaves de `fallback_providers`/`fallback_model` (remete a providers.md); bloco `secrets:`; `custom_providers` completo; `platforms.<name>` (token, `reply_to_mode`, `extra`); `gateway.multiplex_profiles`; `security.allow_private_urls`; `compression.checkpoint_required`; `sessions.prompt_cache_clock` detalhes; `inherit_credentials`; `model.default`/`model.base_url` (só aparecem em exemplo MiniMax); Telegram/WhatsApp/Google Workspace específicos (não cobertos); portas além de `webapp.port: 9120`; configuração do próprio systemd unit além de `TimeoutStopSec`.
12. **"Tool/skill config ainda requer os caminhos de reload usuais"** — quais caminhos não é especificado (fonte: § Context Compression, tip).
13. **`unauthorized_dm_behavior`** aparece como top-level, `whatsapp:` e `platforms.<platform>.` — relação entre `whatsapp:` e `platforms.whatsapp` não explicada (fonte: § Unauthorized DM Behavior).
14. **Defaults do `display.streaming`**: CLI `display.streaming: false` no bloco de referência; exemplo de § CLI Streaming mostra `true` (ilustrativo, não default).
15. **Recomendações de `tool_output`/`file_read_max_chars`** por tamanho de modelo são exemplos, sem fórmula (fonte: § File Read Safety; § Tool Output Truncation Limits).
