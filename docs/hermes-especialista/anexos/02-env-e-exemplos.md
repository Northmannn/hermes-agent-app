# 02 — Variáveis de ambiente e arquivos de exemplo (`.env.example`, `cli-config.yaml.example`)

Escopo: `.env.example`, `cli-config.yaml.example`, `website/docs/reference/environment-variables.md`, `website/docs/user-guide/remote-config.md`, `website/docs/user-guide/managed-scope.md`, `website/docs/developer-guide/config-backend.md` (repo `NousResearch/hermes-agent`, commit a58c96e). Tudo lido até o fim. Abreviações de fonte usadas abaixo:
- `ENVEX` = `.env.example`
- `CLIEX` = `cli-config.yaml.example`
- `ENVDOC` = `website/docs/reference/environment-variables.md`
- `RCDOC` = `website/docs/user-guide/remote-config.md`
- `MSDOC` = `website/docs/user-guide/managed-scope.md`
- `CBDOC` = `website/docs/developer-guide/config-backend.md`

---

## 1. Modelo mental

### 1.1 `.env` vs `config.yaml`
- Hermes lê variáveis do ambiente do processo e, para segredos do usuário, de `~/.hermes/.env`. Regra: **API keys, bot tokens, OAuth secrets e credenciais vão em `.env`**; comportamento não-secreto vai em `config.yaml` quando existe chave equivalente. Algumas variáveis documentadas são "process-only overrides" ou "internal bridge variables" e **não devem** ser gravadas no `.env` só por estarem documentadas. (fonte: ENVDOC § Environment Variables Reference)
- `CLIEX` (cabeçalho): copiar trechos para `~/.hermes/config.yaml` ou usar `hermes config set <section.key> <value>`; "only documented secret environment variables in .env take precedence over their corresponding settings". (fonte: CLIEX § cabeçalho)
- `hermes config set` com nome `UPPER_SNAKE` grava em `.env` (nunca em `config.yaml`); nomes pontuados (`a.b`) vão para `config.yaml`. Nomes na denylist do writer (`HERMES_HOME`, `HERMES_YOLO_MODE`, `PATH`, …) são recusados. (fonte: ENVDOC § Provider Routing (config.yaml only), tip)
- O `.env` do painel/dashboard é "reservado para API keys e segredos"; `client_id` OAuth etc. devem ir em `config.yaml` em deploys on-prem. (fonte: CLIEX § Web Dashboard)
- `ENVEX` aponta para `config.yaml` como dono de: `model.default` (`LLM_MODEL` não é mais lido), `terminal.backend`, `terminal.cwd`, `compression.*`, `browser.*`. (fonte: ENVEX § LLM PROVIDER (OpenRouter), § TERMINAL TOOL CONFIGURATION, § BROWSER TOOL CONFIGURATION, § CONTEXT COMPRESSION)

### 1.2 Onde ficam os arquivos
| Item | Caminho | Fonte |
|---|---|---|
| Home padrão | `~/.hermes` (POSIX), `%LOCALAPPDATA%\hermes` (Windows); imagem Docker oficial usa `/opt/data`; selecionável por `HERMES_HOME` (`~`/`$VAR` expandidos) | ENVDOC § LLM Providers (`HERMES_HOME`) |
| Segredos do usuário | `~/.hermes/.env` | ENVDOC § Environment Variables Reference |
| Config do usuário | `~/.hermes/config.yaml` (por perfil: `<home>/config.yaml`) | CBDOC § Helpers; ENVEX § LLM PROVIDER (OpenRouter) |
| Managed scope | `/etc/hermes/config.yaml`, `/etc/hermes/.env` (relocável via `HERMES_MANAGED_DIR`) | MSDOC § Where it lives |
| Logs de sessão | `logs/session_YYYYMMDD_HHMMSS_UUID.json` (sempre ligado) | ENVEX § SESSION LOGGING; CLIEX § Session Logging |
| Spill de tool results | `$HERMES_HOME/cache/spillover` | CLIEX § Tool-result budget |
| Sandboxes | `TERMINAL_SANDBOX_DIR` default `~/.hermes/sandboxes/` | ENVDOC § Container Resources |
| Consentimento de hooks | `~/.hermes/shell-hooks-allowlist.json` | CLIEX § Shell-script hooks |
| Telemetria local | `$HERMES_HOME/telemetry/shared_metrics` | CLIEX § Telemetry |
| state.db | `~/.hermes/state.db` | CLIEX § Session Storage Retention |
| Log de tool calls (`display.tool_progress: log`) | `~/.hermes/logs/tool_calls.log` (gateway only) | CLIEX § Display |
| Watchdog de startup | `logs/gateway-startup-watchdog.log` | ENVDOC § Agent Behavior (`HERMES_STARTUP_WATCHDOG`) |
| Bridge token WhatsApp | `platforms/whatsapp/session/.bridge-token` | ENVDOC § Messaging (`HERMES_WHATSAPP_BRIDGE_TOKEN`) |

### 1.3 Precedência (quem vence)
Não há uma regra única; depende do tipo de chave. Regras documentadas:
1. **Regra geral declarada:** "an environment variable overrides config.yaml" (citada como a regra usual que o managed scope inverte). (fonte: MSDOC § Precedence, nota)
2. **Platform YAML bridge** (mention gating, reactions, allowlists e outras chaves de plataforma copiadas para o ambiente): uma chave explícita em `config.yaml` **substitui** valor herdado do ambiente do processo (launcher, service manager, shell pai); mas valor em `.env` do usuário, no `.env` gerenciado ou em secret source **ainda vence** `config.yaml`. Variáveis lidas diretamente pelo adapter fora do bridge (ex.: `WHATSAPP_REPLY_PREFIX`) continuam preferindo o ambiente. O bridge registra o que escreveu em `HERMES_BRIDGED_<NAME>` (SHA-256 do valor, removido de todo subprocesso do agente). Remoção de chave do YAML retrai o valor bridged após load completo bem-sucedido; loads falhos não limpam. (fonte: ENVDOC § Environment Variables Reference)
3. **Managed scope** (`/etc/hermes`): para as chaves que pina, vence `~/.hermes/config.yaml`, `~/.hermes/.env` **e o shell**. Ordem: tier 1 managed > tier 2 usuário > tier 3 defaults (YAML) / ambiente pré-existente do shell (.env). Merge leaf-level. (fonte: MSDOC § Precedence)
4. **Timeouts unificados (`timeouts:`)**: `timeouts:` em config > env legado `HERMES_*` > default. `providers.<id>.request_timeout_seconds` vence `HERMES_API_TIMEOUT`; `stale_timeout_seconds` vence `HERMES_API_CALL_STALE_TIMEOUT`. (fonte: CLIEX § Unified Timeouts; § Named provider overrides) — **inverso da regra geral**.
5. Casos "env vence config" explícitos: `GATEWAY_ALLOW_ALL_USERS` > `gateway.allow_all_users`; `DISCORD_ALLOWED_CHANNELS` > `discord.allowed_channels`; `HERMES_GATEWAY_PLATFORM_CONNECT_TIMEOUT` > `gateway.platform_connect_timeout`; `HERMES_FILE_MUTATION_VERIFIER` > `display.file_mutation_verifier`; `HERMES_VERIFY_ON_STOP` > `agent.verify_on_stop`; `HERMES_OPENROUTER_CACHE*` > `openrouter.response_cache*`; `HERMES_DASHBOARD_*` > `dashboard.*` (env só vence se não-vazio); `TEAMS_*` de entrega > `platforms.teams.extra`; `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` vence `password_hash` do config; `MALLOC_ARENA_MAX` explícito vence `runtime.malloc_arena_max`. (fonte: ENVDOC § Messaging, § Advanced Messaging Tuning, § Web Dashboard & Hermes Desktop, § Teams Meeting Summary Delivery; CLIEX § Agent Behavior, § Web Dashboard, § Runtime Limits)
6. `HERMES_INFERENCE_MODEL` (ou `-m/--model`) tem prioridade sobre `config.yaml` na sessão. (fonte: ENVDOC § Agent Behavior)
7. Credencial por provider: `--api-key` explícito > `key_cmd` > `api_key` inline / `key_env`. (fonte: CLIEX § Command-minted credentials)
8. Secret sources (`secrets:`): fontes "mapped" vencem "bulk"; dentro do mesmo tipo, a primeira a reivindicar vence (as seguintes geram warning); `override_existing` deixa a fonte vencer `.env`/shell, mas nunca outra fonte. (fonte: CLIEX § External secret sources)

### 1.4 Remote config
- Substitui `config.yaml` pelo "config plane": documento por instância+perfil, em camadas global → tenant → group → owner → agent → perfil (último). Admins podem travar chaves em nível superior. Destinado a frota (ex.: Hermes Cloud); **máquina única com um usuário deve manter `config.yaml`**. (fonte: RCDOC § Remote Config)
- Seleção só por env (`HERMES_CONFIG_BACKEND=remote`), nunca por `config.yaml`. Backend escolhido uma vez por processo. (fonte: RCDOC § Turning it on; CBDOC § Config Backend Seam)
- Startup "fails closed": sem plane após ~30 s de retries → processo sai com erro; sem cache local; polling a cada 5 min; escrita só na camada do perfil; chaves travadas são recusadas; chaves secretas só aceitam referência `${VAR}`; migrações de schema só em memória; chaves desconhecidas ignoradas com warning. (fonte: RCDOC § What changes)
- `/etc/hermes/config.yaml` é **ignorado** em modo remoto; `/etc/hermes/.env` ainda vale. (fonte: RCDOC § Managed scope; CBDOC § Helpers)

### 1.5 Managed scope
- Baseline de config/segredos pinada por admin, não sobrescrevível por usuário não-root, por chave. Diferente de install travado por package manager (que bloqueia toda mutação). Arquivos opcionais; ausência = sem managed scope. Enforcement = **apenas permissões de filesystem** (dir `0755`, arquivos `0644`, dono `root`). Mudanças valem no próximo start; arquivo malformado é logado e ignorado (não bloqueia startup). (fonte: MSDOC § Managed Scope, § Where it lives, § Setting up a managed scope)

---

## 2. Procedimentos

### 2.1 Configurar segredos/keys corretamente
1. Copiar `ENVEX` para `.env` ("Copy this file to .env and fill in your API keys") — o local em runtime é `~/.hermes/.env` (ou `$HERMES_HOME/.env`). (fonte: ENVEX cabeçalho; ENVDOC § Environment Variables Reference)
2. Preferir `hermes config set NOME_UPPER valor` — grava em `.env`, mesmo arquivo dos fluxos de setup. (fonte: ENVDOC § Provider Routing, tip)
3. Escolher modelo/backend com `hermes model` / `hermes setup` / `hermes config set terminal.backend docker`, não via env. (fonte: ENVEX § LLM PROVIDER (OpenRouter), § TERMINAL TOOL CONFIGURATION)
4. Em `config.yaml`, referenciar segredos por `${VAR}` (ex.: `api_key: ${MY_GATEWAY_KEY}`, `CF-Access-Client-Secret: "${CF_ACCESS_SECRET}"`) ou `key_env: "MY_PROXY_API_KEY"`, em vez de literal. (fonte: CLIEX § Model Configuration)
5. Remote config: `hermes config set model.api_key '${OPENROUTER_API_KEY}'` — literal é recusado. (fonte: RCDOC § What changes)
6. Token de curta duração: `providers.<nome>.key_cmd: "<cli> print-token"`; stdout só com o token (bruto ou JSON com `access_token`, `expires_in` honrado); executado por request com cache. (fonte: CLIEX § Command-minted credentials)
7. Cofre externo: bloco `secrets:` (`bitwarden` com `BWS_ACCESS_TOKEN`; `onepassword` com `env:` → `op://...` e `OP_SERVICE_ACCOUNT_TOKEN`; `command` imprimindo `KEY=VALUE`, POSIX-only, timeout `helper_timeout_seconds: 3`, cap 1 MiB, stderr descartado). Só o token bootstrap fica no `.env`. Falhas nunca bloqueiam startup (warning e segue com o `.env`). `secrets.command` roda **uma vez por processo** — não renova token expirado. (fonte: CLIEX § External secret sources)
8. Telegram webhook: definir `TELEGRAM_WEBHOOK_URL` **e** `TELEGRAM_WEBHOOK_SECRET` (gerar `openssl rand -hex 32`). (fonte: ENVDOC § Messaging)
9. API server: `API_SERVER_ENABLED=true` + `API_SERVER_KEY` (obrigatório inclusive em loopback). (fonte: ENVDOC § Messaging)
10. Discord: caminho fácil `hermes gateway setup` → Discord (valida token, avisa se Message Content Intent está off, imprime convite, allowlista o dono). Ativar "Message Content Intent" no portal ou o Discord recusa a conexão. (fonte: ENVEX § DISCORD INTEGRATION)
11. WhatsApp (Baileys embutido): `hermes whatsapp` para parear; `WHATSAPP_ENABLED`, `WHATSAPP_ALLOWED_USERS` (DDI sem `+`). (fonte: ENVEX § TELEGRAM INTEGRATION (bloco WhatsApp); ENVDOC § Messaging)
12. Email (Gmail): habilitar 2FA e criar App Password; preencher `EMAIL_*`. Também `EMAIL_AUTHSERV_ID` (obrigatório salvo `EMAIL_TRUST_FROM_HEADER=true`) — ausente no `ENVEX`. (fonte: ENVEX § TELEGRAM INTEGRATION (bloco Email); ENVDOC § Messaging)
13. Google Chat: projeto GCP com Chat API + Pub/Sub; Service Account com `roles/pubsub.subscriber` **na subscription** (não project-wide); configurar tópico; opcional `/setup-files` por usuário. (fonte: ENVEX § GOOGLE CHAT INTEGRATION)
14. Modal: sem variável — `pip install modal && modal setup`. Qwen OAuth: credenciais de `~/.qwen/oauth_creds.json` (`qwen auth qwen-oauth`). (fonte: ENVEX § MODAL CLOUD BACKEND, § LLM PROVIDER (Qwen OAuth))
15. Dashboard basic auth: preferir `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD_HASH` (scrypt; `python -c "from plugins.dashboard_auth.basic import hash_password; print(hash_password('PW'))"`) e fixar `HERMES_DASHBOARD_BASIC_AUTH_SECRET` (32+ bytes) para sessões sobreviverem a restart. OAuth Nous: `hermes dashboard register`. (fonte: ENVDOC § Web Dashboard & Hermes Desktop)

### 2.2 Ligar remote config (frota)
Definir no ambiente, `~/.hermes/.env` ou `/etc/hermes/.env` (este vence os outros dois): `HERMES_CONFIG_BACKEND=remote`, `HERMES_CONFIG_INSTANCE_ID` (obrigatório), `HERMES_CONFIG_REMOTE_URL` (default `https://config-config.nousresearch.com`; só `https://`, `http://` só loopback, sem userinfo). Autenticação: Cloud = token Nous em `auth.json`; on-prem = `GATEWAY_RELAY_IDP_TOKEN_URL`, `GATEWAY_RELAY_IDP_CLIENT_ID`, `GATEWAY_RELAY_IDP_CLIENT_SECRET`, opcional `GATEWAY_RELAY_IDP_SCOPE` no `.env`. Em multi-perfil on-prem, colocar `GATEWAY_RELAY_IDP_*` em `/etc/hermes/.env` ou no `.env` de cada perfil (credencial não é herdada). (fonte: RCDOC § Turning it on; ENVDOC § LLM Providers)

### 2.3 Montar managed scope (admin)
```bash
sudo mkdir -p /etc/hermes
sudo tee /etc/hermes/config.yaml >/dev/null <<'YAML'
model:
  provider: nous
security:
  redact_secrets: true
YAML
sudo tee /etc/hermes/.env >/dev/null <<'ENV'
OPENAI_API_BASE=https://inference.example.com/v1
ENV
sudo chmod 0755 /etc/hermes
sudo chmod 0644 /etc/hermes/config.yaml /etc/hermes/.env
```
Verificar com `hermes config` (cabeçalho com fonte gerenciada + chaves pinadas) e `hermes doctor` (dir resolvido + contagem). `HERMES_MANAGED_DIR` deve ir no ambiente de lançamento (unit `Environment=`, imagem de container), **nunca** em `.env`/secret source/`config.yaml` (ignorado com warning). NixOS: `services.hermes-agent.environment` é escrito em `$HERMES_HOME/.env` → usar `systemd.services.hermes-agent.environment` (e `hermes-backend`). (fonte: MSDOC § Setting up a managed scope, § Seeing what's managed, § Relocating the directory)

---

## 3. Parâmetros

Convenção: "—" = default não documentado nas fontes.

### 3.1 Provedores LLM (nuvem)
Formato `KEY` / `BASE_URL` → default do base URL (ENVDOC). (fonte: ENVDOC § LLM Providers, salvo indicação)
- **OpenRouter**: `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL`; `HERMES_OPENROUTER_CACHE` / `HERMES_OPENROUTER_CACHE_TTL` (1–86400) sobrepõem `openrouter.response_cache` (`true`) / `response_cache_ttl` (`300`) (CLIEX § OpenRouter Response Caching). `OPENAI_API_KEY` só conta como OpenRouter se começar com `sk-or-`.
- **OpenAI / endpoint compatível**: `OPENAI_API_KEY`, `OPENAI_BASE_URL` (vLLM, SGLang); com base URL a key só vai à origem exata (scheme+host+port). `HERMES_CODEX_BASE_URL` (proxy p/ `openai-codex`).
- **Anthropic**: `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL`, `ANTHROPIC_TOKEN`, `CLAUDE_CODE_OAUTH_TOKEN`. OAuth exige Claude Max + créditos extras; não funciona no Pro (§ Provider Auth (OAuth)).
- **Google**: `GOOGLE_API_KEY` (= `GEMINI_API_KEY`), `GEMINI_BASE_URL`; Vertex `VERTEX_CREDENTIALS_PATH` (fallback `GOOGLE_APPLICATION_CREDENTIALS`, depois ADC; projeto/região em `vertex:`).
- **Nous**: `NOUS_BASE_URL`, `NOUS_INFERENCE_BASE_URL`, `HERMES_PORTAL_BASE_URL`, `HERMES_NOUS_MIN_KEY_TTL_SECONDS` (`1800`), `HERMES_NOUS_TIMEOUT_SECONDS` (dev/testing).
- **Azure**: `AZURE_FOUNDRY_API_KEY` (dispensável com `model.auth_mode: entra_id`), `AZURE_FOUNDRY_BASE_URL`, `AZURE_ANTHROPIC_KEY`, `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `AZURE_CLIENT_CERTIFICATE_PATH`, `AZURE_FEDERATED_TOKEN_FILE`, `AZURE_AUTHORITY_HOST`, `IDENTITY_ENDPOINT`/`MSI_ENDPOINT`.
- **AWS Bedrock**: `AWS_REGION`, `AWS_PROFILE`, `BEDROCK_BASE_URL` (`https://bedrock-runtime.us-east-1.amazonaws.com`; preferir `AWS_REGION`).
- **Demais (KEY / BASE_URL → default)**: `FIREWORKS_API_KEY` (endpoint via `model.base_url`); `AI_GATEWAY_*` → `https://ai-gateway.vercel.sh/v1`; `GLM_API_KEY` (= `ZAI_API_KEY`, `Z_AI_API_KEY`) / `GLM_BASE_URL` → `https://api.z.ai/api/paas/v4`; `KIMI_API_KEY`, `KIMI_CODING_API_KEY`, `KIMI_CN_API_KEY` / `KIMI_BASE_URL` → `https://api.moonshot.ai/v1` (ver §7); `ARCEEAI_API_KEY` / `ARCEE_BASE_URL` → `https://api.arcee.ai/api/v1`; `GMI_*` → `https://api.gmi-serving.com/v1`; `ACTUAL_API_KEY` / `ACTUAL_BASE_URL` (legado; YAML vence) → `https://api.actual.inc/v1`; `MINIMAX_API_KEY`, `MINIMAX_CN_API_KEY` / `MINIMAX_BASE_URL` → `https://api.minimax.io/anthropic`, `MINIMAX_CN_BASE_URL` → `https://api.minimaxi.com/anthropic` (não usados por `minimax-oauth`); `KILOCODE_*` → `https://api.kilo.ai/api/gateway`; `XIAOMI_*` → `https://api.xiaomimimo.com/v1`; `UPSTAGE_*` → `https://api.upstage.ai/v1`; `TOKENHUB_*` → `https://tokenhub.tencentmaas.com/v1`; `TOKENPLAN_*` → `https://api.lkeap.cloud.tencent.com/plan/anthropic`; `HF_TOKEN` / `HF_BASE_URL` → `https://router.huggingface.co/v1`; `DASHSCOPE_API_KEY` / `DASHSCOPE_BASE_URL` → `https://dashscope-intl.aliyuncs.com/compatible-mode/v1`, `DASHSCOPE_CN_BASE_URL`; `ALIBABA_CODING_PLAN_{,CN_}{API_KEY,BASE_URL}`, `ALIBABA_TOKEN_PLAN_{,CN_}{API_KEY,BASE_URL}` (chave CN checada antes da compartilhada); `DEEPSEEK_*`; `DEEPINFRA_*`; `NOVITA_*` → `https://api.novita.ai/openai/v1`; `RAMP_ROUTER_API_KEY` (alias `ROUTER_API_KEY`) → `https://api.router.com/v1`; `NEBIUS_API_KEY` (alias `NEBIUS_TOKEN_FACTORY_API_KEY`) → `https://api.tokenfactory.nebius.com/v1`; `NVIDIA_*` → `https://integrate.api.nvidia.com/v1` (NIM local `http://localhost:8000/v1`); `STEPFUN_*` → `https://api.stepfun.com/v1`; `OLLAMA_API_KEY` / `OLLAMA_BASE_URL` (Ollama **Cloud**) → `https://ollama.com/v1`; `XAI_*` → `https://api.x.ai/v1`; `MISTRAL_API_KEY` (Voxtral); `HERMES_QWEN_BASE_URL` → `https://portal.qwen.ai/v1`; `OPENCODE_ZEN_*`, `OPENCODE_GO_*` (ENVEX: `https://opencode.ai/zen/v1`, `https://opencode.ai/zen/go/v1`).
- **Override de modelo**: `HERMES_MODEL` (nível processo, cron); `HERMES_INFERENCE_MODEL` (vence `config.yaml` na sessão) (§ Agent Behavior, § Interface).

### 3.2 Modelos locais / endpoints próprios
| Var / chave | Default / nota | Fonte |
|---|---|---|
| `LM_API_KEY` / `LM_BASE_URL` | LM Studio, `http://localhost:1234/v1` (CLIEX: `http://127.0.0.1:1234/v1`); provider `lmstudio` | ENVDOC § LLM Providers; CLIEX § Model Configuration |
| `model.provider: "custom"` + `base_url` | Ollama/vLLM/llama.cpp (aliases `ollama`, `vllm`, `llamacpp` → `custom`) | CLIEX § Model Configuration |
| `model.ollama_num_ctx` | Ollama default seria 2048; Hermes auto-detecta e envia | idem |
| `model.streaming` | default `true`; `false` = escape p/ vLLM com tool-call quebrado | idem |
| `HERMES_LOCAL_STREAM_STALE_TIMEOUT` | `900` (Ollama, oMLX, llama-cpp); também `agent.local_stream_stale_timeout` | ENVDOC § Agent Behavior |
| `HERMES_LOCAL_STT_COMMAND`, `HERMES_LOCAL_STT_LANGUAGE` | template com `{input_path}`, `{output_dir}`, `{language}`, `{model}` | ENVDOC § LLM Providers |

### 3.3 Auxiliares / ferramentas (tool API keys)
| Var | Default / nota | Fonte |
|---|---|---|
| `EXA_API_KEY`, `PARALLEL_API_KEY`, `FIRECRAWL_API_KEY`, `FIRECRAWL_API_URL` (self-host), `FIRECRAWL_BROWSER_TTL` (`300`), `TAVILY_API_KEY` (opcional, keyless funciona), `TAVILY_BASE_URL`, `PERPLEXITY_API_KEY`, `PERPLEXITY_BASE_URL` (`https://api.perplexity.ai`), `SEARXNG_URL` (self-host, sem key), `BRAVE_SEARCH_API_KEY` | busca web | ENVDOC § Tool APIs |
| `BROWSERBASE_API_KEY`, `BROWSERBASE_PROJECT_ID`, `BROWSER_USE_API_KEY`, `BROWSER_CDP_URL` (= `browser.cdp_url`), `BROWSER_INACTIVITY_TIMEOUT` | browser cloud; local Chromium é default | ENVDOC § Tool APIs; ENVEX § BROWSER TOOL CONFIGURATION |
| `BROWSERBASE_PROXIES=true`, `BROWSERBASE_ADVANCED_STEALTH=false`, `BROWSER_SESSION_TIMEOUT=300`, `BROWSER_INACTIVITY_TIMEOUT=120` | **descomentados** no ENVEX; os três primeiros não aparecem no ENVDOC | ENVEX § BROWSER TOOL CONFIGURATION |
| `CAMOFOX_*` (`CAMOFOX_URL`, `CAMOFOX_USER_ID`, `CAMOFOX_SESSION_KEY`, `CAMOFOX_ADOPT_EXISTING_TAB`) | só plugin `camofox` | ENVDOC; ENVEX |
| `FAL_KEY`, `KREA_API_KEY` | imagem | ENVDOC § Tool APIs |
| `VOICE_TOOLS_OPENAI_KEY` | key OpenAI preferida p/ STT/TTS (separada do OpenRouter) | ENVDOC § LLM Providers; ENVEX § VOICE TRANSCRIPTION |
| `GROQ_API_KEY`, `GROQ_BASE_URL`, `STT_GROQ_MODEL` (`whisper-large-v3-turbo`), `STT_OPENAI_MODEL` (`whisper-1`), `STT_OPENAI_BASE_URL`, `ELEVENLABS_API_KEY`; ENVEX também: `STT_ELEVENLABS_MODEL=scribe_v2`, `ELEVENLABS_STT_BASE_URL` | STT; prioridade `local > groq > openai > mistral > xai > elevenlabs` | ENVDOC; ENVEX § STT PROVIDER SELECTION |
| `PORCUPINE_ACCESS_KEY` | wake word Porcupine | ENVDOC § Tool APIs |
| `GITHUB_TOKEN` / `GH_TOKEN` | Skills Hub, update check; ENVEX também `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY_PATH`, `GITHUB_APP_INSTALLATION_ID` | ENVDOC; ENVEX § SKILLS HUB |
| Memória: `HONCHO_API_KEY`, `HONCHO_BASE_URL`, `HINDSIGHT_API_KEY`, `HINDSIGHT_API_URL`, `HINDSIGHT_TIMEOUT` (`60`), `MEM0_API_KEY`, `MEM0_MODE` (`platform`/`oss`), `MEM0_HOST`, `MEM0_USER_ID`, `MEM0_AGENT_ID`, `RETAINDB_API_KEY`, `RETAINDB_BASE_URL`, `OPENVIKING_API_KEY`, `OPENVIKING_ENDPOINT` (`http://127.0.0.1:1933`), `BRV_API_KEY`, `SUPERMEMORY_API_KEY` | — | ENVDOC § Tool APIs |
| Skills: `NOTION_API_KEY`, `LINEAR_API_KEY`, `TENOR_API_KEY`; ENVEX: `HYPERLIQUID_API_URL`, `HYPERLIQUID_USER_ADDRESS`, `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET` | — | ENVDOC § Skill API Keys; ENVEX |
| Langfuse (plugin): `HERMES_LANGFUSE_PUBLIC_KEY`, `_SECRET_KEY` (obrigatórias), `_BASE_URL` (`https://cloud.langfuse.com`), `_ENV`, `_RELEASE`, `_SAMPLE_RATE` (`1.0`), `_MAX_CHARS` (`12000`), `_MAX_DEPTH` (`4`), `_CAPTURE` (`sanitized`), `_DEBUG`; fallback `LANGFUSE_*` | requer `hermes plugins install langfuse` | ENVDOC § Langfuse Observability |
| Tool Gateway: `TOOL_GATEWAY_DOMAIN` (`nousresearch.com`), `TOOL_GATEWAY_SCHEME` (`https`), `TOOL_GATEWAY_USER_TOKEN`, `FIRECRAWL_GATEWAY_URL` | auto via `hermes model`/`hermes tools` | ENVDOC § Nous Tool Gateway |
| `AUXILIARY_VISION_PROVIDER`/`_MODEL`/`_BASE_URL`/`_API_KEY` | `AUXILIARY_WEB_EXTRACT_*` obsoletos | ENVDOC § Auxiliary Task Overrides |
| `HERMES_VISION_DOWNLOAD_TIMEOUT` (`30`), `HERMES_VISION_MAX_CONCURRENCY` (núcleos CPU) | — | ENVDOC § Advanced Messaging Tuning |

### 3.4 Backends de terminal
| Var | Default / efeito | Fonte |
|---|---|---|
| `TERMINAL_ENV` | `local`, `docker`, `ssh`, `modal`, `daytona`, `vercel_sandbox`, plugin (`singularity`, `sprites`); normalmente via `terminal.backend` | ENVDOC § Terminal Backend; ENVEX |
| `HERMES_DOCKER_BINARY` | auto-descobre `docker`/`podman` no `PATH` | ENVDOC § Terminal Backend |
| `TERMINAL_DOCKER_IMAGE` | ENVDOC `nousresearch/hermes-sandbox:desktop` (ENVEX comentado: `nikolaik/python-nodejs:python3.11-nodejs20`) | ENVDOC; ENVEX |
| `TERMINAL_DOCKER_FORWARD_ENV` (JSON array), `TERMINAL_DOCKER_VOLUMES` (`host:container`, vírgula), `TERMINAL_DOCKER_ENV` (JSON obj), `TERMINAL_DOCKER_EXTRA_ARGS` (JSON array), `TERMINAL_DOCKER_MOUNT_CWD_TO_WORKSPACE` (`false`) | vars declaradas por skills são encaminhadas automaticamente | ENVDOC § Terminal Backend |
| `TERMINAL_SINGULARITY_IMAGE`, `TERMINAL_MODAL_IMAGE`, `TERMINAL_DAYTONA_IMAGE`, `TERMINAL_VERCEL_RUNTIME` (`node24`, `node22`, `python3.13`) | — | idem |
| `TERMINAL_TIMEOUT` | ENVEX `60` descomentado; CLIEX `terminal.timeout: 180` | ENVEX; CLIEX |
| `TERMINAL_LIFETIME_SECONDS` | `300` (ENVEX e CLIEX) | idem |
| `TERMINAL_CWD` | **deprecated**; usar `terminal.cwd` | ENVDOC § Terminal Backend |
| `SUDO_PASSWORD` | via `sudo -S`; enviado ao backend que roda o comando; CLI sem ele pergunta (timeout 45 s) | ENVDOC; ENVEX § SUDO SUPPORT |
| `TERMINAL_SSH_HOST`, `TERMINAL_SSH_USER`, `TERMINAL_SSH_PORT` (`22`), `TERMINAL_SSH_KEY` | — | ENVDOC § SSH Backend |
| `TERMINAL_CONTAINER_CPU` (`1`), `TERMINAL_CONTAINER_MEMORY` (`5120` MB), `TERMINAL_CONTAINER_DISK` (`51200` MB), `TERMINAL_CONTAINER_PERSISTENT` (`true`), `TERMINAL_SANDBOX_DIR` (`~/.hermes/sandboxes/`) | — | ENVDOC § Container Resources |
| `TERMINAL_PERSISTENT_SHELL` (`true`, SSH), `TERMINAL_SSH_PERSISTENT` (vence o anterior), `TERMINAL_LOCAL_PERSISTENT` (`true`) | — | ENVDOC § Persistent Shell |
| `DAYTONA_API_KEY`, `SPRITES_TOKEN`, `VERCEL_TOKEN` + `VERCEL_PROJECT_ID` + `VERCEL_TEAM_ID` (obrigatórios juntos), `VERCEL_OIDC_TOKEN` | — | ENVDOC § Tool APIs |
| Injetadas pelo egress proxy (não setar): `HERMES_EGRESS_PROXY`, `HERMES_PROXY_TOKEN_<ENV_NAME>`, `HTTPS_PROXY`/`HTTP_PROXY`/`NO_PROXY`, CA bundles (`/etc/ssl/certs/hermes-egress-ca.crt`), `NODE_OPTIONS`, `HERMES_IRON_PROXY_NONCE` | só Docker com `proxy.enabled: true` | ENVDOC § Egress proxy |

### 3.5 Mensageria — plataformas homelab-relevantes
**Telegram** (fonte: ENVDOC § Messaging; ENVEX § TELEGRAM INTEGRATION)
| Var | Default / efeito |
|---|---|
| `TELEGRAM_BOT_TOKEN` | token @BotFather |
| `TELEGRAM_ALLOWED_USERS` | IDs (DM, grupos, fóruns) |
| `TELEGRAM_ALLOW_ALL_USERS` | dev only |
| `TELEGRAM_GROUP_ALLOWED_USERS` | só grupos/fóruns; valores começando com `-` ainda aceitos como chat ID (deprecation warning) |
| `TELEGRAM_GROUP_ALLOWED_CHATS` | qualquer membro autorizado |
| `TELEGRAM_HOME_CHANNEL`, `TELEGRAM_HOME_CHANNEL_NAME`, `TELEGRAM_CRON_THREAD_ID` (sobrepõe `TELEGRAM_HOME_CHANNEL_THREAD_ID` para cron) | entrega de cron |
| `TELEGRAM_WEBHOOK_URL` | ativa webhook (default: long polling) |
| `TELEGRAM_WEBHOOK_PORT` | `8443` |
| `TELEGRAM_WEBHOOK_HOST` | unset = dual-stack todas interfaces |
| `TELEGRAM_WEBHOOK_SECRET` | **obrigatório** com webhook URL |
| `TELEGRAM_ALLOW_BOTS` | `none` (default)/`mentions`/`all` |
| `TELEGRAM_GUEST_MODE` | `false` |
| `TELEGRAM_OBSERVE_UNMENTIONED_GROUP_MESSAGES` | `false` |
| `TELEGRAM_REACTIONS` | `false` |
| `TELEGRAM_REQUIRE_MENTION`, `TELEGRAM_MENTION_PATTERNS`, `TELEGRAM_EXCLUSIVE_BOT_MENTIONS` (`true`), `TELEGRAM_BOTS_REQUIRE_MENTION` (`false`) | gating |
| `TELEGRAM_REPLY_TO_MODE` | `first` (default)/`off`/`all` |
| `TELEGRAM_IGNORED_THREADS`, `TELEGRAM_ALLOWED_TOPICS` (General = `1`), `TELEGRAM_FREE_RESPONSE_CHATS`, `TELEGRAM_FREE_RESPONSE_TOPICS` (`<chat_id>:<thread_id>`) | filtros |
| `TELEGRAM_PROXY` | sobrepõe `HTTPS_PROXY`; `http://`, `https://`, `socks5://` |
| Tuning: `HERMES_TELEGRAM_TEXT_BATCH_DELAY_SECONDS` (`1.5`), `_TEXT_BATCH_SPLIT_DELAY_SECONDS` (`2.0`), `_MEDIA_BATCH_DELAY_SECONDS` (`0.6`), `_FOLLOWUP_GRACE_SECONDS` (`3`), `HERMES_TELEGRAM_HTTP_{CONNECT,READ,WRITE,POOL}_TIMEOUT`, `HERMES_TELEGRAM_INIT_TIMEOUT` (`30`), `HERMES_TELEGRAM_HTTP_POOL_SIZE`, `HERMES_TELEGRAM_DISABLE_FALLBACK_IPS` | ENVDOC § Advanced Messaging Tuning |

**WhatsApp (Baileys bridge)** (fonte: ENVDOC § Messaging)
`WHATSAPP_ENABLED`; `WHATSAPP_MODE` (`bot` | `self-chat`); `WHATSAPP_ALLOWED_USERS` (DDI sem `+`, ou `*`); `WHATSAPP_ALLOW_ALL_USERS`; `WHATSAPP_GROUP_POLICY` (`pairing` default — não encaminha nada de grupos; `allowlist`; `open`; `disabled`); `WHATSAPP_GROUP_ALLOWED_USERS` (JIDs `...@g.us`); `WHATSAPP_HOME_CHANNEL`; `WHATSAPP_HOME_CHANNEL_NAME`; `WHATSAPP_DEBUG`; `WHATSAPP_REPLY_PREFIX` (lido direto pelo adapter); `WHATSAPP_DM_POLICY`; `HERMES_WHATSAPP_BRIDGE_TOKEN` (setado pelo gateway, **nunca** no `.env`).

**WhatsApp Cloud API** (fonte: ENVDOC § Messaging)
`WHATSAPP_CLOUD_PHONE_NUMBER_ID` (15–17 dígitos, não é o número), `WHATSAPP_CLOUD_ACCESS_TOKEN` (`EAA...`; temporário expira 24 h; System User é permanente), `WHATSAPP_CLOUD_APP_SECRET` (32 hex, verifica assinatura), `WHATSAPP_CLOUD_VERIFY_TOKEN`, `WHATSAPP_CLOUD_ALLOWED_USERS`, `WHATSAPP_CLOUD_ALLOW_ALL_USERS`, `WHATSAPP_CLOUD_APP_ID`, `WHATSAPP_CLOUD_WABA_ID`, `WHATSAPP_CLOUD_WEBHOOK_HOST` (`0.0.0.0`), `WHATSAPP_CLOUD_WEBHOOK_PORT` (`8090`), `WHATSAPP_CLOUD_WEBHOOK_PATH` (`/whatsapp/webhook`), `WHATSAPP_CLOUD_API_VERSION` (`v20.0`), `WHATSAPP_CLOUD_HOME_CHANNEL`, `WHATSAPP_CLOUD_DM_POLICY` (fallback `WHATSAPP_DM_POLICY`), `WHATSAPP_CLOUD_ALLOW_FROM`, `WHATSAPP_CLOUD_GROUP_POLICY` (fallback `WHATSAPP_GROUP_POLICY`), `WHATSAPP_CLOUD_GROUP_ALLOW_FROM`.

**Discord** (fonte: ENVDOC § Messaging; ENVEX § DISCORD INTEGRATION)
`DISCORD_BOT_TOKEN`; `DISCORD_ALLOWED_USERS` (IDs ou usernames per ENVEX); `DISCORD_ALLOW_ALL_USERS`; `DISCORD_ALLOWED_ROLES` (OR com users; liga Members intent); `DISCORD_ALLOWED_CHANNELS` (vence `discord.allowed_channels`); `DISCORD_PROXY`; `DISCORD_HOME_CHANNEL`; `DISCORD_HOME_CHANNEL_NAME`; `DISCORD_COMMAND_SYNC_POLICY` (`safe`/`bulk`/`off`); `DISCORD_REQUIRE_MENTION`; `DISCORD_FREE_RESPONSE_CHANNELS`; `DISCORD_AUTO_THREAD`; `DISCORD_ALLOW_ANY_ATTACHMENT` (`false`); `DISCORD_MAX_ATTACHMENT_BYTES` (`33554432`, `0` = sem cap); `DISCORD_FREE_RESPONSE_AUTO_THREAD` (`false`, requer `DISCORD_AUTO_THREAD=true`); `DISCORD_REACTIONS` (`true`); `DISCORD_IGNORED_CHANNELS`; `DISCORD_NO_THREAD_CHANNELS`; `DISCORD_REPLY_TO_MODE` (`first`); `DISCORD_ALLOW_MENTION_EVERYONE` (`false`), `_ROLES` (`false`), `_USERS` (`true`), `_REPLIED_USER` (`true`); `DISCORD_MISSED_MESSAGE_BACKFILL` (`false`), `_CHANNELS`, `_WINDOW_SECONDS` (`21600`, mín. `60`), `_LIMIT` (`100`, 1–500), `_MAX_DISPATCHES` (`10`, 1–100), `_MAX_ATTEMPTS` (`3`, 1–100). Tuning: `HERMES_DISCORD_TEXT_BATCH_DELAY_SECONDS` (`0.6`), `_SPLIT_DELAY_SECONDS` (`2.0`), `HERMES_DISCORD_LIVENESS_INTERVAL_SECONDS` (`15`), `HERMES_DISCORD_LIVENESS_FAILURE_THRESHOLD` (`2`) — preferir as chaves YAML `discord.websocket_liveness_*`. Permissions do convite no ENVEX: `309240908864`.

**Slack** (fonte: ENVDOC § Messaging)
`SLACK_BOT_TOKEN` (`xoxb-...`), `SLACK_APP_TOKEN` (`xapp-...`, obrigatório p/ Socket Mode), `SLACK_ALLOWED_USERS`, `SLACK_ALLOW_ALL_USERS`, `SLACK_ALLOW_BOTS` (`none`), `SLACK_THREAD_REQUIRE_MENTION`, `SLACK_THREAD_FOLLOWUP_SILENCE` (`false`), `SLACK_HOME_CHANNEL`, `SLACK_HOME_CHANNEL_NAME`.

**Email** (fonte: ENVDOC § Messaging; ENVEX)
`EMAIL_ADDRESS`, `EMAIL_PASSWORD`, `EMAIL_IMAP_HOST`, `EMAIL_IMAP_PORT` (ENVEX `993`), `EMAIL_SMTP_HOST`, `EMAIL_SMTP_PORT` (ENVEX `587`), `EMAIL_POLL_INTERVAL` (ENVEX `15`), `EMAIL_ALLOWED_USERS`, `EMAIL_AUTHSERV_ID` (obrigatório salvo `EMAIL_TRUST_FROM_HEADER=true`), `EMAIL_HOME_ADDRESS`, `EMAIL_HOME_ADDRESS_NAME`, `EMAIL_ALLOW_ALL_USERS`. Defaults de porta/intervalo no ENVDOC: não documentados.

**Google Chat** (fonte: ENVDOC § Messaging)
`GOOGLE_CHAT_PROJECT_ID` (fallback `GOOGLE_CLOUD_PROJECT`), `GOOGLE_CHAT_SUBSCRIPTION_NAME` (alias legado `GOOGLE_CHAT_SUBSCRIPTION`), `GOOGLE_CHAT_SERVICE_ACCOUNT_JSON` (caminho ou JSON inline; fallback `GOOGLE_APPLICATION_CREDENTIALS`), `GOOGLE_CHAT_ALLOWED_USERS`, `GOOGLE_CHAT_ALLOW_ALL_USERS`, `GOOGLE_CHAT_HOME_CHANNEL`, `GOOGLE_CHAT_HOME_CHANNEL_NAME`, `GOOGLE_CHAT_MAX_MESSAGES` (`1`), `GOOGLE_CHAT_MAX_BYTES` (`16777216`), `GOOGLE_CHAT_BOOTSTRAP_SPACES`, `GOOGLE_CHAT_DEBUG_RAW`, `GOOGLE_CHAT_HTTP_EVENTS_URL`, `GOOGLE_CHAT_HTTP_EVENTS_AUDIENCE`, `GOOGLE_CHAT_HTTP_EVENTS_SERVICE_ACCOUNT_EMAIL`. (Nada nessas fontes sobre acesso a Gmail/Drive/Calendar do Google Workspace como ferramenta — não documentado aqui.)

**Webhooks / API server / gateway-wide** (fonte: ENVDOC § Messaging)
| Var | Default / efeito |
|---|---|
| `WEBHOOK_ENABLED` | ativa adapter webhook |
| `WEBHOOK_PORT` | `8644` |
| `WEBHOOK_SECRET` | HMAC global (fallback quando a rota não define) |
| `API_SERVER_ENABLED` | API OpenAI-compatível |
| `API_SERVER_KEY` | Bearer; **obrigatório** sempre que habilitado |
| `API_SERVER_PORT` | `8642` |
| `API_SERVER_HOST` | `127.0.0.1` |
| `API_SERVER_CORS_ORIGINS` | desabilitado |
| `API_SERVER_MODEL_NAME` | nome do perfil, ou `hermes-agent` no perfil default |
| `GATEWAY_PROXY_URL` / `GATEWAY_PROXY_KEY` | proxy mode (= `gateway.proxy_url`); key deve casar com `API_SERVER_KEY` remoto |
| `GATEWAY_ALLOWED_USERS` | allowlist cross-plataforma |
| `GATEWAY_ALLOW_ALL_USERS` | `false`; env vence `gateway.allow_all_users` |
| `MESSAGING_CWD` | **deprecated** → `terminal.cwd` |
| `GATEWAY_RELAY_URL`, `_ID`, `_SECRET`, `_DELIVERY_KEY`, `_ENROLL_TOKEN`, `_PLATFORM`, `_BOT_ID`, `_ENDPOINT`, `_ROUTE_KEYS` | relay experimental; espelham `gateway.relay_*` (ENVDOC § Advanced Messaging Tuning) |

Outras portas de listener: SMS `SMS_WEBHOOK_PORT` `8080` / host `127.0.0.1`; Teams `TEAMS_PORT` `3978`; MS Graph `MSGRAPH_WEBHOOK_PORT` `8646`; LINE `LINE_PORT` `8646` / host `0.0.0.0`; WeCom callback `8645` / `0.0.0.0`; BlueBubbles `8645` / `127.0.0.1`; Photon sidecar `8789`. (fonte: ENVDOC § Messaging, § Microsoft Graph Webhook Listener, § LINE Messaging API, § Photon, § Microsoft Teams (adapter)) — nota: LINE e MSGRAPH ambos default `8646`; WeCom callback e BlueBubbles ambos `8645` (colisão possível se ambos ligados; resolução não documentada).

**Plataformas exóticas (só prefixos; padrão comum `<P>_ALLOWED_USERS`, `<P>_ALLOW_ALL_USERS` (dev only), `<P>_HOME_CHANNEL`, `<P>_HOME_CHANNEL_NAME`)** (fonte: ENVDOC § Messaging e subseções)
Signal `SIGNAL_*` (`SIGNAL_HTTP_URL`, `SIGNAL_ACCOUNT`); SMS/Twilio `TWILIO_*` + `SMS_*` (`SMS_WEBHOOK_URL` obrigatório); Matrix `MATRIX_*` (`MATRIX_E2EE_MODE` vence `MATRIX_ENCRYPTION`; `MATRIX_DEVICE_ID` necessário p/ E2EE estável; sala ≤2 membros = DM); Mattermost `MATTERMOST_*`; Home Assistant (plugin) `HASS_TOKEN`, `HASS_URL` (`http://homeassistant.local:8123`), `HASS_HOME_CHANNEL`; Teams adapter `TEAMS_*`; Teams meetings (plugin `teams-pipeline`) `MSGRAPH_*`, `MSGRAPH_WEBHOOK_*`, `TEAMS_DELIVERY_MODE` etc.; ntfy `NTFY_*`; IRC `IRC_*`; SimpleX `SIMPLEX_*`; Photon `PHOTON_*`; Buzz `BUZZ_*`; LINE `LINE_*`; DingTalk (plugin) `DINGTALK_*`; Feishu `FEISHU_*`; WeCom `WECOM_*`/`WECOM_CALLBACK_*`; Weixin `WEIXIN_*`; BlueBubbles `BLUEBUBBLES_*`; QQ `QQ_*`/`QQBOT_HOME_CHANNEL*`; Raft `RAFT_PROFILE`. Tuning: `HERMES_MATRIX_*`, `HERMES_FEISHU_*`, `HERMES_WECOM_*`, `HERMES_SIMPLEX_TEXT_BATCH_DELAY`.

### 3.6 Gateway / runtime / timeouts
| Var | Default | Efeito | Fonte |
|---|---|---|---|
| `HERMES_MAX_ITERATIONS` | `500` | iterações de tool por conversa (= `agent.max_turns: 500`) | ENVDOC § Agent Behavior; CLIEX § Agent Behavior |
| `HERMES_API_TIMEOUT` | `1800` | timeout de chamada LLM | ENVDOC § Agent Behavior |
| `HERMES_API_CALL_STALE_TIMEOUT` | `90` | stale não-streaming; auto-off p/ locais | idem |
| `HERMES_STREAM_READ_TIMEOUT` | `120` | leitura de socket; sobe p/ `HERMES_API_TIMEOUT` em locais | idem |
| `HERMES_STREAM_STALE_TIMEOUT` | `180` | auto-off p/ locais | idem |
| `HERMES_STREAM_RETRIES` | `3` | reconexões mid-stream | idem |
| `HERMES_STREAM_STALE_GIVEUP` | `5` (`0` desliga) | circuit breaker | idem |
| `HERMES_AGENT_TIMEOUT` | `1800` (`0` desliga) | inatividade de agente no gateway (= `agent.gateway_timeout`) | idem; CLIEX |
| `HERMES_AGENT_TIMEOUT_WARNING` | 75% do anterior | aviso (CLIEX `gateway_timeout_warning: 900`) | idem |
| `HERMES_AGENT_NOTIFY_INTERVAL` | — | heartbeat de progresso | idem |
| `HERMES_GATEWAY_MAX_STARTS` / `HERMES_GATEWAY_START_WINDOW_S` | `5` / `120` | anti respawn-storm (`gateway.respawn_storm.*`) | idem |
| `HERMES_STARTUP_WATCHDOG` / `_TIMEOUT_S` | ligado / `300` | sai com código `75` p/ supervisor reiniciar; **env-only** | idem |
| `HERMES_GATEWAY_PLATFORM_CONNECT_TIMEOUT` | `30` (`gateway.platform_connect_timeout`) | connect por plataforma; env vence | ENVDOC § Advanced Messaging Tuning |
| `HERMES_RESTART_DRAIN_TIMEOUT` | `0` | drain em stop/restart (`agent.restart_drain_timeout`) | idem |
| `HERMES_GATEWAY_BUSY_INPUT_MODE` | — | `queue`/`steer`/`interrupt` (CLIEX `display.busy_input_mode: interrupt`) | idem |
| `HERMES_GATEWAY_BUSY_ACK_ENABLED` | `true` | ack ⚡/⏳/⏩ | idem |
| `HERMES_GATEWAY_NO_SUPERVISE` | — | imagem s6: sem auto-supervisão | idem |
| `HERMES_GATEWAY_BOOTSTRAP_STATE` | — | só `running`; first-boot em volume vazio | idem |
| `HERMES_CRON_TIMEOUT` | `600` (`0` ilimitado) | inatividade de job cron | idem |
| `HERMES_CRON_SCRIPT_TIMEOUT` | `3600` | script pré-run (`cron.script_timeout_seconds`) | idem |
| `HERMES_CRON_MEDIA_SEND_TIMEOUT` | `300` | (`cron.media_send_timeout_seconds`) | idem |
| `HERMES_CRON_MAX_PARALLEL` | `4` | jobs por tick | idem |
| `HERMES_CHECKPOINT_TIMEOUT` | `30` | checkpoint FS | ENVDOC § Agent Behavior |
| `HERMES_KANBAN_DISPATCH_IN_GATEWAY` | — | `0/false/no/off` desliga dispatcher embutido | ENVDOC § LLM Providers |
| `HERMES_BACKGROUND_NOTIFICATIONS` | `concise` | `all`/`result`/`error`/`off` | ENVDOC § Agent Behavior |
| `HERMES_TIMEZONE` | — | IANA; exportado como `TZ` p/ `execute_code` em Linux/macOS | ENVDOC § Provider Auth (OAuth) |

### 3.7 Paths / home
`HERMES_HOME`; `HERMES_CONFIG_BACKEND` (`file`/`remote`); `HERMES_CONFIG_REMOTE_URL`; `HERMES_CONFIG_INSTANCE_ID`; `HERMES_MANAGED_DIR` (default `/etc/hermes`); `HERMES_KANBAN_HOME`, `HERMES_KANBAN_BOARD` (`default`; slug 1-64), `HERMES_KANBAN_DB`, `HERMES_KANBAN_WORKSPACES_ROOT`; `HERMES_WRITE_SAFE_ROOT` (Docker oficial: `/opt/data`, separador `os.pathsep`); `CODEX_HOME` (`~/.codex`); `TERMINAL_SANDBOX_DIR`; `HERMES_TUI_DIR`. (fonte: ENVDOC § LLM Providers, § Agent Behavior, § HERMES_WRITE_SAFE_ROOT, § Interface; MSDOC § Relocating the directory)

### 3.8 Logging / debug
`HERMES_DUMP_REQUESTS`, `HERMES_DUMP_REQUEST_STDOUT`, `HERMES_DEBUG_INTERRUPT` (→ `agent.log`), `HERMES_OAUTH_TRACE`, `HERMES_PLUGINS_DEBUG`, `HERMES_QUIET`, `WHATSAPP_DEBUG`, `GOOGLE_CHAT_DEBUG_RAW`, `HERMES_LANGFUSE_DEBUG`. ENVEX (descomentados, ausentes do ENVDOC): `WEB_TOOLS_DEBUG=false`, `VISION_TOOLS_DEBUG=false`, `MOA_TOOLS_DEBUG=false`, `IMAGE_TOOLS_DEBUG=false`. Logs relevantes: `agent.log`, `errors.log`. Nível de log geral via env: não documentado. (fonte: ENVDOC § Agent Behavior, § Tool APIs (`HINDSIGHT_TIMEOUT`); ENVEX § DEBUG OPTIONS)

### 3.9 Segurança / aprovações
| Var | Default | Efeito | Fonte |
|---|---|---|---|
| `HERMES_YOLO_MODE` | — | `1` pula aprovações de comandos perigosos (= `--yolo`); na denylist do writer | ENVDOC § Agent Behavior, tip |
| `HERMES_EXEC_ASK` | — | prompts de aprovação no gateway | idem |
| `HERMES_ACCEPT_HOOKS` | — | auto-aprova shell hooks (= `hooks_auto_accept: true`) | idem |
| `HERMES_ALLOW_PRIVATE_URLS` | off no gateway | localhost/rede privada | idem |
| `HERMES_REDACT_SECRETS` | `true` | redação em output/logs/chat | idem |
| `HERMES_WRITE_SAFE_ROOT` | unset | hard-block de writes fora das raízes | idem |
| `HERMES_DISABLE_FILE_STATE_GUARD` | — | `1` desliga guarda "file changed since you read it" | idem |
| `HERMES_ENABLE_PROJECT_PLUGINS` | desabilitado | plugins de `./.hermes/plugins/` | idem |
| `HERMES_IGNORE_USER_CONFIG`, `HERMES_IGNORE_RULES`, `HERMES_SAFE_MODE` (legado) | — | troubleshooting | idem |
| Dashboard: `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`/`_PASSWORD`/`_PASSWORD_HASH`/`_SECRET`/`_TTL_SECONDS` (12 h), `HERMES_DASHBOARD_OAUTH_CLIENT_ID`, `HERMES_DASHBOARD_SESSION_TOKEN`, `HERMES_DASHBOARD_PUBLIC_URL`, `HERMES_DASHBOARD_OIDC_ISSUER`/`_CLIENT_ID`/`_SCOPES` (`openid profile email`) | bind não-loopback (`hermes dashboard --host 0.0.0.0`) ativa o auth gate; basic auth só LAN/VPN | ENVDOC § Web Dashboard & Hermes Desktop |

### 3.10 Updates / telemetria / interface
Updates: env não documentado; config `updates.check: true`, `updates.pre_update_backup: quick` (`quick`/`full`/`off`), `updates.backup_keep: 5`, `updates.non_interactive_local_changes: "stash"`. Telemetria: `telemetry.shared_metrics.enabled: false`, `send: false` (opt-ins separados; não sobrescrito por managed scope). `PHOTON_TELEMETRY` (`false`). Interface: `HERMES_TUI`, `HERMES_TUI_RESUME`, `HERMES_TUI_THEME`, `HERMES_AGENT_LOGO`, `HERMES_AGENT_HELP_GUIDANCE`. Internas (não setar): `HERMES_SESSION_ID`, `AI_AGENT`, `HERMES_AGENT`, `HERMES_KANBAN_TASK`, `HERMES_DATA_DIR_SUFFIX`, `HERMES_REPO_URL`, `HERMES_UPDATE_STATUS_FILE`, `HERMES_UPDATE_UI_ACTIVE`, `HERMES_INSTALL_STATE_DIR` (launch-only), `HERMES_DISABLE_LAZY_INSTALLS`. (fonte: CLIEX § Update Behavior, § Telemetry; ENVDOC § Interface, § Session Settings, § Internal bridge variables, § Agent Behavior)

### 3.11 Seções top-level do `cli-config.yaml.example` (defaults enviados)
(fonte: CLIEX, seção homônima de cada linha; "(com.)" = comentado no exemplo)
| Seção | Chaves decisivas e defaults |
|---|---|
| `_config_version` | `57` — gerenciado pelo Hermes, não copiar |
| `database` | `journal_mode: "wal"` (`"delete"` p/ NFS/SMB/virtiofs); (com.) `wal_autocheckpoint`, `journal_size_limit`, `synchronous` |
| `runtime` | `nofile_soft_limit: 4096`; `malloc_arena_max: 4` |
| `model` | `default: "anthropic/claude-opus-4.6"`; `provider: "auto"`; `base_url: "https://openrouter.ai/api/v1"`; (com.) `api_key`, `streaming: true`, `context_length`, `ollama_num_ctx`, `default_headers` |
| `providers` (com.) | `request_timeout_seconds`, `stale_timeout_seconds`, `models.<m>.timeout_seconds`, `key_env`, `key_cmd`, `extra_headers`, `extra_body`, `session_affinity_header`, `api_mode` |
| `terminal` | `backend: "local"`; `cwd: "."`; `timeout: 180`; `home_mode: "auto"`; `docker_mount_cwd_to_workspace: false`; `lifetime_seconds: 300`; `container_cpu: 1`; `container_memory: 5120`; `container_disk: 51200`; `container_persistent: true`; `client_env_passthrough: []`; (com.) `sudo_password`, `docker_image`, `docker_run_as_host_user`, `docker_forward_env`, `docker_extra_args`, `ssh_*` |
| `security` (com.) | `allow_private_urls: false`; `approval.transport: builtin`; `approval.transport_fallback: deny`; `protected_instruction_files: true` |
| `browser` | `inactivity_timeout: 120`; (com.) `executable_path`, `user_data_dir`, `chromium_args`, `auto_local_for_private_urls: true` |
| `tool_loop_guardrails` | `warnings_enabled: true`; `hard_stop_enabled: false`; `non_interactive_hard_stop_enabled: true`; `hard_stop_after.exact_failure: 5` |
| `compression` | `enabled: true`; `threshold: 0.50` (piso 0.75 p/ modelos <512K); `target_ratio: 0.20`; `protect_last_n: 20`; `protect_first_n: 3`; `max_attempts: 3`; `idle_compact_after_seconds: 0`; `progress_notices: false`; `checkpoint_required: false` |
| `memory` | `memory_enabled: true`; `user_profile_enabled: true`; `memory_char_limit: 2200`; `user_char_limit: 1375`; `nudge_interval: 10` |
| `max_concurrent_sessions` | `null` (ilimitado; vence `gateway.max_concurrent_sessions`) |
| `group_sessions_per_user` | `true` (default seguro) |
| `sessions` (com.) | `auto_prune: false`; `retention_days: 90`; `orphan_end_grace_s: 300` |
| `streaming` (gateway) | `enabled: false`; (com.) `transport: edit`, `edit_interval: 0.3` |
| `agent` | `max_turns: 500`; `reasoning_effort: "medium"`; `reasoning_overrides: {}`; `service_tier: ""`; (com.) `gateway_timeout: 1800`, `restart_drain_timeout: 0`, `cron_drain_timeout: 30`, `restart_after_turn_timeout: 1800`, `api_max_retries: 3`, `auto_recovery_cycles: 5`, `verify_on_stop: false` |
| `gateway` (com.) | `signal_interrupt_grace_timeout: 1`; `trust_env: true`; `sessiondb_loop_guard: off`; `room_link_url` |
| `platform_toolsets` | `cli: [hermes-cli]`, `telegram: [hermes-telegram]`, `discord`, `whatsapp`, `slack`, `signal` → presets `hermes-<plat>` |
| `platforms` (com.) | `telegram.reply_to_mode: "first"`, `guest_mode: false`, `extra.drop_pending_on_cold_boot: false`, `extra.command_menu.max_commands: 60`; `api_server.extra.key`, `model_routes`; `webhook.extra.script_timeout_seconds: 30`, `public_url` |
| `discord` (com.) | `require_mention: true`; `auto_thread: true`; `reactions: true`; `history_backfill_limit: 50` |
| `mcp_servers` (com.) | `timeout: 120`; `connect_timeout: 60`; `keepalive_interval` (HTTP 180 s); `lazy: false` |
| `stt` | `enabled: true`; `local.model: "base"`; `language: "en"`; `openai.model: "whisper-1"`, `timeout: 60`, `max_retries: 1` |
| `code_execution` | `timeout: 300`; `max_tool_calls: 50` |
| `delegation` (com.) | `max_concurrent_children: 10`; `max_spawn_depth: 1`; `subagent_auto_approve: false`; `max_iterations: null` |
| `display` | `compact: false`; `cleanup_progress: false`; `suppress_warning_notifications: false`; `busy_input_mode: interrupt`; `background_process_notifications: concise`; `streaming: true`; `skin: default` |
| `telemetry` | `shared_metrics.enabled: false`, `send: false` |
| `auth` | `adopt_external_logins: true`; `codex_login_flow: device_code` |
| `updates` | `check: true`; `backup_keep: 5`; `non_interactive_local_changes: "stash"` |
| `dashboard` (com.) | `oauth.client_id`, `oauth.portal_url` (→ `https://portal.nousresearch.com`), `public_url`, `trusted_proxies`, `oauth.self_hosted.*` |
| `secrets` (com.) | `bitwarden`, `onepassword`, `command` (`enabled: false` em todos) |
| Seções menores | `attachments.storage: "hermes-home"`; `plugins.clone_timeout_seconds: 300` (máx. 3600); `timeouts.tools.concurrent_batch: 420` (com.); `provider_routing.sort` (`price`) (com.); `openrouter.response_cache: true`/`_ttl: 300` (com.); `worktree: false` (com.); `kanban.review_dispatch: true`; `cron.catch_up_missed: true`; `lsp.enabled: true` (com.); `tool_budget.mcp_result_size_chars: 50000` (com.); `prompt_caching.cache_ttl: "auto"` (com.); `auxiliary.<task>.provider: "auto"`, `timeout: 30` (com.); `hosted_rooms.discussion.max_rounds: 3`, `max_messages: 10`; `skills.creation_nudge_interval: 15`; `voice.auto_tts: false` (com.); `human_delay.mode: "off"` (com.); `model_aliases` (com.); `privacy.redact_pii: false` (com.); `hooks_auto_accept: false` (com.) |

---

## 4. Armadilhas e avisos

### 4.1 Variáveis depreciadas / não mais lidas
| Var | Situação | Substituto | Fonte |
|---|---|---|---|
| `LLM_MODEL` | não lido de `.env` | `model.default` | ENVEX § LLM PROVIDER (OpenRouter) |
| `AGENT_BROWSER_*` (`_EXECUTABLE_PATH`, `_PROFILE`, `_ARGS`, `_HEADED`, `_ENGINE`) | não lidos; `hermes update` copia uma vez p/ `browser.*` | `browser.executable_path`, `user_data_dir`, `chromium_args`, `headed`, `engine` | ENVDOC § Tool APIs; ENVEX |
| `HERMES_HUMAN_DELAY_MODE/_MIN_MS/_MAX_MS` | **não lidos** (mas presentes comentados no ENVEX) | `human_delay.*` por perfil | ENVDOC § Agent Behavior |
| `CONTEXT_COMPRESSION_ENABLED/_THRESHOLD` | compressão é **config.yaml only** | `compression.*` | ENVDOC § Context Compression |
| `compression.summary_model/_provider/_base_url` | migrado automaticamente | `auxiliary.compression.*` | ENVDOC § Context Compression |
| `HERMES_TOOL_PROGRESS` | ignorado (desde config-v12) | `display.tool_progress` | ENVDOC § Agent Behavior |
| `HERMES_TOOL_PROGRESS_MODE` | deprecated (fallback ainda lido) | idem | idem |
| `TERMINAL_CWD`, `MESSAGING_CWD` | deprecated | `terminal.cwd` | ENVDOC § Terminal Backend, § Messaging |
| `HERMES_ACP_SKIP_CONFIGURED_MCP` | obsoleto, sem efeito | — | ENVDOC § Agent Behavior |
| `AUXILIARY_WEB_EXTRACT_*` | obsoletos | — | ENVDOC § Auxiliary Task Overrides |
| `HERMES_NEMO_RELAY_ATOF_*`/`_ATIF_*` | ignorados; `hermes migrate relay` converte | `HERMES_NEMO_RELAY_PLUGINS_TOML` | ENVDOC § NeMo Relay |
| `ACTUAL_BASE_URL` | legado | `model.base_url` | ENVDOC § LLM Providers |
| `HERMES_SAFE_MODE` | legado; `--safe-mode` não o seta mais | — | ENVDOC § Agent Behavior |
| `HERMES_DISCORD_LIVENESS_*` | compat | `discord.websocket_liveness_*` | ENVDOC § Advanced Messaging Tuning |
| `toolsets` (top-level YAML) | deprecated e ignorado | `platform_toolsets` | CLIEX § Toolsets |
| `fallback_model` (YAML) | lido por compat | `fallback_providers` | ENVDOC § Fallback Providers |
| `TELEGRAM_GROUP_ALLOWED_USERS` com IDs `-...` | aceito com warning | `TELEGRAM_GROUP_ALLOWED_CHATS` | ENVDOC § Messaging |
| `GOOGLE_CHAT_SUBSCRIPTION` | alias legado | `GOOGLE_CHAT_SUBSCRIPTION_NAME` | idem |
| `dashboard.ws_orphan_reap_grace_s` / `startup_orphan_sweep` | substituído para sessões CLI/TUI/Desktop | `sessions.orphan_end_grace_s` | CLIEX § Session Storage Retention |

### 4.2 Combinações proibidas / obrigatórias
- `TELEGRAM_WEBHOOK_URL` sem `TELEGRAM_WEBHOOK_SECRET` → gateway **recusa iniciar** (GHSA-3vpc-7q5r-276h). (fonte: ENVDOC § Messaging)
- `API_SERVER_ENABLED=true` sem `API_SERVER_KEY` → inválido ("Required whenever the API server is enabled"), mesmo em loopback. (fonte: ENVDOC § Messaging)
- `GATEWAY_PROXY_KEY` deve igualar `API_SERVER_KEY` remoto. (idem)
- `VERCEL_TOKEN` exige `VERCEL_PROJECT_ID` e `VERCEL_TEAM_ID`. (fonte: ENVDOC § Tool APIs)
- `DISCORD_FREE_RESPONSE_AUTO_THREAD` requer `DISCORD_AUTO_THREAD=true`. (fonte: ENVDOC § Messaging)
- `MATRIX_E2EE_MODE` sobrepõe `MATRIX_ENCRYPTION`; sem `MATRIX_DEVICE_ID`, chaves E2EE giram a cada start. (idem)
- `TERMINAL_SSH_PERSISTENT` vence `TERMINAL_PERSISTENT_SHELL`. (fonte: ENVDOC § Persistent Shell)
- `HERMES_KANBAN_DB` > `HERMES_KANBAN_BOARD` > `~/.hermes/kanban/current`. (fonte: ENVDOC § LLM Providers)
- `OPENAI_API_KEY` iniciando `sk-or-` conta como OpenRouter; chaves OpenRouter devem ir em `OPENROUTER_API_KEY`. (idem)
- `HERMES_CONFIG_*`, `GATEWAY_RELAY_IDP_*`, `HERMES_PORTAL_BASE_URL`, `NOUS_PORTAL_BASE_URL`, `HERMES_SHARED_AUTH_DIR` fornecidos por `secrets:` → Hermes **recusa iniciar** (ou recusa servir o perfil, em processo multi-perfil). (fonte: RCDOC § Turning it on)
- `HERMES_WRITE_SAFE_ROOT` apontando só para projeto quebra writes em `~/.hermes/cron/jobs.json`, `~/.hermes/skills/` → listar ambos (`/path/to/project:/home/you/.hermes`). (fonte: ENVDOC § HERMES_WRITE_SAFE_ROOT)
- `HERMES_DASHBOARD_BASIC_AUTH_SECRET` com texto de shell não expandido (ex.: `$(openssl rand -base64 32)`) é ignorado com erro → chave aleatória por processo (logout a cada restart). (fonte: ENVDOC § Web Dashboard & Hermes Desktop)
- `compression.checkpoint_required: true` sem memory provider com checkpoint → compactação falha com `BLOCKED_MISSING_PREREQUISITE`; `codex_app_server` é recusado na init. (fonte: CLIEX § Context Compression)

### 4.3 Variáveis que só existem no ambiente/.env (nunca config.yaml)
- `HERMES_CONFIG_BACKEND`, `HERMES_CONFIG_REMOTE_URL`, `HERMES_CONFIG_INSTANCE_ID` (env/.env/managed .env; nunca YAML). (fonte: ENVDOC § LLM Providers; RCDOC)
- `HERMES_STARTUP_WATCHDOG` é env-only (o parsing do YAML está dentro da janela vigiada; `gateway.startup_watchdog: false` é bridged quando unset). (fonte: ENVDOC § Agent Behavior)
- Só no **ambiente de lançamento** (ignoradas em `.env`): `HERMES_MANAGED_DIR`, `HERMES_INSTALL_STATE_DIR`, `HERMES_DATA_DIR_SUFFIX` (precisa estar antes do startup). (fonte: MSDOC § Relocating the directory; ENVDOC § Agent Behavior, § Internal bridge variables)
- Nunca no `.env`: `HERMES_DISABLE_LAZY_INSTALLS`, `HERMES_WHATSAPP_BRIDGE_TOKEN`, todas as "Internal bridge variables", `HERMES_SESSION_ID`, `AI_AGENT`, `HERMES_AGENT`, `HERMES_KANBAN_TASK`. (fonte: ENVDOC § Agent Behavior, § Messaging, § Internal bridge variables, § Session Settings)
- `HERMES_DASHBOARD_SESSION_TOKEN` injetado pelo processo pai não é substituído por linha no `.env`. (fonte: ENVDOC § Web Dashboard & Hermes Desktop)
- Sem env (config-only): compressão, `fallback_providers`, `provider_routing`, `auxiliary.<task>.fallback_chain`. (fonte: ENVDOC § Context Compression, § Fallback Providers, § Provider Routing)

### 4.4 Outras armadilhas
- Remote config: comandos recusados — `hermes config edit`, profile clone/rename/distribution install, `hermes backup`, `hermes import`, snapshot restore, `hermes gateway --config <file>`. Um valor que uma migração reescreve (ex.: `compression.threshold_tokens: 256000` em perfil de schema antigo) é recusado. (fonte: RCDOC § Commands that work on the config file, § What changes)
- Managed scope **inverte** a regra env>config somente para chaves pinadas; `hermes config set` recusa: "Cannot set 'model.default': it is managed by your administrator (/etc/hermes/config.yaml) and cannot be changed." (fonte: MSDOC § Precedence, § Seeing what's managed)
- Com managed `terminal.backend` não-vazio, `.env`/`.op.env` ilegível carrega como ausente (warning); sem esse pin, erro de leitura para o Hermes. (fonte: MSDOC § Precedence)
- `reasoning_overrides` não suporta `hermes config set` — editar YAML. (fonte: CLIEX § Agent Behavior)
- Valores em `display:` (ex.: `tool_progress`) valem para **todas** as plataformas; para uma só, usar `display.platforms.<platform>`. (fonte: CLIEX § Display)
- `agent.restart_drain_timeout` deve ficar bem abaixo de `TimeoutStopSec` do systemd; `cron_drain_timeout` > ~50 s exige subir `TimeoutStopSec`. (fonte: CLIEX § Agent Behavior)
- Cache de parse por stat: rewrite in-place do mesmo tamanho no mesmo tick pode fixar parse antigo (ex.: `api_key` rotacionada) em kernels sem timestamps multigrain — tratado por `config_cache_version` (digest). (fonte: CBDOC § Helpers)
- Remote config: workers `hermes -p <name>` herdam o deployment `HERMES_CONFIG_*`, **não** a credencial do plane. (fonte: RCDOC § Turning it on)
- Reiniciar: managed scope → próximo start; `memory.prefetch_spill_enabled` → restart; overrides de sala Matrix → restart do gateway; `gateway.room_link_url`/`HERMES_ROOM_LINK_URL` → restart do gateway; `hosted_rooms` → lido no startup, reiniciar todo processo que compartilha o DB; `agent.coding_instructions` → próxima sessão; remote config → até 5 min por polling (sem restart). (fonte: MSDOC; CLIEX § Persistent Memory, § Gateway Platform Settings, § Session Storage Retention, § Native Hosted-Room Discussion Limits, § Agent Behavior; RCDOC § What changes). Se mudanças no `.env` exigem restart: não documentado explicitamente nessas fontes (exceto bridge YAML refrescado ao mudar config, ENVDOC § Environment Variables Reference).

---

## 5. Diagnóstico

| Sintoma | Causa provável | Correção | Verificação | Fonte |
|---|---|---|---|---|
| Gateway não sobe com Telegram webhook | `TELEGRAM_WEBHOOK_SECRET` ausente | setar (`openssl rand -hex 32`) | gateway inicia; ou remover `TELEGRAM_WEBHOOK_URL` p/ voltar ao polling | ENVDOC § Messaging |
| Modelo trocado no `.env` (`LLM_MODEL`) não muda nada | não lido | `hermes model` / `model.default` | `hermes config` | ENVEX |
| Pacing humano não aplica | `HERMES_HUMAN_DELAY_*` não lido | `human_delay.mode` no YAML do perfil | — | ENVDOC § Agent Behavior |
| Compressão ignora `CONTEXT_COMPRESSION_THRESHOLD` | config-only | `compression.threshold` | — | ENVDOC § Context Compression |
| Writes falham com `outside HERMES_WRITE_SAFE_ROOT` | var no `.env` restringindo | remover ou listar também `~/.hermes` | refazer `write_file` | ENVDOC § HERMES_WRITE_SAFE_ROOT |
| Processo sai no startup em modo remote | plane inacessível ~30 s, agente recusado, ou `HERMES_CONFIG_BACKEND` inválido; ou var de bootstrap vinda de `secrets:` | corrigir URL/ID/credenciais; mover vars p/ `.env` | `hermes doctor` (URL, perfil, versão, locks, último fetch) | RCDOC; ENVDOC § LLM Providers |
| `hermes config set` recusa chave | chave pinada (managed) ou travada (remote) | alterar no `/etc/hermes` ou no plane | mensagem nomeia a fonte; `hermes config` | MSDOC; RCDOC |
| Política gerenciada não aplicada | arquivo malformado (ignorado) ou `HERMES_MANAGED_DIR` redirecionado | corrigir YAML; fixar var na unit | `hermes doctor` mostra dir resolvido + contagem | MSDOC |
| `/etc/hermes/config.yaml` ignorado | modo remote | esperado | warning no startup; `hermes doctor` sinaliza | RCDOC § Managed scope |
| Gateway em loop de restart / pausa | respawn-storm breaker (`5` em `120` s) | causa raiz; ajustar `HERMES_GATEWAY_MAX_STARTS` | logs | ENVDOC § Agent Behavior |
| Gateway sai com código `75` | startup watchdog (`300` s) | ver `logs/gateway-startup-watchdog.log`; subir `HERMES_STARTUP_WATCHDOG_TIMEOUT_S` só se legítimo | log de stacks | idem |
| Discord/plataforma morta no startup | timeout de connect `30` s | `gateway.platform_connect_timeout` / env | logs | ENVDOC § Advanced Messaging Tuning |
| Modelo local (Ollama) corta respostas longas | `HERMES_STREAM_READ_TIMEOUT`/stale | subir; `providers.<id>.request_timeout_seconds`, `stale_timeout_seconds` | — | ENVDOC; CLIEX § Named provider overrides |
| Ollama esquece contexto | `num_ctx` 2048 do Ollama | `model.ollama_num_ctx` / `context_length` | — | CLIEX § Model Configuration |
| vLLM vaza tool calls como texto | caminho streaming quebrado | `model.streaming: false` | — | idem |
| Gateway custom responde "502 Upstream access forbidden" | WAF rejeita User-Agent do SDK | `model.default_headers.User-Agent` | — | idem |
| Proxy local inexistente quebra adapters | gateway herdou `HTTPS_PROXY` | `gateway.trust_env: false` ou `TELEGRAM_PROXY`/`DISCORD_PROXY` | — | CLIEX § Gateway Lifecycle; ENVDOC |
| Logout do dashboard a cada restart | `HERMES_DASHBOARD_BASIC_AUTH_SECRET` vazio/inválido | fixar valor literal 32+ bytes | sessão sobrevive restart | ENVDOC § Web Dashboard |
| Timeouts no Hindsight | default `60` s | `HINDSIGHT_TIMEOUT` | `errors.log` | ENVDOC § Tool APIs |
| Ninguém consegue falar com o bot | sem allowlist (default deny) | `<PLAT>_ALLOWED_USERS` ou `GATEWAY_ALLOWED_USERS` | — | ENVEX § TELEGRAM INTEGRATION (`GATEWAY_ALLOW_ALL_USERS`) |
| WhatsApp ignora grupos | `WHATSAPP_GROUP_POLICY=pairing` (default) | `allowlist` + `WHATSAPP_GROUP_ALLOWED_USERS` | — | ENVDOC § Messaging |
| SQLite corrompe/erro em NFS/SMB/virtiofs | WAL não crash-safe | `database.journal_mode: "delete"` | — | CLIEX § Database Configuration |
| Hooks não rodam no gateway/cron | consentimento só em TTY | `HERMES_ACCEPT_HOOKS=1` / `hooks_auto_accept` | `~/.hermes/shell-hooks-allowlist.json` | CLIEX § Shell-script hooks |
| Debug de plugin | — | `HERMES_PLUGINS_DEBUG=1` | stderr | ENVDOC § Agent Behavior |

---

## 6. Segurança

- **Segredos só em `.env`** (ou secret source); `config.yaml` usa `${VAR}`/`key_env`/`key_cmd`. Valores de header em `extra_headers` são tratados como segredo e nunca logados. (fonte: ENVDOC § Environment Variables Reference; CLIEX § Model Configuration)
- `MSGRAPH_CLIENT_SECRET`: guardar em `~/.hermes/.env` com `chmod 600`, rotacionar. Permissão de `.env` em geral: única menção explícita é essa; regra geral não documentada nessas fontes. (fonte: ENVDOC § Microsoft Graph (Teams Meetings))
- `/etc/hermes/.env` é world-readable (`0644`) → não usar para segredos sensíveis, só valores compartilhados não-sensíveis. Managed scope é advisory se o usuário tem escrita no dir ou roda Hermes como `root`; o agente pode mudar env no próprio subshell. Quem controla `HERMES_MANAGED_DIR` derrota o managed scope. (fonte: MSDOC § Security model and limitations (v1), § Relocating the directory)
- `SUDO_PASSWORD`/`terminal.sudo_password`: plaintext; enviado ao backend que executa e legível por programas lá → **nunca reutilizar a senha da máquina host** em backends não-locais. Alternativas: sudo sem senha no remoto, root no container, `/etc/sudoers`. (fonte: ENVEX § SUDO SUPPORT; CLIEX § SUDO SUPPORT)
- Backend SSH isola: o agente não lê o `.env` (keys) nem modifica o próprio código. (fonte: ENVEX § SSH REMOTE EXECUTION)
- `docker_forward_env`/`TERMINAL_DOCKER_FORWARD_ENV`: tudo encaminhado é visível aos comandos no container. `docker_mount_cwd_to_workspace` é off por segurança. (fonte: CLIEX § Terminal Tool Configuration)
- `client_env_passthrough`: nomes com cara de credencial (`…TOKEN`, `…KEY`, `…SECRET`, `…PASSWORD`, `…AUTH`, `…DSN`, `…WEBHOOK`, `…CREDS`, `…BEARER`, `…COOKIE`) e `HERMES_*` nunca são enviados. (fonte: CLIEX § Terminal Tool Configuration)
- `*_ALLOW_ALL_USERS` são "dev only"; `GATEWAY_ALLOW_ALL_USERS` default `false` = deny. `group_sessions_per_user: true` é o default seguro. (fonte: ENVDOC § Messaging; ENVEX; CLIEX § Session Continuity)
- API server: `API_SERVER_HOST` default `127.0.0.1`; key obrigatória mesmo em loopback; CORS restrito. Dashboard: basic auth não é adequado para internet pública; usar OAuth Nous ou OIDC; `trusted_proxies` sem wildcard nem `/0`. (fonte: ENVDOC § Messaging, § Web Dashboard & Hermes Desktop; CLIEX § Web Dashboard)
- Webhooks: `WEBHOOK_SECRET` (HMAC), `TELEGRAM_WEBHOOK_SECRET`, `WHATSAPP_CLOUD_APP_SECRET`, `MSGRAPH_WEBHOOK_CLIENT_STATE` (`openssl rand -hex 32`; restringir `MSGRAPH_WEBHOOK_ALLOWED_SOURCE_CIDRS`), `SMS_INSECURE_NO_SIGNATURE` nunca em produção. (fonte: ENVDOC § Messaging, § Microsoft Graph Webhook Listener)
- `HERMES_DESKTOP_CDP_PORT` (`9222`): qualquer um que alcance a porta executa código no renderer. (fonte: ENVDOC § Web Dashboard & Hermes Desktop)
- `HERMES_YOLO_MODE`, `HERMES_ALLOW_PRIVATE_URLS`, `HERMES_REDACT_SECRETS=false`, `HERMES_ENABLE_PROJECT_PLUGINS`, `subagent_auto_approve: true` reduzem proteções. Arquivos de instrução (`AGENTS.md`, `CLAUDE.md`, `SOUL.md`) pedem aprovação mesmo com `--yolo` (`security.protected_instruction_files: true`). Endpoints de cloud-metadata ficam bloqueados mesmo com `allow_private_urls: true`. (fonte: ENVDOC § Agent Behavior; CLIEX § Security, § Subagent Delegation)
- `privacy.redact_pii: false` por padrão. (fonte: CLIEX § Privacy)
- Prompt de STT é enviado ao provedor — não incluir segredos. (fonte: CLIEX § Voice Transcription)
- Backups `hermes update` (`quick`) incluem `.env` e `auth.json` em `state-snapshots/` — proteger esse diretório. (fonte: CLIEX § Update Behavior)

---

## 7. Lacunas e contradições

| # | Tema | `.env.example` | `cli-config.yaml.example` | Docs | 
|---|---|---|---|---|
| 1 | Imagem Docker do terminal | `TERMINAL_DOCKER_IMAGE=nikolaik/python-nodejs:python3.11-nodejs20` (com.) | `docker_image: "nousresearch/hermes-sandbox:desktop"` | default `nousresearch/hermes-sandbox:desktop` |
| 2 | Imagem Modal | `TERMINAL_MODAL_IMAGE=nikolaik/...` **descomentado** | `modal_image: "nousresearch/hermes-sandbox:desktop"` | sem default |
| 3 | Timeout de comando | `TERMINAL_TIMEOUT=60` **descomentado** | `terminal.timeout: 180` | sem default; qual vence entre env e YAML para `terminal.*`: não documentado (ENVEX só diz "Only override here if you need to force…") |
| 4 | Compressão | `CONTEXT_COMPRESSION_*` (com.), threshold `0.85`, `compression.summary_model` default `google/gemini-3-flash-preview` | `threshold: 0.50`, modelo em `auxiliary.compression` | config-only; `summary_model` migrado; threshold `0.50` |
| 5 | Human delay | `HERMES_HUMAN_DELAY_*` (com.) sob "RESPONSE PACING" | `human_delay:` | "No longer read" |
| 6 | Kimi base URL | default `https://api.kimi.com/coding/v1` para chaves `sk-kimi-`; Moonshot legado precisa override | — | default `https://api.moonshot.ai/v1` |
| 7 | MiniMax base URL | `https://api.minimax.io/v1`, CN `https://api.minimaxi.com/v1` | — | `https://api.minimax.io/anthropic`, `https://api.minimaxi.com/anthropic` |
| 8 | LM Studio URL | — | `http://127.0.0.1:1234/v1` | `http://localhost:1234/v1` |
| 9 | Telegram webhook secret | "Recommended for production" | — | **Required**; gateway recusa iniciar |
| 10 | Email | sem `EMAIL_AUTHSERV_ID` | — | `EMAIL_AUTHSERV_ID` obrigatório salvo `EMAIL_TRUST_FROM_HEADER=true` (esta última sem linha própria na tabela) |
| 11 | Key OpenAI p/ STT | `VOICE_TOOLS_OPENAI_KEY` | "Set … `GROQ_API_KEY`, `OPENAI_API_KEY`, or `MISTRAL_API_KEY`" | `VOICE_TOOLS_OPENAI_KEY` "preferred" |
| 12 | Discord allowlist | IDs "(or usernames)" | — | "user IDs" |
| 13 | Vars só no ENVEX (ausentes no ENVDOC) | `BROWSER_SESSION_TIMEOUT`, `BROWSERBASE_PROXIES`, `BROWSERBASE_ADVANCED_STEALTH`, `WEB_TOOLS_DEBUG`, `VISION_TOOLS_DEBUG`, `MOA_TOOLS_DEBUG`, `IMAGE_TOOLS_DEBUG`, `HYPERLIQUID_*`, `REDDIT_*`, `GITHUB_APP_*`, `STT_ELEVENLABS_MODEL`, `ELEVENLABS_STT_BASE_URL` | — | — |
| 14 | Vars só no CLIEX (ausentes no ENVDOC) | — | `HERMES_ROOM_LINK_URL`, `HERMES_TUI_SESSION_TTL_S` (6 h), `HERMES_RESTART_AFTER_TURN_TIMEOUT`, `HERMES_VERIFY_ON_STOP`, `HERMES_CONCURRENT_TOOL_TIMEOUT_S`, `MALLOC_ARENA_MAX`, `NOUS_API_KEY` (provider `nous-api`), `HERMES_DASHBOARD_PORTAL_URL`, `HERMES_DASHBOARD_OIDC_CLIENT_SECRET`, `BWS_ACCESS_TOKEN`, `OP_SERVICE_ACCOUNT_TOKEN`, `OSC7577_TOKEN` | — |
| 15 | Vars só em RCDOC/MSDOC (ausentes no ENVDOC) | — | — | `HERMES_MANAGED_DIR`, `GATEWAY_RELAY_IDP_TOKEN_URL/_CLIENT_ID/_CLIENT_SECRET/_SCOPE`, `HERMES_SHARED_AUTH_DIR`, `NOUS_PORTAL_BASE_URL`, `OPENAI_API_BASE` (exemplo do MSDOC; não listada no ENVDOC, que usa `OPENAI_BASE_URL`) |
| 16 | Cobertura homelab no ENVEX | ausentes: `API_SERVER_*`, `WEBHOOK_*`, `GATEWAY_ALLOWED_USERS`, `WHATSAPP_MODE`/`_GROUP_POLICY`, `TELEGRAM_WEBHOOK_HOST`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`/`_BASE_URL`, `LM_*`, `HERMES_HOME`, dashboard auth, timeouts | `platforms.api_server.extra.key` aparece só em comentário | listadas |
| 17 | Precedência env × config | "Only override here…" (env força) | cabeçalho: só env **secretas documentadas** vencem; `timeouts:` e `providers.*` vencem env legado | regra geral env>config (MSDOC), bridge com exceções (ENVDOC); não há tabela única |
| 18 | `vision` toolset | — | "requires OPENROUTER_API_KEY" | auxiliares `auto` usam OpenRouter → Nous → main endpoint (CLIEX § Auxiliary) — contradição interna do CLIEX |
| 19 | Presets de toolset | — | lista inclui `signal`, `teams`, `google_chat`; "Supported platform keys: cli, telegram, discord, whatsapp, slack, teams, google_chat" omite `signal`, que está no bloco ativo | — |
| 20 | Portas default compartilhadas | — | — | `LINE_PORT` e `MSGRAPH_WEBHOOK_PORT` = `8646`; `WECOM_CALLBACK_PORT` e `BLUEBUBBLES_WEBHOOK_PORT` = `8645` — comportamento em conflito não documentado |
| 21 | Defaults de Email/Slack/Discord gating | portas/intervalos só no ENVEX | `discord.require_mention: true` etc. só no CLIEX | ENVDOC sem defaults para várias (`DISCORD_REQUIRE_MENTION`, `EMAIL_*_PORT`) |
| 22 | `.env` vs restart | — | — | se editar `.env` exige restart do gateway: não documentado nessas fontes |
| 23 | Google Workspace (Gmail/Drive/Calendar como ferramenta) | — | — | não documentado nessas fontes (só Google Chat como plataforma e Gemini/Vertex como LLM) |
