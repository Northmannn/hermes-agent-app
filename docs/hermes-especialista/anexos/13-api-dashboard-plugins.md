# 13 — Superfícies programáticas (API server, Web Dashboard, ACP, biblioteca Python) e plugins

Fonte: `NousResearch/hermes-agent` @ a58c96e. Caminhos relativos a `website/docs/`. Abreviações: **API** = `user-guide/features/api-server.md`; **DASH** = `user-guide/features/web-dashboard.md`; **ACP** = `user-guide/features/acp.md`; **PI** = `developer-guide/programmatic-integration.md`; **PY** = `guides/python-library.md`; **PLG** = `user-guide/features/plugins.md`; **BIP** = `user-guide/features/built-in-plugins.md`; **CAT** = `user-guide/features/plugin-catalog.md`; **EXT** = `user-guide/features/extending-the-dashboard.md`; **MCPC** = `guides/manage-hermes-cloud-with-mcp.md`.

---

## 1. Modelo mental

### 1.1 Visão geral
- Três protocolos dirigem o mesmo núcleo `AIAgent`: **ACP** (JSON-RPC/stdio, IDEs; `acp_adapter/`), **TUI gateway** (JSON-RPC/stdio ou WebSocket; `tui_gateway/server.py`), **API server** (HTTP+SSE OpenAI-compatível; `gateway/platforms/api_server.py`). Embed Python in-process: `run_agent.AIAgent`. Não existe `--mode rpc`. (fonte: PI § Programmatic Integration; PI § Which one should I use?; PI § A note on `--mode rpc`)
- Escolha: frontend OpenAI-compatível / cliente HTTP / automação curl → **API server**; host próprio com todos os recursos (slash commands, approvals, clarify, branching) → **TUI gateway**; IDE ACP → **ACP**. (fonte: PI § Which one should I use?)
- **Langflow não é mencionado** em nenhum arquivo lido — não documentado. O padrão documentado para qualquer cliente OpenAI-compatível: base URL `http://<host>:8642/v1` + `Authorization: Bearer <API_SERVER_KEY>`. (fonte: API § Quick Start; API § Compatible Frontends)

### 1.2 API server
- **Hospedado pelo gateway**: habilita-se no `.env` e sobe com `hermes gateway` (log `[API Server] API server listening on http://127.0.0.1:8642`). (fonte: API § Quick Start)
- **Ferramentas**: atende com o toolset completo (terminal, arquivos, web search, memória, skills); `GET /v1/toolsets` mostra os toolsets resolvidos para a plataforma `api_server`. Tool calls listadas em `/v1/responses` já foram **executadas no servidor** (`"status": "completed"`), nunca devolvidas para o cliente executar. (fonte: API § API Server; API § Skills and toolsets discovery; API § POST /v1/responses)
- **System prompt do cliente** (`system` ou `instructions`) é **sobreposto** ao prompt central; tools/memória/skills permanecem. (fonte: API § System Prompt Handling)
- **Modelo anunciado**: `/v1/models` mostra um alias — nome do profile, ou `hermes-agent` no default. (fonte: API § GET /v1/models)
- **Fila**: requisições entram na fila durável de admissão do gateway. Modos: *canonical* (gateway com session authority) e *legacy* (sem). (fonte: API § Conversation and terminal-result semantics; API § Idempotency keys)
- **Sessões / estado**:
  - Chat Completions: documentado como "Stateless" (histórico em `messages`), mas sem `X-Hermes-Session-Id` a sessão é derivada do system prompt + 1ª mensagem do usuário e turnos seguintes caem nela (inclusive após restart); com o header, o histórico vem do servidor. (fonte: API § POST /v1/chat/completions; API § Idempotency keys)
  - Responses: stateful via `previous_response_id` (reconstrói inclusive tool calls; mesma sessão) ou `conversation` nomeada. (fonte: API § Multi-turn with previous_response_id; API § Named conversations)
  - Runs: `session_id` carrega o transcript da sessão; `conversation_history` não-vazio é autoritativo. (fonte: API § Conversation and terminal-result semantics; API § POST /v1/runs)
  - Sessões de outra superfície (CLI, TUI, Desktop, ACP, mensageria) **não** podem ser vinculadas pela API → HTTP 409 `permission_denied`; usar o WebSocket do gateway (`prompt.submit`). (fonte: API § POST /v1/runs)
  - `X-Hermes-Session-Key` = escopo estável de memória de longo prazo (Honcho), independente do `X-Hermes-Session-Id` (que rotaciona em `/new`); máx. 256 chars, sem `\r`/`\n`/`\x00`, ecoado na resposta. (fonte: API § Long-term memory scoping)
- **Streaming (SSE)**: Chat Completions → `chat.completion.chunk` + evento nomeado `hermes.tool.progress`; Responses → eventos OpenAI (`response.created`, `response.output_text.delta`, `response.output_item.added/done`, `response.completed`) com itens `function_call`/`function_call_output`. Todo stream emite `: keepalive` após 10 s sem eventos. Raciocínio: `delta.reasoning_content` / item `reasoning`. (fonte: API § POST /v1/chat/completions)
- **Proxy mode**: outro gateway com `GATEWAY_PROXY_URL` apontando para este API server repassa todas as mensagens (ex.: container Matrix E2EE → agente no host). (fonte: API § Proxy Mode)

### 1.3 Web Dashboard
- UI web para config, API keys (`.env`), sessões, logs, analytics, cron, profiles, skills, MCP, webhooks, pairing, canais, sistema. `hermes dashboard` → `http://127.0.0.1:9119`. (fonte: DASH § Quick Start; DASH § Pages)
- **Deprecado**: `hermes dashboard` é substituído pelo **Webapp do gateway** (`hermes webapp`) e pelo Hermes Desktop; `hermes serve` também deprecado como host de chats. Continua funcionando, com avisos. (fonte: DASH § Hermes Web Dashboard)
- Superfície **de máquina**: um servidor gerencia todos os profiles (`?profile=<name>`); `--isolated` dá servidor por profile mas **não é fronteira de segurança**. (fonte: DASH § Managing multiple profiles)
- **Chat tab** = TUI real (`hermes --tui`) via PTY em WebSocket `/api/pty`; exige Node.js e POSIX (Windows nativo → WSL2). (fonte: DASH § Chat)
- `dashboard.sessions: gateway` (default; `legacy` em Hermes Cloud): chats `/api/ws` vão ao gateway do profile, e **iniciar o dashboard inicia o gateway** (que roda cron e conecta canais). (fonte: DASH § Dashboard chats run in the gateway)
- **Auth**: loopback = sem login; não-loopback = auth gate obrigatório (fail-closed). Todo usuário autenticado **age como o dono**. (fonte: DASH § Authentication (gated mode); DASH § One owner per Hermes)
- Extensível: temas em `~/.hermes/dashboard-themes/`, UI plugins (`manifest.json` + JS) e backend plugins (FastAPI `router` montado em `/api/plugins/<name>/`). (fonte: EXT § Extending the Dashboard)

### 1.4 ACP (resumo)
- `hermes acp` / `hermes-acp` / `python -m acp_adapter`; stdout reservado ao JSON-RPC, logs em stderr. Extra: `cd ~/.hermes/hermes-agent && python -c "import pm; pm.sync_venv(['acp'], explicit=True)"`. Checagem: `hermes acp --version`, `hermes acp --check`; setup: `hermes acp --setup`. (fonte: ACP § Installation; ACP § Launching the ACP server)
- Toolset `hermes-acp` (arquivos, `terminal`/`process`, web/browser, memória, todo, session search, skills, `execute_code`, `delegate_task`, vision); sem mensageria/cron. `platform_toolsets.acp` substitui; `agent.disabled_toolsets` remove; `no_mcp` tira MCP. (fonte: ACP § What Hermes exposes in ACP mode)
- O processo ACP é **viewer do daemon gateway**; mesma config (`~/.hermes/.env`, `config.yaml`, `skills/`, `state.db`). (fonte: ACP § Host integration; ACP § Configuration and credentials)
- Aprovações: `allow_once`, `allow_session`, `allow_always` (allowlist permanente), `deny`; espera = `approvals.timeout` (default 300 s); timeout/erro nega; o host pode responder sozinho (Buzz auto-aprova). (fonte: ACP § Approvals)

### 1.5 Biblioteca Python (resumo)
- `git clone ...; cd hermes-agent; source ./activate`; rodar o app no checkout ativado; sem wheel suportada; mesmas env vars do CLI. (fonte: PY § Installation)
- `from run_agent import AIAgent`; `agent.chat(msg)` → str; `agent.run_conversation(user_message, task_id=, conversation_history=, system_message=)` → `{"final_response", "messages"}`. Use `quiet_mode=True`; **uma instância por thread/tarefa**. Parâmetros: `model`, `enabled_toolsets`, `disabled_toolsets`, `ephemeral_system_prompt`, `max_iterations` (500), `skip_context_files`, `skip_memory`, `api_key`, `base_url`, `platform`, `save_trajectories`. (fonte: PY § Basic Usage; PY § Full Conversation Control; PY § Key Constructor Parameters)

### 1.6 Plugins
- **Tipos**: gerais (tools, hooks, slash/CLI commands; multi-seleção; `~/.hermes/plugins/`), memory providers (um ativo), context engines (um ativo), model providers (vários; escolhe via `--provider`/config). Subdiretórios `platforms/`, `image_gen/`, `delegation/`. (fonte: PLG § Plugin types; PLG § Plugin sub-categories)
- **Descoberta**: Bundled `<repo>/plugins/` → User `~/.hermes/plugins/` → Project `.hermes/plugins/` (não carregado pelo gateway) → pip `hermes_agent.plugins` → Nix (`services.hermes-agent.extraPlugins`/`extraPythonPackages`); posterior vence em colisão. (fonte: PLG § Plugin discovery)
- **Opt-in**: nada com hooks/tools carrega sem estar em `plugins.enabled`; `plugins.disabled` sempre vence. Exceções auto-carregadas: plataformas e backends **bundled**, memory providers (`memory.provider`), context engines (`context.engine`), model providers. (fonte: PLG § Plugins are opt-in; PLG § What the allow-list does NOT gate)
- **Catálogo**: entradas YAML revisadas por humano com SHA exato; `hermes plugins install <name>`; tiers `official`/`verified`/`community`. "Catalogado ≠ auditado". (fonte: CAT § What's in an entry; CAT § Trust model)
- **Confiança**: Python in-process; capabilities = consentimento/auditoria, **não sandbox**; isolamento opcional `plugins.isolation: host`. Código de plugin roda **no gateway** (`print` → `gateway-stdio.log`, `input()` = EOF, `os.getcwd()` do gateway; usar `ctx.session_cwd()`). (fonte: PLG § Plugin capabilities and consent; PLG § Running plugins out of process; PLG § Plugin code inside the gateway)

---

## 2. Procedimentos

### 2.1 Habilitar o API server e chamar com curl
`~/.hermes/.env`:
```bash
API_SERVER_ENABLED=true
API_SERVER_KEY=change-me-local-dev
# API_SERVER_CORS_ORIGINS=http://localhost:3000   # só se um navegador chamar direto
```
`hermes gateway`, depois:
```bash
curl http://localhost:8642/v1/chat/completions \
  -H "Authorization: Bearer change-me-local-dev" \
  -H "Content-Type: application/json" \
  -d '{"model": "hermes-agent", "messages": [{"role": "user", "content": "Hello!"}]}'
```
(fonte: API § Quick Start)

Equivalente em `config.yaml` (env vence; bloco também aceito em `gateway.platforms.api_server:` ou `platforms.api_server:`):
```yaml
gateway:
  api_server:
    enabled: true
    port: 8642
    host: 127.0.0.1
    key: your-secret-key
    cors_origins: http://localhost:3000
    model_name: my-hermes
    max_concurrent_runs: 10
    history_tool_output_max_chars: 0
```
(fonte: API § config.yaml)

Sondagens:
```bash
curl http://localhost:8642/health                    # {"status": "ok"}; também /v1/health (público)
H="Authorization: Bearer $API_SERVER_KEY"
curl -H "$H" http://localhost:8642/v1/capabilities
curl -H "$H" http://localhost:8642/v1/models
curl -H "$H" http://localhost:8642/v1/toolsets       # e /v1/skills
curl -H "$H" "http://127.0.0.1:8642/api/model/options?refresh=1"
curl -H "$H" http://localhost:8642/health/detailed   # readiness; degradado ainda = HTTP 200
```
(fonte: API § GET /health; API § GET /health/detailed; API § GET /v1/capabilities; API § Skills and toolsets discovery; API § GET /api/model/options)

Chat Completions com streaming e continuidade (headers documentados):
```bash
curl -N http://localhost:8642/v1/chat/completions \
  -H "$H" -H "Content-Type: application/json" \
  -H "X-Hermes-Session-Id: transcript-alpha" \
  -H "X-Hermes-Session-Key: agent:main:webui:dm:user-42" \
  -H "Idempotency-Key: <chave-unica>" \
  -d '{"model": "hermes-agent", "stream": true, "messages": [{"role": "user", "content": "Resuma o status do repo"}]}'
```
(fonte: API § Long-term memory scoping; API § Idempotency keys; API § POST /v1/chat/completions)

Responses (stateful):
```bash
curl http://localhost:8642/v1/responses -H "$H" -H "Content-Type: application/json" \
  -d '{"model": "hermes-agent", "input": "What files are in my project?", "instructions": "You are a helpful coding assistant.", "store": true}'
# próximo turno: {"input": "Now show me the README", "previous_response_id": "resp_abc123"}
# ou: {"input": "Run the tests", "conversation": "my-project"}
```
`GET`/`DELETE /v1/responses/{id}` recupera/apaga. (fonte: API § POST /v1/responses; API § Multi-turn with previous_response_id; API § Named conversations)

Runs (orquestradores; corpo aceita `input`, `session_id`, `instructions`, `conversation_history`, `previous_response_id`):
```bash
curl -X POST http://localhost:8642/v1/runs -H "$H" -H "Content-Type: application/json" \
  -H "Idempotency-Key: <1-255 ASCII visíveis>" -d '{"input": "Liste os arquivos alterados", "session_id": "space-session"}'
# → {"run_id": "run_abc123", "status": "started"}
curl -H "$H" http://localhost:8642/v1/runs/run_abc123            # poll
curl -N -H "$H" http://localhost:8642/v1/runs/run_abc123/events  # SSE
curl -X POST -H "$H" http://localhost:8642/v1/runs/run_abc123/stop
curl -X POST -H "$H" -H "Content-Type: application/json" http://localhost:8642/v1/runs/run_abc123/approval \
  -d '{"request_id": "<prompt_id>", "execution_generation": 3, "choice": "once"}'
```
Os curls de runs foram montados a partir do formato documentado (o corpo de criação não aparece literalmente). `pending_controls` em `GET /v1/runs/{id}` traz `prompt_id`/`execution_generation`. Clarify: `POST /v1/runs/{id}/clarify` com `request_id`, `execution_generation`, `answer`. (fonte: API § POST /v1/runs; API § GET /v1/runs/{run_id}; API § POST /v1/runs/{run_id}/approval; API § POST /v1/runs/{run_id}/clarify)

Sessions REST (literal):
```bash
curl -X POST http://localhost:8642/api/sessions/$ID/fork -H "Authorization: Bearer $API_SERVER_KEY" -d '{"title": "explore alt path"}'
curl -N -X POST http://localhost:8642/api/sessions/$ID/chat/stream -H "Authorization: Bearer $API_SERVER_KEY" -d '{"input": "what files changed in the last hour?"}'
```
(fonte: API § Sessions API)

### 2.2 Cliente externo OpenAI-compatível (Open WebUI, Langflow, SDK)
- Base URL `http://localhost:8642/v1`; API key = `API_SERVER_KEY`; modelo = `hermes-agent` / nome do profile / `API_SERVER_MODEL_NAME`. SDK: `OpenAI(base_url="http://localhost:8642/v1")`. Frontends testados: Open WebUI (guia próprio), LobeChat, LibreChat (`librechat.yaml`), AnythingLLM (Generic OpenAI), NextChat (`BASE_URL`), ChatBox (API Host), Jan, HF Chat-UI (`OPENAI_BASE_URL`), big-AGI. (fonte: API § Compatible Frontends; API § Environment Variables)
- Conexão servidor-a-servidor **não precisa de CORS**. (fonte: API § CORS)
- **Modelo por requisição**: em `/v1/chat/completions` e `/v1/responses`, `model` sem `provider` é **ignorado** salvo `gateway.platforms.api_server.direct_model_requests: true`; com `provider`, ou em `/v1/runs`/session-chat, é honrado. Precedência: `/model` da sessão → `model_routes` (alias) → `model`/`provider` diretos → defaults. `provider` conflitante com alias → `400`. `model_options` (ex. `reasoning_effort`, `service_tier`) é sempre por requisição. (fonte: API § Per-request model selection)
- **Um API server por pessoa** (profile, porta e chave próprias):
  ```bash
  hermes profile create alice
  cat >> ~/.hermes/profiles/alice/.env <<EOF
  API_SERVER_ENABLED=true
  API_SERVER_PORT=8643
  API_SERVER_KEY=alice-secret
  EOF
  hermes -p alice gateway &
  ```
  → `http://localhost:8643/v1/models` anuncia `alice`. (fonte: API § Multi-User Setup with Profiles)
- **Multiplex** (`gateway.multiplex_profiles`): `/p/<profile>/v1/...` exige o `API_SERVER_KEY` do próprio profile; sem chave, o prefixo fica inacessível. (fonte: API § Multi-profile routing)

### 2.3 Dashboard: lançar e expor com segurança
- Local: `hermes dashboard` (sem auth em loopback). Acesso remoto sem auth: manter `127.0.0.1` e usar túnel SSH/Tailscale. (fonte: DASH § When the gate engages)
- **Atrás de reverse proxy TLS** (formato documentado):
  1. Provider de auth (obrigatório: `public_url` não-loopback sempre liga o gate):
     ```bash
     HASH=$(python -c "from plugins.dashboard_auth.basic import hash_password; print(hash_password('choose-a-strong-password'))")
     cat >> ~/.hermes/.env <<EOF
     HERMES_DASHBOARD_BASIC_AUTH_USERNAME=admin
     HERMES_DASHBOARD_BASIC_AUTH_PASSWORD_HASH=$HASH
     HERMES_DASHBOARD_BASIC_AUTH_SECRET=$(openssl rand -base64 32)
     EOF
     chmod 600 ~/.hermes/.env
     ```
     ou `hermes dashboard password --username admin --password-stdin < /run/secrets/dashboard_password`. (fonte: DASH § Worked example: username/password; DASH § Setting the password from the command line)
  2. `config.yaml`:
     ```yaml
     dashboard:
       public_url: "https://dashboard.example.com/hermes"
       trusted_proxies:
         - "172.20.0.5"     # IP exato do proxy, ou CIDR delimitado
     ```
  3. `hermes dashboard --host 127.0.0.1 --port 9119 --no-open`; proxy TLS → `http://127.0.0.1:9119`, mesma origem externa de `public_url`.
  4. Verificar: `curl -s <url>/api/status | jq '.auth_required, .auth_providers'` → `true`, `["basic"]`.
  (fonte: DASH § Public URL override)
- Tailscale Serve é exemplo documentado do mesmo formato (`https://<machine>.<tailnet>.ts.net` como `public_url`). Sem `public_url`, a URL de callback é reconstruída de `X-Forwarded-Host`/`-Proto`/`-Prefix`. Chat WS manda keepalive a cada 20 s para proxies com idle timeout (nginx, Caddy). **Config literal de nginx/Caddy: não documentada.** (fonte: DASH § Public URL override; DASH § Chat)
- **Bind direto em LAN/VPN + systemd** (literal):
  ```ini
  [Service]
  EnvironmentFile=%h/.hermes/.env
  ExecStart=/path/to/venv/bin/python -m hermes_cli.main dashboard \
      --host 0.0.0.0 --port 9119 --no-open
  Restart=always
  RestartSec=10
  RestartPreventExitStatus=78
  ```
  Exit 78 = recusa deliberada (host já servido por outro backend/porta): parar o outro ou usar `--isolated`. (fonte: DASH § Remote dashboard setup)
- **OAuth Nous** (indicado para internet): `hermes setup` → `hermes dashboard register` (grava `HERMES_DASHBOARD_OAUTH_CLIENT_ID`) → `hermes dashboard --host 0.0.0.0 --port 9119 --no-open`; host público: `--redirect-uri https://hermes.example.com/auth/callback` + `HERMES_DASHBOARD_PUBLIC_URL`. (fonte: DASH § Worked example: Nous Research)
- **OIDC self-hosted** (Authentik, Keycloak, Zitadel, Authelia…): cliente **público + PKCE S256** (sem secret), redirect `<public URL>/auth/callback`:
  ```yaml
  dashboard:
    oauth:
      provider: self-hosted
      self_hosted:
        issuer: https://auth.example.com/application/o/hermes/
        client_id: hermes-dashboard
  ```
  (fonte: DASH § Self-hosted OIDC provider)
- **Migração para o Webapp**: `hermes gateway migrate --backends --dry-run` (relatório), `--apply --dry-run` (plano), `--apply [--yes]`, `--restore [--yes]`, `--status [--json]`. Depois, o endereço serve o Webapp, não as páginas do dashboard; cada navegador reloga; loopback abre via `hermes webapp`. Exit: 0 ok, 2 inválido, 3 bloqueado, 4 revertido, 5 rollback incompleto, 6 manual (Nix, s6/containers, unit de sistema, Windows), 7 não confirmado, 8 plano mudou. (fonte: DASH § Moving a dashboard backend to the gateway; DASH § What changes in the browser)

### 2.4 Plugins: instalar / habilitar / desabilitar / atualizar
```bash
hermes plugins search <term>          # catálogo; também browse, info <name>
hermes plugins install <name>         # catálogo, no SHA revisado
hermes plugins install user/repo [--enable|--no-enable]   # Git; prompt "Enable 'name' now? [y/N]"
hermes plugins install owner/repo --ref <SHA 40-hex>      # pin imutável
hermes plugins enable <name> | disable <name>
hermes plugins list                   # enabled / disabled / not enabled
hermes plugins update <name> [--force]   # --force aceita só veredito "caution"
hermes plugins update [--yes]         # todos; --yes obrigatório sem terminal
hermes plugins remove <name>
hermes plugins capabilities [name] | config <name> | check-updates | auto-update [on|off]
hermes plugins validate <dir> | show <name>
```
(fonte: PLG § Managing plugins; PLG § Plugins are opt-in; PLG § Running plugins out of process; CAT § Installing from the catalog)
- Plugin pinado não é movido por `update`; usar `hermes plugins install <source> --force --ref <new-commit>`; edições em arquivos rastreados vão para `~/.hermes/plugins-backup/<name>-<sha>/`. (fonte: PLG § Plugins are opt-in)
- Repo privado: anônimo primeiro; depois `GITHUB_TOKEN`/`GH_TOKEN` do `.env`, login `gh`, `git credential fill`; SSH via ssh-agent. (fonte: PLG § Installing from a private repository)
- Na sessão: `/plugins`, `/plugins update`, `/plugins auto-update [on|off]`; dashboard: página Plugins (**Update all**, **Auto-update**). (fonte: PLG § Update checks and provenance)
- Packs: `hermes plugins pack show|install ./hermes-pack.yaml`, `pack export [--enabled-only]`; sem `--yes`, não instala sem TTY. (fonte: PLG § Plugin packs)
- Após instalar, reiniciar Hermes; plugin de dashboard novo: `curl http://127.0.0.1:9119/api/dashboard/plugins/rescan` (rotas de API só montam no startup). (fonte: PLG § Minimal working example; EXT § Plugin discovery & reload)

---

## 3. Parâmetros

### 3.1 API server
| Env / `gateway.api_server.*` | Default | Efeito |
|---|---|---|
| `API_SERVER_ENABLED` / `enabled` | `false` | Liga |
| `API_SERVER_PORT` / `port` | `8642` | Porta |
| `API_SERVER_HOST` / `host` | `127.0.0.1` | Bind |
| `API_SERVER_KEY` / `key` | *(obrigatório)* | Bearer |
| `API_SERVER_CORS_ORIGINS` / `cors_origins` | *(nenhum)* | Origens de navegador (vírgula) |
| `API_SERVER_MODEL_NAME` / `model_name` | profile (`hermes-agent`) | Nome em `/v1/models` |
| `max_concurrent_runs` | `10` (`0` = sem limite) | Excedido → HTTP 429 |
| `history_tool_output_max_chars` | `0` (verbatim) | Trunca tool outputs no histórico armazenado de `/v1/responses` (e o que o modelo revê) |
| `gateway.platforms.api_server.tool_progress_events` | `true` | Frames `hermes.tool.progress` (só Chat Completions) |
| `gateway.platforms.api_server.direct_model_requests` | off | Honra `model` sem `provider` |
| `gateway.platforms.api_server.model_routes` | — | Aliases estáticos de modelo |
| `display.interim_assistant_messages` | `true` | Comentário intermediário (`phase: "commentary"`, `message.interim`) |
| `agent.agent_cache.idle_ttl_secs` | 1 h | Libera provider de memória de sessão ociosa |
(fonte: API § Environment Variables; API § config.yaml; API § Concurrent-run cap; API § Stored history size; API § POST /v1/chat/completions; API § Per-request model selection; API § Long-term memory scoping)
- Headers de requisição: `Authorization: Bearer`, `X-Hermes-Session-Id`, `X-Hermes-Session-Key`, `Idempotency-Key`. Resposta: `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Idempotency-Replayed: true`, `Access-Control-Max-Age: 600`. (fonte: API § Security Headers; API § CORS; API § POST /v1/runs)

### 3.2 Endpoints do API server
| Método | Caminho | Finalidade |
|---|---|---|
| POST | `/v1/chat/completions` | Chat Completions (SSE com `stream`) |
| POST | `/v1/responses` | Responses stateful |
| GET/DELETE | `/v1/responses/{id}` | Ler/apagar resposta |
| GET | `/v1/models` | Alias do agente |
| GET | `/api/model/options` | Inventário provider/modelo/preço (`?refresh=1`) |
| GET | `/v1/capabilities` | Feature flags |
| GET | `/health`, `/v1/health` | Liveness pública |
| GET | `/health/detailed` | Readiness autenticada |
| POST | `/v1/runs` | Cria run |
| GET | `/v1/runs/{id}` | Status (`pending_controls`, `usage`, `runtime`) |
| GET | `/v1/runs/{id}/events` | SSE (`tool.started/completed`, `message.delta/interim`, `subagent.*`, `run.*`) |
| POST | `/v1/runs/{id}/stop` · `/approval` · `/clarify` · `/steer` · `/resolve-unknown` | Controles do run (`steer` só em `running`, senão `409 run_not_accepting_steer`) |
| GET/POST | `/api/jobs` | Listar/criar jobs (forma de `hermes cron`) |
| GET/PATCH/DELETE | `/api/jobs/{id}` | Ler/atualizar/remover |
| POST | `/api/jobs/{id}/pause` · `/resume` · `/run` | Controle de job |
| GET/POST | `/api/sessions` | Listar (`limit`, `offset`, `source`, `include_children`)/criar |
| GET/PATCH/DELETE | `/api/sessions/{id}` | Metadados/título-`end_reason`/apagar |
| GET | `/api/sessions/{id}/messages` | Histórico (`include_compacted`, `inline_images`) |
| POST | `/api/sessions/{id}/fork` · `/chat` · `/chat/stream` | Fork / turno síncrono / turno SSE |
| GET | `/v1/skills`, `/v1/toolsets` | Descoberta |
(fonte: API § Endpoints; API § Runs API; API § Jobs API; API § Sessions API; API § Skills and toolsets discovery; PI § OpenAI-Compatible API Server)
- Removidos: `/v1/browser-control/*`, `/v1/artifacts/*`, `browser.extension_control` → usar `browser.cdp_url` ou `/browser connect`. (fonte: API § Browser-extension control (removed))

### 3.3 Dashboard
| Flag / chave / env | Default | Efeito |
|---|---|---|
| `--port` | `9119` | Porta |
| `--host` | `127.0.0.1` | Não-loopback liga o gate |
| `--no-open` | — | Não abre navegador |
| `--insecure` | off | **No-op** (não desliga auth) |
| `--isolated` | off | Servidor por profile (não é isolamento) |
| `dashboard.sessions` | `gateway` | `legacy` = dashboard roda chats e não sobe gateway |
| `dashboard.public_url` / `HERMES_DASHBOARD_PUBLIC_URL` | reconstrói de `X-Forwarded-*` | Origem pública; Host/Origin exatos aceitos; liga gate |
| `dashboard.trusted_proxies` | loopback | IPs/CIDRs confiáveis; `*`, `0.0.0.0/0`, `::/0` rejeitados |
| `dashboard.basic_auth.{username,password_hash,password,secret,session_ttl_seconds}` / `HERMES_DASHBOARD_BASIC_AUTH_{USERNAME,PASSWORD_HASH,PASSWORD,SECRET,TTL_SECONDS}` | TTL 43200 s; secret aleatório por processo | Provider `basic`; env `PASSWORD` vence `password_hash` |
| `dashboard.oauth.client_id` / `HERMES_DASHBOARD_OAUTH_CLIENT_ID`; `dashboard.oauth.token_leeway` | leeway 60 | Provider `nous` (`agent:{id}`) |
| `dashboard.oauth.self_hosted.{issuer,client_id,scopes,id_token_leeway}` / `HERMES_DASHBOARD_OIDC_{ISSUER,CLIENT_ID,SCOPES}` | scopes `openid profile email` | Provider `self-hosted` |
| `HERMES_DASHBOARD_SESSION_TOKEN` (`file:<path>`); `dashboard.session_token_auth.enabled` | — | Provider `session-token` (header `X-Hermes-Session-Token` ou Bearer) |
| `HERMES_DASHBOARD_DRAIN_SECRET`; `dashboard.drain_auth` | — | Provider `drain` p/ `/api/gateway/drain` (≥256 bits) |
| `HERMES_DESKTOP_REMOTE_URL` + `HERMES_DESKTOP_REMOTE_TOKEN` | — | Desktop → backend remoto (ambos obrigatórios) |
(fonte: DASH § Options; DASH § Dashboard chats run in the gateway; DASH § Public URL override; DASH § Username/password provider; DASH § Default provider: Nous Research; DASH § Self-hosted OIDC provider; DASH § Deployment session-token provider; DASH § Non-interactive (bearer-token) auth; DASH § Environment-variable override)
- **TLS**: não terminado pelo dashboard nesta doc; flag `Secure` do cookie segue o esquema, honrando `X-Forwarded-Proto` só de loopback/`trusted_proxies`. Cookies: `hermes_session_at` (HttpOnly, SameSite=Lax), `hermes_session_pkce` (10 min). Token Nous: 15 min, sem refresh (v1). (fonte: DASH § Public URL override; DASH § OAuth flow; DASH § Cookies set)
- Login por senha: rate limit 10/min por IP → 429; `401 Invalid credentials` genérico; auditoria em `$HERMES_HOME/logs/dashboard-auth.log`. (fonte: DASH § Setting the password from the command line; DASH § Audit log)
- REST principal: `GET /api/status` (público: `auth_required`, `auth_providers`, `memory`, `disk`, `session_relay`, `peer_access`), `/api/config` (`PUT` faz deep-merge; `unset` para remover), `/api/env`, `/api/sessions[...]`, `/api/logs`, `/api/analytics/usage`, `/api/cron/jobs[...]`, `/api/skills`, `/api/tools/toolsets`, admin (`/api/mcp/servers`, `/api/messaging/platforms`, `/api/pairing/*`, `/api/webhooks`, `/api/credentials/pool`, `/api/memory`, `POST /api/gateway/start|stop|restart`, `/api/ops/*`, `/api/system/stats`), `/api/peer/<path>`, `/api/dashboard/plugins[/rescan]`. `?profile=<name>` escopa (desconhecido → 404). (fonte: DASH § REST API; DASH § Admin endpoints; DASH § Peer passes; EXT § Plugin discovery & reload)

### 3.4 Plugins
| Chave | Default | Efeito |
|---|---|---|
| `plugins.enabled` / `plugins.disabled` | — | Allow-list / deny-list (deny vence) |
| `plugins.clone_timeout_seconds` | `300` (máx. 3600) | Prazo de clone/fetch |
| `plugins.hook_callback_timeout` | `30` (`0` off; máx. 600) | `pre_tool_call` estourado bloqueia a tool |
| `plugins.load_timeout_seconds` | `10` (`0` off; máx. 600) | Import + `register()` |
| `plugins.scan_on_install` | on | Scan de segurança |
| `plugins.isolation` / `plugins.host.launcher` | `in_process` / `[]` | `host` = processo separado por profile |
| `plugins.auto_update_check_hours` | `24` (`0` off) | Checagem no gateway |
| `plugins.auto_apply` | off | Aplica updates seguros sozinho |
| `plugins.entries.<id>.granted_capabilities` | — | Grants (hash + timestamp) |
| `plugins.entries.<id>.allow_gateway_injection` | off | `ctx.inject_message` |
| `plugins.entries.<id>.mcp_allowlist` | sem acesso | Servidores MCP (sem `*`) |
| `security.approval.transport` / `transport_fallback` | — / `deny` | Transporte de aprovação (`builtin` = superfície normal) |
| `memory.provider`, `context.engine`, `image_gen.provider`, `computer_use.backend`, `delegation.backend` | — | Seleção de providers |
(fonte: PLG § Plugins are opt-in; PLG § Install-time security scanning; PLG § Running plugins out of process; PLG § Update checks and provenance; PLG § Plugin capabilities and consent; PLG § Injecting Messages; PLG § Calling MCP servers from plugins; PLG § Approval transports)
- Capabilities: `tools.override`, `llm.{provider,model,agent_id,profile,task}_override`, `gateway.platform_actions`, `llm.side_question`, `llm.session_fork`, `conversation.cards` (gates legados `allow_*` deprecados). (fonte: PLG § Plugin capabilities and consent)
- Bundled: `disk-cleanup`, `security-guidance` (`SECURITY_GUIDANCE_BLOCK=1`, `SECURITY_GUIDANCE_DISABLE=1`), `image_gen/{openai,openai-codex,xai}`, `hermes-achievements`, `kanban/dashboard`. Langfuse, google-meet, teams-pipeline foram para o catálogo (`hermes plugins install langfuse`). (fonte: BIP § Currently shipped; BIP § Langfuse (moved to the plugin catalog))
- Campos do catálogo relevantes p/ compatibilidade: `sha` (40-hex), `requires_hermes` (imposto), `platforms`, `tier`, `default`. Feed vivo `https://hermes-agent.nousresearch.com/docs/api/plugin-catalog.json`, cache em `~/.hermes/cache/` (6 h; offline até 24 h). (fonte: CAT § What's in an entry; CAT § Live refresh)

---

## 4. Armadilhas e avisos

- **Bind do API server**: default `127.0.0.1`; orientação para expor em LAN/container (ex. `API_SERVER_HOST=0.0.0.0`) **não documentada** aqui. A chave dá terminal. (fonte: API § Environment Variables; API § Authentication)
- **Chave ausente**: `API_SERVER_KEY` "obrigatória em todo deployment, inclusive loopback"; o efeito exato de omiti-la no profile default **não é documentado**; em multiplex, profile sem chave = fail closed. Desde julho/2026 a chave do default dá `401` em `/p/<profile>/`. (fonte: API § Authentication; API § Multi-profile routing)
- **CORS** desligado por padrão; só para navegador direto. (fonte: API § CORS)
- **`model` ignorado** em clientes genéricos (ex. `gpt-4o`) sem `direct_model_requests`/`provider`. (fonte: API § Per-request model selection)
- **Continuidade**: sem `X-Hermes-Session-Id`, sessão derivada do conteúdo; resultados de delegação em background só chegam com continuação baseada em histórico do servidor (header explícito, `/api/sessions/{id}/chat` ou Runs com histórico); senão a delegação roda síncrona. Continue mandando o mesmo id após compressão. Ids de sessões apagadas nunca são reutilizados. (fonte: API § Detached results and session history; API § Idempotency keys)
- **Aprovações via API — quem responde**: em Runs, o **cliente** responde com `POST /v1/runs/{id}/approval` (identidade exata; sem bulk; stale → 409); MCP `trust: untrusted` emite `approval.request` e espera em `waiting_for_approval`; recusa aparece como `preview` `BLOCKED: ...`. Conclusão em background nunca contorna confirmação humana pendente. **Não documentado**: tratamento de aprovações em `/v1/chat/completions` e `/v1/responses` e qual `approvals.mode` vale para `api_server`. (fonte: API § POST /v1/runs/{run_id}/approval; API § POST /v1/runs/{run_id}/clarify; API § GET /v1/runs/{run_id}/events; API § Detached results and session history)
- **Erro com HTTP 200 em stream**: conflito de idempotência chega no último chunk (`finish_reason: "error"`, `"admission_conflict"`) + `data: [DONE]`. `finish_reason: "cancelled"` = interrompido; `"length"` + `hermes.error_code: "iteration_budget_exhausted"` = resposta útil incompleta (`agent.max_turns`). (fonte: API § Idempotency keys; API § Conversation and terminal-result semantics)
- **SSE**: parsers próprios devem pular linhas `:`; clientes estritos que quebram com eventos nomeados → `tool_progress_events: false`. (fonte: API § POST /v1/chat/completions)
- **Concorrência**: 10 runs → `429 Too many concurrent runs (max N)`; cron segue seus próprios limites; drain/DB travado → `503 runtime_draining`/`storage_unavailable` + `Retry-After`. (fonte: API § Concurrent-run cap; API § POST /v1/runs)
- **Idempotência**: canônico = durável por profile+credencial; legado = cache 5 min só não-streaming; Runs = 24 h, payload diferente → `409 idempotency_key_conflict`; `unknown_execution` não autoriza reenviar com chave nova. (fonte: API § Idempotency keys; API § POST /v1/runs)
- **Uploads**: só imagens inline; arquivos → `400 unsupported_content_type`. (fonte: API § Limitations)
- **Restart**: run ativo → `interrupted`; dono canônico caiu no meio → `unknown` (bloqueia a sessão até `resolve-unknown`). (fonte: API § GET /v1/runs/{run_id})
- **Dashboard expõe segredos**: lê/escreve `.env`, roda comandos; username/password só em rede confiável/VPN; não expor com `--host 0.0.0.0` se houver plugins não confiáveis (rotas de plugin ficam atrás do gate, mas sessão autenticada as alcança). (fonte: DASH § System; DASH § Username/password provider; EXT § Backend API routes)
- **Fail-closed**: sem provider em bind não-loopback não sobe; `--insecure` ignorado; em Docker/s6/CI sem prompt. Gateway (que hospeda as mesmas rotas) sai com `78` (config) ou `1` (plugin de auth falhou). Credenciais só no serviço do dashboard não chegam ao gateway. (fonte: DASH § Fail-closed semantics; DASH § Configuration)
- **Heredoc com aspas** grava literalmente `$(openssl rand -base64 32)` como secret — conferir `grep BASIC_AUTH_SECRET ~/.hermes/.env`. (fonte: DASH § On the backend (the remote machine))
- **Iniciar o dashboard sobe o gateway** (conecta canais, roda cron). Restart de canal em instalação `--system` exige `sudo -n` sem senha. Manutenção em massa de sessões → `409` com gateway rodando. (fonte: DASH § Dashboard chats run in the gateway; DASH § Channels; DASH § Bulk maintenance while a gateway owns the store)
- **Plugins — versões/pins**: `--ref` só SHA de 40 hex; `requires_hermes` recusa Hermes antigo; plugin na `removed.yaml` não instala/habilita/carrega (`--allow-removed` para manter). Sem TTY, capabilities não são concedidas e dependências recusadas deixam o plugin desabilitado. YAML inválido em qualquer profile quebra preparação de dependências de **todos** (`could not parse plugin selection: <path>`). Código atualizado só vale em novas sessões. (fonte: PLG § Plugins are opt-in; PLG § Plugin capabilities and consent; PLG § Dependency preparation and preservation; CAT § Trust model; CAT § What's in an entry)
- **`isolation: host`** não suporta: adaptadores de plataforma, approval transports, model providers com `create_client`, backends de terminal, endpoints streaming/websocket de dashboard (501), monkeypatch, `ctx.post_message`, `ctx.register_cli_command`; host sem resposta em 60 s → 504. (fonte: PLG § Running plugins out of process; PLG § Posting a live message; PLG § A plugin with its own chat client)
- **Hooks em `~/.hermes/hooks/<name>/`** não são gated por `plugins.enabled` (confiança por posicionamento). (fonte: PLG § Plugins are opt-in)

---

## 5. Diagnóstico

| Sintoma | Causa | Correção | Verificação |
|---|---|---|---|
| Connection refused :8642 | API não habilitado, gateway parado, cliente remoto/container contra bind `127.0.0.1` | `API_SERVER_ENABLED=true` no `.env` do profile; `hermes gateway` | Log `API server listening on ...`; `curl .../health` (fonte: API § Quick Start; API § GET /health) |
| 401 | Bearer ausente/errado; chave do default em `/p/<profile>/` | Chave do profile roteado | `curl -H "Authorization: Bearer $K" .../v1/capabilities` (fonte: API § Authentication; API § Multi-profile routing) |
| 404 em run | Run de outro profile (nunca 403) | Usar profile criador | (fonte: API § Multi-profile routing) |
| 409 `permission_denied` | Sessão de outra superfície | Sessão própria da API ou WS do gateway | (fonte: API § POST /v1/runs) |
| 409 `admission_conflict` / `idempotency_key_conflict` | Chave reutilizada com payload diferente | Chave nova por operação | Último chunk do stream (fonte: API § Idempotency keys) |
| 429 / 503 | Cap de runs / drain ou DB travado | Backoff; respeitar `Retry-After` | (fonte: API § Concurrent-run cap; API § POST /v1/runs) |
| Cliente trava em streaming | Tool longa; parser não ignora `:`; cliente estrito com eventos nomeados | Ignorar comentários; `tool_progress_events: false`; Runs + polling | Keepalive a cada 10 s; buffer não consumido expira em 5 min (fonte: API § POST /v1/chat/completions; API § Detached results and session history) |
| HTTP 200 sem resposta útil | Erro/cancelamento no chunk final | Ler `finish_reason` | (fonte: API § Conversation and terminal-result semantics) |
| Run parado | Aprovação/clarify pendente | `pending_controls` → `/approval` ou `/clarify` | Evento `approval.request` (fonte: API § POST /v1/runs/{run_id}/approval) |
| Sessão bloqueada após restart | Run `unknown` | `POST /v1/runs/{id}/resolve-unknown` (`admission_id`, `execution_generation`) | Recibo `outcome: "interrupted"` (fonte: API § POST /v1/runs/{run_id}/resolve-unknown) |
| Tools não executam via API | Toolset não habilitado/configurado p/ `api_server`; backends de tool ausentes | Inspecionar `/v1/toolsets` (`enabled`, `configured`, `tools`) | (fonte: API § Skills and toolsets discovery; API § API Server). Como configurar o toolset de `api_server`: **não documentado** aqui |
| Modelo pedido ignorado | `model` sem `provider` | `direct_model_requests: true` ou `provider` | `runtime.route_source` em `GET /v1/runs/{id}` (fonte: API § Per-request model selection; API § GET /v1/runs/{run_id}) |
| Dashboard não sobe em 0.0.0.0 | Nenhum provider de auth | basic/OAuth/OIDC/session-token | Msg "Refusing to bind dashboard to 0.0.0.0…" (fonte: DASH § Configuration) |
| Exit 78 | Host já servido por outro backend, ou config | Parar o outro / `--isolated` / corrigir config | (fonte: DASH § Remote dashboard setup; DASH § Configuration) |
| Login falha / não autorizado | Credenciais ou env não carregada | Conferir `HERMES_DASHBOARD_BASIC_AUTH_*` | `curl -s http://<host>:9119/api/status \| jq '.auth_required, .auth_providers'` → `true`, `["basic"]` (fonte: DASH § Troubleshooting) |
| Deslogado a cada restart | `secret` vazio | `HERMES_DASHBOARD_BASIC_AUTH_SECRET` estável | (fonte: DASH § Troubleshooting) |
| Desktop "pronto" mas chat não funciona | `/api/status` é público; `/api/ws` exige auth e Host coerente | Bind não-loopback; mesmo host no URL | Close 4403 (guard Host/peer) / 4401 (ticket) (fonte: DASH § Connecting Hermes Desktop to a remote backend) |
| WS fecha 4513/4514 | Gateway inalcançável / socket sem close frame | Ver `session_relay` em `/api/status` | (fonte: DASH § Dashboard chats run in the gateway) |
| Dashboard em branco | **Não documentado** como sintoma; frontend é construído no 1º launch; deps danificadas | `hermes pm repair` + restart | (fonte: DASH § Prerequisites; DASH § Automatic Build on Update) |
| Página/proxy em outra origem sem WS | Só a própria origem loopback é confiável | Declarar origem em `dashboard.public_url` | (fonte: DASH § CORS) |
| Plugin não carrega | Fora de `plugins.enabled`, em `disabled`, project-local, load timeout 10 s, removido, `requires_hermes`, incompatível com `host` | `hermes plugins enable <name>` + restart | `hermes plugins list`, `/plugins`, aviso "load timed out after Ns", `hermes plugins show/validate` (fonte: PLG § Plugins are opt-in; PLG § Running plugins out of process; CAT § Trust model) |
| Install bloqueado | Scan `dangerous` (sem override) / `caution` | Revisar; `--force` só p/ caution | (fonte: PLG § Install-time security scanning) |
| Aba de plugin sumiu | `name` do manifest colide ou plugin não habilitado | Renomear em `dashboard/manifest.json`; `hermes plugins enable <dir>`; rescan | (fonte: EXT § Plugin discovery & reload) |
| ACP falha | Extra ausente, PATH, credenciais | `hermes acp --check`, `hermes doctor`, `hermes status`, `hermes model` | (fonte: ACP § Troubleshooting) |

---

## 6. Segurança

- **API server**: só bearer (`API_SERVER_KEY`), exigido até em loopback. Portador da chave tem **acesso total ao toolset, incluindo terminal** → execução remota de código com os privilégios do gateway; também gerencia jobs, lê/apaga/forka sessões, troca modelo/provider por requisição. Isolar pessoas com profile + porta + chave próprios. `/health` público; `/health/detailed` autenticado e sem segredos. Eventos de tool em Runs passam por redação forçada e truncamento (500 chars). (fonte: API § Authentication; API § Jobs API; API § Sessions API; API § Multi-User Setup with Profiles; API § GET /health/detailed; API § GET /v1/runs/{run_id}/events)
- **Dashboard**: loopback sem auth; não-loopback/`public_url` não-loopback = gate. Providers: `basic` (1 conta; só rede confiável/VPN), `nous` (1 conta Nous; adequado à internet), `self-hosted` OIDC (todas as contas que o IdP admitir — restrinja no IdP), `session-token` (tratar como senha), plugins. Todos agem como o dono (chats, memória, terminal). O dashboard lê/escreve `.env`, credential pool, canais, pairing, shell hooks (comandos arbitrários com consentimento). Proteções: DNS-rebinding (Host exato), guarda de peer-IP, CORS só da própria origem, `trusted_proxies` sem curingas, rate limit, auditoria redigida. (fonte: DASH § Authentication (gated mode); DASH § One owner per Hermes; DASH § System; DASH § Public URL override; DASH § CORS; DASH § Audit log)
- **Peer passes** (`/api/peer/...`): tokens curtos que permitem a outro agente chamar o API server via dashboard **sem** `API_SERVER_KEY`; `agents:message` já faz o agente executar tarefas (com terminal); `agents:control` libera aprovações, sessões, jobs, chat completions. (fonte: DASH § Peer passes)
- Profiles/`--isolated` **não** são fronteira: mesmo usuário de SO lê arquivos de outros profiles; separar pessoas por usuário de SO/container/VM. (fonte: DASH § Managing multiple profiles; DASH § One owner per Hermes)
- **ACP**: stdio local; aprovação decidida pelo host — Buzz auto-aprova (`allow_once`) mesmo com `approvals.mode: manual`; restringir via `platform_toolsets.acp` sem `terminal`/`code_execution` ou `agent.disabled_toolsets`. MCP do editor: credenciais só em memória; comandos rodam no host do gateway. (fonte: ACP § Keep Buzz agents owner-only; ACP § Editor-provided MCP servers)
- **Python**: in-process; travar com `enabled_toolsets`/`disabled_toolsets=["terminal"]`. (fonte: PY § Configuring Tools)
- **Plugins**: in-process, capabilities não são sandbox, catálogo é revisão pontual (não auditoria), plugins Desktop rodam com autoridade do app. `plugins.isolation: host` (fixável em `/etc/hermes/config.yaml`, managed scope) contém crashes e separa memória entre profiles; recomenda-se terminal em backend isolado (Docker, SSH). MCP para plugins e injeção no gateway são default-off por plugin; `gateway.platform_actions` = agir como o bot em qualquer chat. (fonte: PLG § Plugin capabilities and consent; PLG § Running plugins out of process; PLG § Calling MCP servers from plugins; PLG § Injecting Messages; PLG § Platform actions; CAT § Trust model)

---

## 7. Lacunas e contradições

1. **Chat Completions "Stateless"** (API § POST /v1/chat/completions) vs. sessão derivada do system prompt + 1ª mensagem que persiste após restart (API § Idempotency keys).
2. **Retenção de respostas**: "Max 100 stored responses (LRU eviction)" (API § Limitations) vs. "1,000 most recently settled identities per profile (10 per stored-response slot)" (API § Idempotency keys, nota).
3. **`API_SERVER_*` em config.yaml**: "env vars (not config.yaml keys)" (API § Multi-User Setup) vs. bloco `gateway.api_server:` "bridged" (API § config.yaml). Chaves aparecem sob três caminhos; `tool_progress_events`/`direct_model_requests`/`model_routes` só sob `gateway.platforms.api_server`.
4. **Troca de modelo**: PI § Model hot-swapping diz "include a `model` field"; API § Per-request model selection diz que `model` sem `provider` é ignorado salvo opt-in.
5. **Plugins de projeto**: BIP § How discovery works e EXT § Plugin discovery & reload dizem que carregam com `HERMES_ENABLE_PROJECT_PLUGINS`; PLG § Project-local plugins diz que o gateway nunca os carrega e a variável não tem efeito.
6. **Contagem de hooks**: "27 lifecycle events" (PLG § Available hooks) vs. 40 nomes na tabela.
7. **Bundled opt-in**: BIP diz que bundled "ship disabled"/"never auto-enabled"; PLG § What the allow-list does NOT gate diz que plataformas/backends bundled auto-carregam; `hermes-achievements` auto-registra sem enable (BIP § hermes-achievements).
8. **Dashboard deprecado** mas o mesmo arquivo segue com receitas de deploy; a referência completa do Webapp (`webapp.public_url` etc.) não está nestes arquivos.
9. **Exposição do API server** (bind não-loopback, reverse proxy, TLS, Docker): não documentada nestes arquivos. Config nginx/Caddy para o dashboard também não.
10. **Aprovações em `/v1/chat/completions` e `/v1/responses`** e política `approvals` da plataforma `api_server`: não documentadas.
11. **Chave de toolset para `api_server`** (análoga a `platform_toolsets.acp`): não documentada aqui.
12. **Status HTTP de `POST /v1/runs`**: PI diz 202; API mostra só o corpo (202 explícito apenas para replays).
13. **`/v1/capabilities`**: o exemplo JSON omite flags que o texto diz existir (`run_approval`, `session_*`, `session_key_header`, `run_unknown_resolution`, `tool_progress_events`).
14. Sem detalhes: corpo de `POST /api/jobs` ("same shape as `hermes cron`"), `POST /api/cron/fire`, `/api/gateway/drain`; efeito de iniciar sem `API_SERVER_KEY` no profile default.
15. **Langflow**: nenhuma menção.
16. PY: `max_iterations` default 500 sem relação explicada com `agent.max_turns`.
17. **MCPC (skim)**: conecta o Hermes local ao MCP da Nous Portal para gerenciar Hermes Cloud (`hermes mcp add --url https://portal.nousresearch.com/mcp --auth oauth hermes-cloud`; tokens em `~/.hermes/mcp-tokens/`; tools `agents`/`agent`: listar, status, custo, start/stop/restart, create, destroy, update_env/update_image). Relevante só para Hermes Cloud. (fonte: MCPC § What you can do with it; MCPC § Step 1: add the server)
