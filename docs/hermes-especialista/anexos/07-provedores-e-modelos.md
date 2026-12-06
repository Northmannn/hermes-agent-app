# 07 — Provedores LLM, configuração de modelos, modelos locais, fallback e roteamento

Base: repositório `NousResearch/hermes-agent` @ `a58c96e` (2026-12-03), docs em `website/docs/`. Todos os caminhos de fonte abaixo são relativos a `website/docs/`. Comandos, IDs, chaves, variáveis, URLs e portas estão copiados literalmente.

---

## 1. Modelo mental

### 1.1 Onde a escolha de provedor + modelo vive

- `~/.hermes/config.yaml` é a **fonte única de verdade** para modelo, provedor e base URL. `LLM_MODEL` no `.env` foi **removido**; `OPENAI_BASE_URL` só é honrado para o provedor `openai-api`. Entradas antigas no `.env` são limpas no próximo `hermes setup`/migração. (fonte: integrations/providers.md § General Setup)
- Bloco `model:` típico gravado pelo dashboard/`hermes model`: `provider`, `default`, `base_url` (limpo ao trocar de provedor), `api_mode` (ex.: `chat_completions`). (fonte: user-guide/configuring-models.md § What gets written to `config.yaml`)
- Em instalação nova o config vem com `model: ""` (sentinela "não configurado"); o primeiro `hermes setup`/`hermes model` converte em mapeamento com `provider`, `default`, `base_url`, `api_mode`. (fonte: user-guide/configuring-models.md § `model:` schema — empty string vs. mapping)
- `default:` e `model:` são sinônimos dentro de `model:` (`model: { default: x }` ≡ `model: { model: x }`). (fonte: integrations/providers.md § Inference Providers, tip "Model key alias")
- Precedência de resolução em runtime: 1) pedido explícito CLI/runtime; 2) `config.yaml`; 3) variáveis de ambiente; 4) defaults do provedor/auto. Objetivo: um `export` velho no shell não sobrescreve silenciosamente o endpoint escolhido em `hermes model`. (fonte: developer-guide/provider-runtime.md § Resolution precedence)
- O resolvedor compartilhado (`hermes_cli/runtime_provider.py`, `hermes_cli/auth.py`, `hermes_cli/model_switch.py`, `agent/auxiliary_client.py`) é usado por CLI, gateway, cron, ACP e chamadas auxiliares; devolve `provider`, `api_mode`, `base_url`, `api_key`, `source` e metadados de expiração/refresh. Provedores são plugins em `plugins/model-providers/<name>/`; plugins do usuário em `$HERMES_HOME/plugins/model-providers/<name>/` sobrescrevem os empacotados. (fonte: developer-guide/provider-runtime.md § Provider Runtime Resolution / Output of runtime resolution)

### 1.2 `hermes model` vs `/model`

| Comando | Onde | Faz |
|---|---|---|
| `hermes model` | terminal, fora de sessão | assistente completo: adiciona provedor, roda OAuth, pede API key, configura endpoint; grava `model.provider` e `model.default`; depois pergunta reasoning effort (`minimal` … `ultra`, **Disable reasoning**, **Skip**) → `agent.reasoning_effort` |
| `/model` | dentro do chat | troca rápida **apenas** entre provedores/modelos já configurados; não roda OAuth nem pede chave |

Para adicionar provedor novo: sair (`Ctrl+C` ou `/quit`), rodar `hermes model`, abrir nova sessão. (fonte: integrations/providers.md § Two Commands for Model Management; user-guide/configuring-models.md § `hermes model` subcommand)

Variantes de `/model`: `/model gpt-5.4 --provider openrouter` (só sessão); `--global` (persiste no config.yaml e troca a sessão); `--once` (só o próximo turno, restaura depois, nada persiste); `/model custom:<modelo>`, `/model custom` (auto-detecta se só um modelo carregado), `/model custom:<nome>:<modelo>` para provedores custom nomeados; `/model --refresh` invalida cache de catálogos; `/model --runtime auto`. (fonte: user-guide/configuring-models.md § CLI slash command; integrations/providers.md § Switching Models with `/model`; reference/model-catalog.md § Per-provider model lists in the GUI picker; integrations/providers.md § OpenAI GPT-6.2 Astra and Sol)

Inspeção: `hermes config get model --json` e `hermes status`. (fonte: user-guide/configuring-models.md § `hermes model` subcommand)

Quando a mudança vale: CLI → próxima invocação de `hermes chat`; gateway → próxima sessão **nova** (forçar com `hermes gateway restart`); aba de chat do dashboard → próximo PTY. (fonte: user-guide/configuring-models.md § When does it take effect?)

### 1.3 Modelo principal vs modelos auxiliares

- **Main model**: todo turno, loop de tool calls e resposta. **Auxiliary models**: tarefas laterais — compressão de contexto, visão, approval scoring, título de sessão, `/review`, voice chat, etc.; cada uma tem slot próprio. (fonte: user-guide/configuring-models.md § Configuring Models)
- Slots listados: Title Gen (`auxiliary.title_generation`, opção `prefer_fast_model: true`), Vision (`auxiliary.vision`), Compression (`auxiliary.compression`), Approval (`auxiliary.approval`, para `approval_mode: smart`), Review (`auxiliary.review`), MCP (`auxiliary.mcp`), Voice Chat, Triage Specifier (`auxiliary.triage_specifier`), Kanban Decomposer, Profile Describer, Curator. Plugins podem registrar mais. (fonte: user-guide/configuring-models.md § Common override patterns; user-guide/features/fallback-providers.md § Tasks with Independent Provider Resolution)
- Default de todo slot: `provider: auto`, `model: ''` → usa o **modelo principal**; se indisponível/erro de capacidade: `auxiliary.<task>.fallback_chain` → `fallback_providers`/`fallback_model` → **pula a tarefa com warning**. Nunca adivinha outro provedor logado. A cadeia de descoberta embutida só roda quando **nenhum** provedor principal está selecionado (`model.provider: auto` ou vazio). (fonte: user-guide/configuring-models.md § Setting auxiliary models; user-guide/features/fallback-providers.md § Auto-Detection Chain)
- Cadeia embutida de texto: `OpenRouter → Nous Portal → Custom endpoint → Codex OAuth → API-key providers (z.ai, Kimi, MiniMax, Xiaomi MiMo, Hugging Face, Anthropic) → give up`. Visão: `Main provider (if vision-capable) → OpenRouter → Nous Portal → Codex OAuth → Anthropic → Custom endpoint → give up`. (fonte: user-guide/features/fallback-providers.md § Auto-Detection Chain)
- Compressão sem provedor disponível: descarta turnos do meio sem gerar resumo (não derruba a sessão). (fonte: user-guide/features/fallback-providers.md § Context Compression Fallback)
- Cada tarefa auxiliar pode ter `reasoning_effort` próprio (`auxiliary.<task>.reasoning_effort` ou `delegation.reasoning_effort`), configurável em `hermes model` → **Configure auxiliary models...**. (fonte: user-guide/configuring-models.md § `hermes model` subcommand)

### 1.4 Resolução de credenciais

- **API key**: variável no `~/.hermes/.env` (ex.: `OPENROUTER_API_KEY`). Cada chave fica escopada ao host do provedor: `OPENROUTER_API_KEY` só vai para `openrouter.ai`; `AI_GATEWAY_API_KEY` só para `ai-gateway.vercel.sh`; `OPENAI_API_KEY` só para `*.openai.com`, `*.openai.azure.com` ou o `OPENAI_BASE_URL` pareado. (fonte: developer-guide/provider-runtime.md § OpenRouter, AI Gateway, and custom OpenAI-compatible base URLs)
- **OAuth**: tokens em `~/.hermes/auth.json` (Nous, Codex, xAI, MiniMax). Anthropic OAuth prefere o credential store do próprio Claude Code (refreshable) em vez de copiar token no `.env`. (fonte: integrations/providers.md § Anthropic (Native); integrations/nous-portal.md § Configuration reference)
- **Credential pool**: `hermes auth add <provider>` adiciona chaves ao pool; pools giram entre várias chaves do **mesmo** provedor e são tentados antes do fallback cross-provider. Detalhes do pool estão em `user-guide/features/credential-pools.md` (fora desta fatia — não lido). (fonte: user-guide/features/fallback-providers.md § Fallback Providers; integrations/providers.md § Inference Providers)
- **Anthropic**: sem credencial de env explícita, grants OAuth do próprio Hermes no pool têm precedência sobre login emprestado do Claude Code; login emprestado é fallback, a menos que `auth.adopt_external_logins: false`. Manual `ANTHROPIC_TOKEN` / `CLAUDE_CODE_OAUTH_TOKEN` funcionam como override explícito; Hermes faz preflight de refresh antes de chamadas Messages e tenta 1x de novo após 401 reconstruindo o cliente. (fonte: integrations/providers.md § Anthropic (Native); developer-guide/provider-runtime.md § Native Anthropic path)
- **`key_cmd`** (provedor nomeado): comando que imprime token (bare ou JSON com `access_token`, `expires_in`/`expiry`/`expiresOn`), cacheado até pouco antes de expirar. Precedência: `--api-key` > `key_cmd` > `api_key`/`key_env`. Vale para turno principal e tarefas auxiliares. Diferente de `secrets.command` (roda uma vez no startup). (fonte: integrations/providers.md § Command-minted credentials (`key_cmd`))
- Aliases (`model_aliases:`) sem chave resolvem a chave pelo **host** do alias (ex.: `OLLAMA_API_KEY` para `ollama.com`, `DEEPSEEK_API_KEY` para `api.deepseek.com`), nunca herdam do provedor ativo anterior. (fonte: user-guide/configuring-models.md § Custom aliases)
- Entrada em `providers:` com nome de built-in (`openrouter:`, `deepseek:` …) e `api`/`base_url` próprio **substitui** o built-in (vira `custom:openrouter`); sem chave declarada, só recebe a chave do built-in se o endereço for o host do próprio built-in. (fonte: integrations/providers.md § Named Custom Providers)

### 1.5 Como o context length é determinado

Cadeia (maior prioridade primeiro) (fonte: integrations/providers.md § Context Length Detection):
1. `model.context_length` — **pin** explícito; mostrado como `(pinned)`; warning no startup se discordar do provedor; **descartado automaticamente ao trocar modelo, provedor ou base URL**.
2. `providers.<name>.models.<id>.context_length`
3. Cache persistente
4. `/models` do endpoint (local/custom)
5. Anthropic `/v1/models` (`max_input_tokens`, só API key)
6. API do OpenRouter
7. Nous Portal (suffix-match contra metadados OpenRouter)
8. models.dev
9. Defaults por família (128K)

- `context_length` = janela total (entrada+saída). Hermes **não lê mais** `model.max_tokens`, `HERMES_MAX_TOKENS`, caps de saída de provedor nem `model_overrides.*.*.max_output_tokens` — remover. Endpoints custom não recebem cap automático; vale o default do servidor. Loop de repetição é cortado em ~130.000 caracteres com aviso "Repetition Detected". (fonte: integrations/providers.md § Context Length Detection)
- `hermes model` pergunta context length ao configurar custom endpoint (em branco = auto). (fonte: idem)
- Bedrock sem informação: fallback 128.000 com WARNING e rótulo `fallback`; corrigir com `model.context_length` ou `model_overrides.bedrock.<model id>.context_window`. (fonte: guides/aws-bedrock.md § Context-window probing)
- `catalog_provider:` num provedor nomeado herda metadados (janela, saída, visão, reasoning) de um provedor catalogado. (fonte: integrations/providers.md § Named Custom Providers)

### 1.6 Fallback e provider routing (resumo)

- **Três camadas**: credential pools (mesmo provedor, tentado primeiro) → fallback do modelo primário (outro provider:model) → fallback de tarefas auxiliares. (fonte: user-guide/features/fallback-providers.md § Fallback Providers)
- **Provider routing** (`provider_routing:`) só afeta quais sub-provedores **por trás do OpenRouter** atendem; ignorado no Nous Portal e em conexões diretas. Fallback troca para outro provedor inteiro. (fonte: user-guide/features/provider-routing.md § Provider Routing / Default Behavior)

---

## 2. Procedimentos

### 2.1 OpenRouter
```bash
# opção A: chave
echo "OPENROUTER_API_KEY=..." >> ~/.hermes/.env
hermes model    # escolher OpenRouter
# opção B: OAuth PKCE (grava uma key no credential pool)
hermes auth add openrouter --type oauth
```
(fonte: integrations/providers.md § Inference Providers). Via SSH, o OAuth do OpenRouter muda para fluxo headless e pede para colar o código mostrado no navegador — sem túnel. (fonte: guides/oauth-over-ssh.md § Which Providers Need This). Roteamento: ver §3.4. Pareto router: `model.model: openrouter/pareto-code` + `openrouter.min_coding_score: 0.65` (0.0–1.0; só enviado nesse modelo). (fonte: integrations/providers.md § OpenRouter Pareto Code Router)

### 2.2 Anthropic
```bash
export ANTHROPIC_API_KEY=***                     # pay-per-token
hermes chat --provider anthropic --model claude-sonnet-4-6
hermes model                                     # OAuth (Claude Max + extra usage)
export ANTHROPIC_TOKEN=***                       # setup-token manual (legado)
hermes chat --provider anthropic                 # auto-detecta credenciais do Claude Code
```
```yaml
model:
  provider: "anthropic"
  default: "claude-sonnet-4-6"
```
Aliases: `--provider claude`, `--provider claude-code`. OAuth também via `hermes auth add anthropic --type oauth`. Sobre SSH: fluxo "paste-the-code", sem túnel. (fonte: integrations/providers.md § Anthropic (Native); guides/oauth-over-ssh.md § Which Providers Need This)

### 2.3 OpenAI API e OpenAI Codex (assinatura ChatGPT)
- API direta: `OPENAI_API_KEY` no `.env`, provider `openai-api`, `OPENAI_BASE_URL` opcional. Sem modelo configurado, default `gpt-6.2-sol`. (fonte: integrations/providers.md § Inference Providers; § OpenAI GPT-6.2 Astra and Sol)
- Codex: `hermes model` → **ChatGPT or Codex Subscription**. Default é **device code** (abrir URL, digitar código). Alternativa PKCE no navegador: `hermes auth add openai-codex --browser` ou `auth.codex_login_flow: browser` — callback fixo `http://localhost:1455/auth/callback`; via SSH precisa de `ssh -N -L 1455:127.0.0.1:1455 user@host`; se 1455 ocupada, cai para device code. Credenciais em `~/.hermes/auth.json`; pode importar `~/.codex/auth.json`; não precisa da Codex CLI. Adoção automática do login da Codex CLI controlada por `auth.adopt_external_logins`. (fonte: integrations/providers.md § Nous Portal, info "Codex Note")
- Codex usa `api_mode = codex_responses`. Fallback offline de modelo: `gpt-6-sol`. (fonte: developer-guide/provider-runtime.md § OpenAI Codex path; integrations/providers.md § OpenAI GPT-6.2 Astra and Sol)

### 2.4 Google Gemini (AI Studio, chave)
```bash
echo "GOOGLE_API_KEY=..." >> ~/.hermes/.env     # ou GEMINI_API_KEY
hermes model   # More providers... → Google AI Studio
```
```yaml
model:
  default: gemini-3.7-flash
  provider: gemini
  base_url: https://generativelanguage.googleapis.com/v1beta
```
Usar IDs nativos (`gemini-3.7-flash`), não `google/...`. Preferir endpoint nativo, não `/v1beta/openai/`. Gemini 3+ vai pela Interactions API (`providers.gemini.gemini_api: interactions|generate_content|auto`). Chave Vertex express (`AQ.`…) exige `GEMINI_BASE_URL=https://aiplatform.googleapis.com` — não há mais reroute automático. Projeto GCP com billing recomendado. (fonte: guides/google-gemini.md § Quick Start / Prefer the Native Endpoint / Interactions API / Vertex AI Express Mode Keys)

**Vertex AI (OAuth2, sem API key)**: `VERTEX_CREDENTIALS_PATH` (ou `GOOGLE_APPLICATION_CREDENTIALS`, ou ADC via `gcloud auth application-default login`) no `.env`; `model.provider: vertex`, IDs com prefixo `google/`; `vertex.project_id`, `vertex.region: global` (obrigatório para Gemini 3.x/4); `VERTEX_PROJECT_ID`/`VERTEX_REGION` sobrescrevem. Token ~1h, auto-refresh quando faltam 5 min, re-mint em 401. Papel `roles/aiplatform.user`. (fonte: guides/google-vertex.md § Quick Start / Configuration / How authentication works)

### 2.5 Nous Portal
```bash
hermes setup --portal    # instalação nova: OAuth + provider + Tool Gateway
hermes model             # instalação existente → "Nous Portal"
hermes portal            # alias de `hermes auth add nous --type oauth`
hermes portal info       # status (alias: hermes portal status)
hermes portal tools
hermes auth add nous     # re-login após quarantine
hermes auth logout nous
```
Config resultante:
```yaml
model:
  provider: nous
  default: anthropic/claude-sonnet-4.6
  base_url: https://inference-api.nousresearch.com/v1
```
Drift: `hermes config set model.provider nous`. Trocar default: `hermes config set model.default anthropic/claude-sonnet-4.6`. Não usar Hermes-4-70B/405B para agente (não tunados para tool calling). (fonte: integrations/nous-portal.md § Setup / Configuration reference / A note on Hermes 4; guides/run-hermes-with-nous-portal.md § 2–5, Troubleshooting)

`nous.anthropic_wire: chat` (default) | `native` | `auto` — escolhe wire para `anthropic/*` no Portal; `native` re-escreve cache em 14–20% das chamadas concorrentes, por isso default é `chat`. (fonte: user-guide/configuring-models.md § Nous Portal: which wire carries Claude)

### 2.6 Endpoint custom OpenAI-compatível
```bash
hermes model   # "Custom endpoint (self-hosted / VLLM / etc.)" → base URL, API key, modelo, context length, API mode
```
```yaml
model:
  default: your-model-name
  provider: custom
  base_url: http://localhost:8000/v1
  api_key: your-key-or-leave-empty-for-local
  # key_env: MY_PROVIDER_API_KEY
```
Provedores nomeados:
```yaml
providers:
  local:
    api: http://localhost:8080/v1          # sem chave → "no-key-required"
  work:
    api: https://gpu-server.internal.corp/v1
    key_env: CORP_API_KEY
    transport: chat_completions            # chat_completions | anthropic_messages | codex_responses
model:
  provider: custom:work
  default: llama3
```
Troca: `/model custom:work:llama3`. Formato legado `custom_providers:` (lista) ainda lido; `hermes update` migra (config v12; `model`→`default_model`, `api_mode`→`transport`). (fonte: integrations/providers.md § General Setup / Named Custom Providers / Cookbook)

### 2.7 Ollama (local)
```bash
ollama pull qwen2.5-coder:32b
OLLAMA_CONTEXT_LENGTH=64000 ollama serve          # porta 11434
# systemd:
sudo systemctl edit ollama.service                # Environment="OLLAMA_CONTEXT_LENGTH=64000"
sudo systemctl daemon-reload && sudo systemctl restart ollama
# ou Modelfile:
echo -e "FROM qwen2.5-coder:32b\nPARAMETER num_ctx 64000" > Modelfile
ollama create qwen2.5-coder-64k -f Modelfile
ollama ps                                          # coluna CONTEXT
```
```yaml
model:
  default: qwen2.5-coder:32b
  provider: custom
  base_url: http://localhost:11434/v1
  context_length: 64000
```
(fonte: integrations/providers.md § Ollama — Local Models, Zero Config). Manter carregado para gateway: `OLLAMA_KEEP_ALIVE=24h` em `/etc/systemd/system/ollama.service.d/override.conf` (default descarrega após 5 min). Testar: `curl http://localhost:11434/api/tags`. Se usar `--provider ollama`, declarar `providers.ollama.base_url: "http://localhost:11434/v1"`. (fonte: guides/local-ollama-setup.md § Step 1 / Step 6 / Troubleshooting)

Ollama Cloud é provedor de primeira classe: `ollama-cloud`, `OLLAMA_API_KEY`, catálogo de `ollama.com/v1/models` (cache 1h), preservar `model:tag`. (fonte: integrations/providers.md § Ollama Cloud)

### 2.8 LM Studio, llama.cpp, vLLM, SGLang

- **LM Studio**: `lms server start` (porta 1234); `lms load qwen2.5-coder --context-length 64000` (`--estimate-only` para checar). `hermes model` → **LM Studio** → Enter para `http://localhost:1234/v1`; `LM_API_KEY` se auth ligada. `hermes config set model.lmstudio_load_mode jit` (ou `explicit`, default). Tool calling desde 0.3.6. (fonte: integrations/providers.md § LM Studio)
- **llama.cpp**: `./build/bin/llama-server --jinja -fa -c 64000 -ngl 99 -m models/<modelo>.gguf --port 8080 --host 0.0.0.0`; Hermes → Custom endpoint `http://localhost:8080/v1`. `--jinja` obrigatório para tools; verificar `http://localhost:8080/props` (campo `chat_template`). (fonte: integrations/providers.md § llama.cpp / llama-server)
- **Runtime gerenciado (`llamacpp`)**: `hermes model` → **Local models** (instala engine fixada, baixa modelo, sobe servidor, define default). Config `local_runtime.enabled`, `local_runtime.backend: auto|cuda|metal|vulkan|hip|cpu`, `local_runtime.detect_ports: [8081]` (probe default só `:8080`); `model.provider: llamacpp`; servidor próprio via `providers.llamacpp.base_url: http://127.0.0.1:8081/v1`. Linux CUDA exige driver CUDA 13; senão Vulkan. (fonte: user-guide/local-models.md § Getting started / Configuration / Requirements and limits)
- **vLLM**: `vllm serve meta-llama/Llama-3.1-70B-Instruct --port 8000 --max-model-len 65536 --tensor-parallel-size 2 --enable-auto-tool-choice --tool-call-parser hermes`; Hermes → `http://localhost:8000/v1`. (fonte: integrations/providers.md § vLLM)
- **SGLang**: `python -m sglang.launch_server --model ... --port 30000 --context-length 65536 --tp 2 --tool-call-parser qwen`; Hermes → `http://localhost:30000/v1`. (fonte: integrations/providers.md § SGLang)
- **LiteLLM** (porta 4000), **ClawRouter** (`npx @blockrun/clawrouter`, porta 8402, modelo `blockrun/auto`, pagamento USDC). (fonte: integrations/providers.md § LiteLLM Proxy / ClawRouter)

### 2.9 Configurar fallbacks
```bash
hermes fallback            # gerenciador interativo (add | list/ls | remove/rm | clear | check)
hermes fallback check      # estático: resolve entradas e credenciais
hermes fallback check --live [--json]   # 1 requisição mínima por entrada; exit 1 se alguma não pronta
hermes -p <profile> fallback check
```
```yaml
fallback_providers:
  - provider: openrouter
    model: anthropic/claude-sonnet-4
  - provider: custom
    model: llama-3.1-70b
    base_url: http://localhost:8000/v1
    key_env: LOCAL_API_KEY
fallback:
  min_switch_reset_seconds: 120   # default 0 = sempre troca
```
Cada entrada exige `provider` **e** `model` (senão ignorada). `fallback_model:` (singular) é legado; `fallback_providers` vence quando ambos existem. Sem variáveis de ambiente para a cadeia — só config ou `hermes fallback`. (fonte: user-guide/features/fallback-providers.md § Configuration / Checking the chain / Custom Endpoint Fallback)

Fallback por tarefa auxiliar: `auxiliary.<task>.fallback_chain` (cada item: `provider` obrigatório; `model`, `base_url`, `api_key`, `timeout` opcionais). (fonte: user-guide/features/fallback-providers.md § Optional: per-task fallback chain)

### 2.10 OAuth em servidor headless via SSH

| Provedor | Fluxo / porta | Túnel? |
|---|---|---|
| `xai-oauth` | device code | Não — `hermes auth add xai-oauth --no-browser`, abrir URL em qualquer navegador |
| `anthropic` | paste-the-code | Não |
| `openai-codex` | device code (default); `1455` com `--browser` | Só no fluxo PKCE opt-in: `ssh -N -L 1455:127.0.0.1:1455 user@host` |
| `minimax`, `nous-portal` | device code | Não (segundo esta tabela — ver §7) |
| `openrouter` (`--type oauth`) | porta do SO, local | Não — headless, colar código |
| MCP `auth: oauth` | porta auto | Sim (ou colar redirect URL); usar `hermes mcp login <server>` |
| Spotify | `43827` | Sim |

(fonte: guides/oauth-over-ssh.md § Which Providers Need This)

Túnel genérico: `ssh -N -L <port>:127.0.0.1:<port> user@remote-host`; com bastion: `ssh -N -L 43827:127.0.0.1:43827 -J jump-user@jump-host user@final-host`. Com mosh/tmux abrir uma sessão SSH comum só para o `-L`. ControlMaster: `ssh -O exit user@remote-host` e refazer. (fonte: guides/oauth-over-ssh.md § Step-by-step / Mosh, tmux, ssh ControlMaster)

**Crítico para gateway/systemd**: tokens são gravados no `~/.hermes/auth.json` do **usuário Linux que rodou** `hermes auth add`. Se o serviço roda como outro usuário (`root`, `hermes`), autenticar como ele: `sudo -u hermes -i`. (fonte: guides/oauth-over-ssh.md § Tokens land in the wrong `~/.hermes`)

Nous Portal remoto (guia): `ssh -N -L 8642:127.0.0.1:8642 user@remote-host` + `hermes setup --portal`, ou device code `hermes auth add nous --type oauth` (Cloud Shell, Codespaces, EC2 Instance Connect) e depois `hermes setup --portal`. (fonte: guides/run-hermes-with-nous-portal.md § What if I'm SSH'd into a server?)

MiniMax remoto: `hermes auth add minimax-oauth --no-browser` (imprime URL + user code). (fonte: guides/minimax-oauth.md § Remote / headless sessions)

---

## 3. Parâmetros

### 3.1 Tabela de provedores

Legenda: env = em `~/.hermes/.env`. "—" = não documentado nas fontes desta fatia.

| Provider id (aliases) | Auth | Env var(s) | Base URL / endpoint | Notas |
|---|---|---|---|---|
| `nous` | OAuth (device code/browser) | — (refresh token em `auth.json`) | `https://inference-api.nousresearch.com/v1` | Recomendado; 300+ modelos; JWT `inference:invoke`; header `client=hermes-client-v<version>`; ignora `provider_routing` |
| `openrouter` | API key ou OAuth PKCE (pool) | `OPENROUTER_API_KEY` | — | `provider_routing`; sufixos `:nitro`, `:floor` |
| `openai-codex` (aux: `codex`) | OAuth ChatGPT (device code; `--browser` PKCE porta 1455) | — | — | `codex_responses` |
| `openai-api` | API key | `OPENAI_API_KEY`, `OPENAI_BASE_URL` | — | default `gpt-6.2-sol` |
| `anthropic` (`claude`, `claude-code`) | API key, OAuth (Max + extra usage), setup-token | `ANTHROPIC_API_KEY`, `ANTHROPIC_TOKEN`, `CLAUDE_CODE_OAUTH_TOKEN` | — | `anthropic_messages` |
| `gemini` (fallback aceita `google`, `google-gemini`, `google-ai-studio`) | API key | `GOOGLE_API_KEY` / `GEMINI_API_KEY`, `GEMINI_BASE_URL` | `https://generativelanguage.googleapis.com/v1beta` | nativo, não OpenAI-compat |
| `vertex` | OAuth2 (SA JSON / ADC) | `VERTEX_CREDENTIALS_PATH`, `GOOGLE_APPLICATION_CREDENTIALS`, `VERTEX_PROJECT_ID`, `VERTEX_REGION` | `https://aiplatform.googleapis.com/v1beta1/projects/{project}/locations/{region}/endpoints/openapi` | prefixo `google/`; `region: global` |
| `bedrock` | cadeia boto3 / bearer | `AWS_BEARER_TOKEN_BEDROCK`, `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, `AWS_PROFILE`, `AWS_REGION`, `AWS_DEFAULT_REGION`, `BEDROCK_BASE_URL` | `https://bedrock-runtime.<region>.amazonaws.com`; Mantle `bedrock-mantle.<region>.api.aws/openai/v1` | região default `us-east-1`; usar IDs `us.`/`global.` |
| `azure-foundry` | API key ou Entra ID | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_BASE_URL`, `AZURE_*` | `https://<resource>.openai.azure.com/openai/v1`, `https://<resource>.services.ai.azure.com/anthropic` | `model.auth_mode: entra_id`; scope `https://ai.azure.com/.default` |
| `xai` (`grok`) | API key | `XAI_API_KEY`, `XAI_BASE_URL` | `https://api.x.ai/v1` | Responses (`codex_responses`); header `x-grok-conv-id` automático |
| `xai-oauth` (`grok-oauth`, `x-ai-oauth`, `xai-grok-oauth`) | OAuth device code | — (`XAI_API_KEY` não usado) | `https://api.x.ai/v1`; auth `https://accounts.x.ai` | default `grok-4.6`; 403 por tier |
| `minimax` / `minimax-cn` | API key | `MINIMAX_API_KEY`, `MINIMAX_BASE_URL` / `MINIMAX_CN_API_KEY`, `MINIMAX_CN_BASE_URL` | CN: `https://api.minimaxi.com/anthropic` | — |
| `minimax-oauth` (`minimax-portal`, `minimax-global`, `minimax_oauth`) | OAuth | — (ignora `MINIMAX_API_KEY`) | `https://api.minimax.io/anthropic` | `MiniMax-M2.7`, `-highspeed`; 200K ctx |
| `zai` | API key | `GLM_API_KEY`, `GLM_BASE_URL` | auto-detectado e cacheado | — |
| `kimi-coding` / `kimi-coding-cn` (`kimi-cn`, `moonshot-cn`) | API key | `KIMI_API_KEY`, `KIMI_BASE_URL` / `KIMI_CN_API_KEY` | api.moonshot.ai / api.moonshot.cn | — |
| `alibaba` / `alibaba-cn` | API key | `DASHSCOPE_API_KEY`, `DASHSCOPE_BASE_URL` | — | Qwen Cloud |
| `alibaba-coding-plan` (`alibaba_coding`) / `-cn` | API key | `ALIBABA_CODING_PLAN_API_KEY` (→`DASHSCOPE_API_KEY`) / `ALIBABA_CODING_PLAN_CN_API_KEY` | `https://coding-intl.dashscope.aliyuncs.com/v1` / `https://coding.dashscope.aliyuncs.com/v1` | SKU separado |
| `alibaba-token-plan` / `-cn` | API key | `ALIBABA_TOKEN_PLAN_API_KEY` / `ALIBABA_TOKEN_PLAN_CN_API_KEY` | — | — |
| `qwen-oauth` | OAuth (descontinuado 2026-04-15) | `HERMES_QWEN_BASE_URL` | `https://portal.qwen.ai/v1` | só token existente em `~/.qwen/oauth_creds.json` |
| `deepseek` | API key | `DEEPSEEK_API_KEY` | — | — |
| `huggingface` (`hf`) | token | `HF_TOKEN`, `HF_BASE_URL` | `router.huggingface.co/v1` | permissão "Make calls to Inference Providers"; sufixos `:fastest`, `:cheapest`, `:provider_name` |
| `nvidia` | API key | `NVIDIA_API_KEY`, `NVIDIA_BASE_URL` | build.nvidia.com; local ex. `http://localhost:8000/v1` | `local-no-auth` como placeholder |
| `ollama-cloud` | API key | `OLLAMA_API_KEY` | `ollama.com/v1` | — |
| `lmstudio` | opcional | `LM_API_KEY`, `LM_BASE_URL` | `http://localhost:1234/v1` | `model.lmstudio_load_mode` |
| `llamacpp` (`llama.cpp`, `llama-cpp`) | nenhuma | — | `:8080` gerenciado | runtime gerenciado |
| `custom` / `custom:<nome>` | `api_key` / `key_env` / `key_cmd` | `CUSTOM_BASE_URL` (citado só como referência a #15103) | o que for declarado | — |
| `fireworks` (`fireworks-ai`, `fw`) | API key | `FIREWORKS_API_KEY` | `https://api.fireworks.ai/inference/v1` | mudar URL via `model.base_url`, não `.env` |
| `novita` (`novita-ai`) | API key | `NOVITA_API_KEY`, `NOVITA_BASE_URL` | `https://api.novita.ai/openai/v1` | — |
| `router` (`ramp-router`, `ramp`, `router.com`) | API key | `RAMP_ROUTER_API_KEY` | — | Responses-native |
| `ai-gateway` | API key | `AI_GATEWAY_API_KEY` | `ai-gateway.vercel.sh` | filtra modelos com tool-use |
| `arcee` (`arcee-ai`, `arceeai`) | API key | `ARCEEAI_API_KEY` | — | — |
| `gmi` (`gmi-cloud`, `gmicloud`) | API key | `GMI_API_KEY`, `GMI_BASE_URL` | `https://api.gmi-serving.com/v1` | — |
| `nebius-token-factory` (`nebius`, `nebius-tf`, `tokenfactory`) | API key | `NEBIUS_API_KEY` | — | — |
| `actual` (`actual-computer`, `actualcomputer`, `aci`) | key (relay) / nenhuma (loopback) | `ACTUAL_API_KEY`, `ACTUAL_BASE_URL` (legado) | `https://api.actual.inc`; local `http://127.0.0.1:8080/v1` | sempre chat completions |
| `stepfun` | API key | `STEPFUN_API_KEY`, `STEPFUN_BASE_URL` | `https://api.stepfun.com/v1` | — |
| `xiaomi` (`mimo`, `xiaomi-mimo`) | API key | `XIAOMI_API_KEY`, `XIAOMI_BASE_URL` | — | — |
| `tencent-tokenhub` (`tencent`, `tokenhub`, `tencentmaas`) | API key | `TOKENHUB_API_KEY`, `TOKENHUB_BASE_URL` | — | — |
| `tencent-tokenplan` (`tokenplan`, `tencent-lkeap`) | API key | `TOKENPLAN_API_KEY` | — | Anthropic Messages |
| `kilocode` | API key | `KILOCODE_API_KEY` | — | — |
| `opencode-zen` / `opencode-go` | API key | `OPENCODE_ZEN_API_KEY` / `OPENCODE_GO_API_KEY` | `opencode.ai` `/zen/v1` / `/zen/go/v1` | header `x-opencode-session` |
| `commandcode` (`commandcode-chat`), `commandcode-anthropic` (`commandcode-claude`) | API key | `COMMANDCODE_API_KEY` | — | não funciona no plano Go de $1 |
| `meta-ai` | API key | `MODEL_API_KEY`, `META_BASE_URL` | — | tiers `-contributor` treinam com seus dados |
| `deepinfra` | API key | `DEEPINFRA_API_KEY` | — | `reasoning_effort` bidirecional |
| `upstage` (`solar`) | API key | `UPSTAGE_API_KEY`, `UPSTAGE_BASE_URL` | — | só na tabela de fallback |
| `copilot`, `copilot-acp` | plugin labs `github-copilot` | `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, `GITHUB_TOKEN` | — | `hermes plugins install github-copilot`; `hermes auth add copilot` |
| `moa` (só fallback) | preset MoA | — | — | roda o preset inteiro |

(fontes: integrations/providers.md § Inference Providers, § First-Class API-Key Providers, § Ollama Cloud, § DeepInfra, § AWS Bedrock, § Google Vertex AI, § Qwen Portal (OAuth), § Alibaba Cloud (Coding Plan), § MiniMax (OAuth), § NVIDIA NIM, § GMI Cloud, § Actual Computer, § StepFun, § Hugging Face Inference Providers, § GitHub Copilot (labs plugin), § NovitaAI; user-guide/features/fallback-providers.md § Supported Providers; guides/xai-grok-oauth.md § Overview; guides/minimax-oauth.md § Overview / Region endpoints; guides/google-vertex.md § How authentication works; guides/aws-bedrock.md § Configuration / Troubleshooting; guides/azure-foundry.md § Environment variables; developer-guide/provider-runtime.md § OpenRouter, AI Gateway…)

Provedores OpenAI-compatíveis via custom (sem id próprio): Together `https://api.together.xyz/v1`, Groq `https://api.groq.com/openai/v1`, DeepSeek `https://api.deepseek.com/v1`, Cerebras `https://api.cerebras.ai/v1`, Mistral `https://api.mistral.ai/v1`, OpenAI `https://api.openai.com/v1`, Azure OpenAI `https://YOUR.openai.azure.com/`, LocalAI `http://localhost:8080/v1`, Jan `http://localhost:1337/v1`, Perplexity `https://api.perplexity.ai`. (fonte: integrations/providers.md § Other Compatible Providers / Cookbook)

Portas locais padrão: Ollama `11434`, vLLM `8000`, SGLang `30000`, llama-server `8080`, LM Studio `1234`, omlx `8000`, LiteLLM `4000`, ClawRouter `8402`, proxy de assinatura `8645`. (fonte: integrations/providers.md § Windows Firewall / LiteLLM / ClawRouter; guides/local-llm-on-mac.md § Option B; user-guide/features/subscription-proxy.md § Start the proxy)

### 3.2 Chaves de config relacionadas a modelo

| Chave | Default | Efeito | Fonte |
|---|---|---|---|
| `model.provider` | `""` em install novo | provedor principal | configuring-models.md § `model:` schema |
| `model.default` (≡ `model.model`) | — | ID do modelo | providers.md § Inference Providers |
| `model.base_url` | `''` (limpo ao trocar provedor) | endpoint | configuring-models.md § What gets written |
| `model.api_mode` | `chat_completions` | `chat_completions` / `anthropic_messages` / `codex_responses` (`responses` aceito no Azure) | configuring-models.md; azure-foundry.md § OpenAI-style endpoints |
| `model.api_key` / `model.key_env` | — | credencial do endpoint custom | providers.md § General Setup |
| `model.context_length` | auto | pin da janela total; cai ao trocar modelo/provedor/URL | providers.md § Context Length Detection |
| `model.ollama_num_ctx` | auto (só auto-detecção usa `/api/show` do Ollama) | janela real servida por qualquer endpoint local (≥64K) | providers.md § Model seems to forget context |
| `model.supports_vision` | — | envia imagens nativamente em vez de `vision_analyze` | providers.md § Named Custom Providers |
| `model.lmstudio_load_mode` | `explicit` | `jit` deixa LM Studio carregar/evict | providers.md § LM Studio |
| `model.switch_context_confirm_tokens` | `100000` | pede confirmação para `/model` com contexto grande; `0` desliga | configuring-models.md § Mid-session switches |
| `model.aliases.<n>` / `model_aliases:` | — | atalhos para `/model <alias>` (`model_aliases` vence) | configuring-models.md § Custom aliases |
| `model.auth_mode: entra_id`, `model.entra.scope` | scope `https://ai.azure.com/.default` | Azure keyless | azure-foundry.md § Configuration written |
| `model.codex_bin` | — | binário do Codex app-server | providers.md § OpenAI GPT-6.2 |
| `agent.reasoning_effort` | não setado; em `chat_completions` custom vai `medium` | nível de raciocínio (`minimal`…`ultra`, `none`); `ultra` vira `max` em custom | providers.md § Named Custom Providers (Reasoning effort) |
| `agent.reasoning_overrides` | — | effort por modelo (re-resolvido no fallback) | fallback-providers.md § When Fallback Triggers |
| `agent.service_tier` | `normal` | `normal` / `fast` / `ultrafast` | configuring-models.md § Subscription speed |
| `agent.image_input_mode` | — | `auto`/`native` para imagens | providers.md § Inference Providers |
| `model_overrides.<prov>.<model>.{max_tokens_param, system_role, prompt_cache_key, stream_usage, unsupported_params, context_window, supports_vision, supports_reasoning}` | — | forma da requisição / metadados | providers.md § Named Custom Providers |
| `providers.<n>.{api, key_env, api_key, key_cmd, transport, default_model, models, context_length, discover_models (true), extra_body, extra_headers, session_affinity_header, ssl_ca_cert, ssl_verify, catalog_provider, enabled, request_timeout_seconds, capabilities}` | — | endpoint nomeado | providers.md § Named Custom Providers; configuring-models.md § Per-provider request options; fallback-providers.md § Checking the chain |
| `providers.<n>.models.<id>.{prompt_caching, answer_in_reasoning}` | — | cache markers / resposta no campo reasoning | configuring-models.md § Per-provider request options |
| `providers.gemini.gemini_api` | `auto` | `interactions` / `generate_content` | google-gemini.md § Interactions API |
| `vertex.project_id`, `vertex.region` | region `global` | Vertex | google-vertex.md § Configuration |
| `bedrock.region`, `bedrock.profile`, `bedrock.discovery.{enabled, provider_filter, refresh_interval}`, `bedrock.guardrail.*` | region `us-east-1` | Bedrock | aws-bedrock.md § Configuration |
| `nous.anthropic_wire` | `chat` | wire de Claude no Portal | configuring-models.md § Nous Portal |
| `nous.keepalive_interval_seconds` | `900` | teto do keepalive de token; `0` desliga | nous-portal.md § Token handling |
| `auth.codex_login_flow` | device code | `browser` → PKCE porta 1455 | providers.md § Codex Note |
| `auth.adopt_external_logins` | — | `false` nunca lê/refresca logins de Claude Code/Codex CLI | providers.md § Anthropic (Native) |
| `local_runtime.{enabled (false), backend (auto), detect_ports}` | ver texto | runtime llama.cpp gerenciado | local-models.md § Configuration |
| `openrouter.min_coding_score` | `0.65` | só com `openrouter/pareto-code` | providers.md § OpenRouter Pareto Code Router |
| `model_catalog.{enabled (true), url, ttl_minutes (20), providers.<p>.url, excluded_providers}` | ver texto | catálogo curado de picker | reference/model-catalog.md § Config |
| `fallback_providers` / `fallback_model` (legado) | — | cadeia de fallback | fallback-providers.md § Configuration |
| `fallback.min_switch_reset_seconds` | `0` | não troca se reset do rate limit for mais cedo | fallback-providers.md § Configuration |
| `delegation.{provider, model, base_url, api_key, fallback_providers, reasoning_effort}` | — | subagentes (`[]` desativa fallback) | fallback-providers.md § Delegation Provider Override / Where Fallback Works |
| `cron.model`, `cron.model_provider` | — | modelo de cron sem "pinar" (mantém fallback) | fallback-providers.md § Cron Job Providers |
| `security.allow_data_training_tiers_noninteractive` | — | permite tiers `-contributor` em cron/Kanban | configuring-models.md § Unattended data-training tiers |

Timeouts (env, **não** são chaves de `config.yaml`):

| Var | Default | Ajuste local automático |
|---|---|---|
| `HERMES_STREAM_READ_TIMEOUT` | 120s | elevado para 1800s |
| `HERMES_STREAM_STALE_TIMEOUT` | 180s | desativado |
| `HERMES_API_TIMEOUT` | 1800s | sem mudança |

(fonte: guides/local-llm-on-mac.md § Timeouts; guides/local-ollama-setup.md § What You Need). Por provedor: `providers.<n>.request_timeout_seconds` (usado também pelo `fallback check --live`; senão 30 s). (fonte: user-guide/features/fallback-providers.md § Checking the chain)

**Não documentado nesta fatia**: chave de `temperature` (só aparece como item de `unsupported_params`), número de retries/`max_retries` configurável, cap de tokens de saída (explicitamente **inexistente** — "Hermes does not expose an output-token cap setting"). (fonte: integrations/providers.md § SGLang / Responses get cut off mid-sentence)

### 3.3 Chaves auxiliares

```yaml
auxiliary:
  vision:
    provider: auto          # auto | openrouter | nous | codex | main | anthropic | llamacpp | <qualquer>
    model: ''
    base_url: ''            # vence provider; ignora resolução
    api_key: ''
    timeout: 120
    extra_body: {}
    download_timeout: 30
    fallback_chain: []
    reasoning_effort: ...
  compression: {provider: auto, model: ''}
  title_generation: {provider: auto, prefer_fast_model: false}
  approval / mcp / review / triage_specifier: {...}
```
- `main` é válido **só** em auxiliary/compression/fallback, nunca em `model.provider`. (fonte: user-guide/features/fallback-providers.md § Provider Options for Auxiliary Tasks)
- `base_url` direto sem `api_key`: só reaproveita `OPENAI_API_KEY` para hosts OpenAI ou o `OPENAI_BASE_URL` pareado; **nunca** `OPENROUTER_API_KEY`. (fonte: user-guide/features/fallback-providers.md § Direct Endpoint Override)
- Legado `compression.summary_model`/`summary_provider`/`summary_base_url` migra para `auxiliary.compression.*` (config v17). (fonte: user-guide/features/fallback-providers.md § Context Compression Fallback)
- Roteamento OpenRouter por tarefa: `auxiliary.<task>.extra_body` (ex. `plugins`). (fonte: user-guide/features/provider-routing.md § How It Works; integrations/providers.md § OpenRouter Pareto Code Router)
- REST do dashboard: `GET /api/model/options`, `GET /api/model/auxiliary`, `POST /api/model/set` (`scope: main|auxiliary`, `task: ""` = todas, `task: "__reset__"`), header `X-Hermes-Session-Token`. (fonte: user-guide/configuring-models.md § REST API)

### 3.4 `provider_routing` (OpenRouter)

| Chave | Valores | Efeito |
|---|---|---|
| `sort` | `price` (default em providers.md), `throughput`, `latency` | ranking |
| `only` | lista de slugs | whitelist |
| `ignore` | lista | blacklist |
| `order` | lista | prioridade; não listados viram fallback |
| `require_parameters` | `false` | só provedores que suportam todos os parâmetros (evita drop silencioso) |
| `data_collection` | `null` / `allow` / `deny` | exclui provedores que treinam/armazenam |
| `models.<id>.*` | mesmas chaves | override por modelo; segue o modelo atual (inclui fallback, cron, subagentes) |

Enviado em `extra_body.provider` nas chamadas de chat e resumos de limite de iteração. Editar `models:` direto no YAML (pontos nos IDs quebram `hermes config set`). Gateway: turnos de mensageria usam a cópia carregada no start do gateway. (fonte: user-guide/features/provider-routing.md § Configuration / Per-model overrides / How It Works; integrations/providers.md § OpenRouter Provider Routing)

---

## 4. Armadilhas e avisos

### 4.1 Modelos locais
- **Mínimo 64.000 tokens de contexto**; janelas menores são **recusadas no startup**. Prompt de sistema + schemas de tools sozinhos usam 4k–8k. (fonte: integrations/providers.md § Ollama / Model seems to forget context)
- **Ollama não usa a janela total por padrão** e **não dá para definir contexto pela API OpenAI-compatível** — só server-side (`OLLAMA_CONTEXT_LENGTH`) ou Modelfile (`num_ctx`). "#1 source of confusion". (fonte: integrations/providers.md § Ollama)
- llama.cpp: `-c 0` (default recente) lê contexto do GGUF e pode dar OOM em modelos 128k+; com `-np 4` e `-c 64000` cada slot fica com 16k (abaixo do mínimo). Sem `--jinja` o parâmetro `tools` é ignorado e aparece JSON cru. (fonte: integrations/providers.md § llama.cpp / llama-server)
- vLLM sem `--enable-auto-tool-choice --tool-call-parser <x>` → tool calls viram texto. Parsers: `hermes`, `llama3_json`, `mistral`, `deepseek_v3`, `deepseek_v31`, `xlam`, `pythonic`. Qwen com `--reasoning-parser qwen3` pode deixar `content` vazio → desativar parser ou `extra_body.chat_template_kwargs.enable_thinking: false`. (fonte: integrations/providers.md § vLLM)
- SGLang: default de **128 tokens de saída** → respostas truncadas; ajustar `--default-max-tokens` no servidor. (fonte: integrations/providers.md § SGLang)
- Modelos Ollama sem tools (ex.: `gemma2:27b`, `gemma2:9b`, `llama3.2:3b`) só conversam; guia aponta `gemma4:31b` como única opção listada com tool calling confiável. (fonte: guides/local-ollama-setup.md § Step 2 / Step 5)
- Actual/llama.cpp com 32k: toolset completo + prompt estoura → erro de "empty-stream"; restringir `-t file,web` ou aumentar contexto. (fonte: integrations/providers.md § Actual Computer)
- Prefill lento em CPU: silêncio de minutos no primeiro turno não é travamento; manter modelo carregado, `HERMES_API_TIMEOUT=1800`, medir com `hermes prompt-size`, cortar toolsets (`hermes tools`) e skills. (fonte: guides/local-ollama-setup.md § Slow first response (prefill))
- Servidores locais tipicamente descartam mensagens antigas **silenciosamente** ao estourar contexto → respostas incoerentes. (fonte: integrations/providers.md § Model seems to forget context)
- Runtime gerenciado: nunca oferece quantizações < 4-bit; descarrega modelo ocioso após 15 min. (fonte: user-guide/local-models.md § How Hermes picks / How memory management works)
- Em Docker/WSL, `localhost` pode não ser o host; bind padrão `127.0.0.1` em Ollama/LM Studio/llama-server/SGLang (`OLLAMA_HOST=0.0.0.0`, `--host 0.0.0.0`). O refusal de startup cita endpoints locais incluindo "Docker service names". (fonte: integrations/providers.md § Server Bind Address / Model seems to forget context)

### 4.2 Assinaturas, ToS e cobrança
- **Anthropic OAuth** só funciona em **Claude Max com extra usage comprado**; consome apenas os créditos extras, nunca a franquia base. **Claude Pro não pode** usar o OAuth → usar `ANTHROPIC_API_KEY`. (fonte: integrations/providers.md § Subscription plans / Anthropic (Native))
- **Codex**: quais planos ChatGPT valem e como o uso conta contra limites — **não documentado**. (fonte: integrations/providers.md § Subscription plans)
- **xAI OAuth**: `HTTP 403` após login OK = restrição de tier no lado xAI, não token velho; trocar para `XAI_API_KEY` (`provider: xai`). (fonte: guides/xai-grok-oauth.md § HTTP 403 after a successful login)
- **Gemini**: não há login com assinatura de consumidor (AI Pro/Ultra); free tier esgota em poucos turnos porque o agente faz várias chamadas por turno. (fonte: integrations/providers.md § Subscription plans; guides/google-gemini.md § Prerequisites)
- **Tiers `-contributor`** (Meta `muse-spark-1.2-contributor`, `-1.3-contributor`): fornecedor pode treinar com prompts; confirmação interativa; cron/Kanban falham fechados salvo `security.allow_data_training_tiers_noninteractive true`. (fonte: user-guide/configuring-models.md § Unattended data-training tiers; integrations/providers.md § Meta contributor tier)
- **Hermes-4** no Portal: não usar para trabalho agêntico. (fonte: integrations/nous-portal.md § A note on Hermes 4)
- Gemini Interactions com `xhigh`+ em Gemini 4 usa `store: true` → Google retém (55 dias pago / 1 dia free). (fonte: guides/google-gemini.md § Interactions API)
- Termos de serviço: além das restrições de plano acima, **não há aviso explícito de ToS** sobre uso de assinatura nestas fontes.

### 4.3 Degradação silenciosa de qualidade/custo
- **Troca de modelo no meio da sessão (incl. fallback e rotação de credential pool) zera o prompt cache** → próxima mensagem relê todo o histórico a preço cheio (~75–90% de desconto perdido). `--once` quebra o cache duas vezes. (fonte: user-guide/configuring-models.md § Mid-session switches reset the prompt cache; user-guide/features/fallback-providers.md § Fallback resets the prompt cache)
- Em agregadores, nomes "nus" resolvem dentro do agregador (`claude-sonnet-4` no OpenRouter → `anthropic/claude-sonnet-4.6`). (fonte: user-guide/configuring-models.md § I picked a model but Hermes switched providers on me)
- Sem `require_parameters: true`, OpenRouter pode descartar parâmetros silenciosamente. (fonte: user-guide/features/provider-routing.md § `require_parameters`)
- Sem `reasoning_effort` configurado, custom `chat_completions` recebe `medium` (o default do endpoint pode ser `max`, ~3x tokens). (fonte: integrations/providers.md § Named Custom Providers)
- Bedrock Converse com Claude: AWS aplicaria 4.096 tokens de saída por omissão; Hermes manda o teto do Claude. (fonte: integrations/providers.md § Context Length Detection)
- Bedrock Mantle (IDs `openai.*` sem prefixo) **não aplica Guardrails**. (fonte: guides/aws-bedrock.md § Guardrails)
- Auxiliar fixo em provedor sem credencial: ver contradição §7.
- Antes do registro, `provider: alibaba_coding` caía silenciosamente no OpenRouter (histórico). (fonte: integrations/providers.md § Alibaba Cloud (Coding Plan))
- Nous Portal ignora extensões OpenRouter (`provider`, `session_id`, `cache_control` top-level). (fonte: integrations/nous-portal.md § 300+ frontier models)
- Migração: entrada `providers.deepseek` sem chave em host diferente agora recebe `401` (a chave built-in não é mais enviada); adicionar `key_env: DEEPSEEK_API_KEY`. (fonte: integrations/providers.md § Migration: built-in keys and same-named entries)
- Modelos xAI `grok-4*`, `grok-3`, `grok-code-fast-1`, `grok-imagine-image-pro` aposentados em 2026-05-15 → `hermes migrate xai` (dry-run) / `--apply`. (fonte: integrations/providers.md § xAI (Grok))

### 4.4 Rate limits
- Rate limit com reset informado: primário fica "no banco" até o reset; sem info, backoff exponencial 60 s → 4 h. (fonte: user-guide/features/fallback-providers.md § Configuration)
- 429 transitório com `Retry-After` em auxiliar explícito **não** aciona a escada de fallback; só cota diária/mensal, 402 e falha de conexão. Frases reconhecidas: `Too many tokens per day`, `daily limit`, `tokens per day`, `quota exceeded`, `resource exhausted`, `RESOURCE_EXHAUSTED`, `daily quota`, `quota_exceeded`. (fonte: user-guide/features/fallback-providers.md § Auxiliary Capacity-Error Fallback / Provider quota errors)
- Bedrock `ThrottlingException`: retry automático com backoff; pedir aumento em Service Quotas. (fonte: guides/aws-bedrock.md § ThrottlingException)
- Subscription proxy: limites RPM/TPM do tier do Portal valem para o proxy inteiro (um bearer). (fonte: user-guide/features/subscription-proxy.md § Rate limits)

---

## 5. Diagnóstico

Ferramentas gerais: `hermes doctor` (credenciais, `Unknown provider`, `key_env` vazio, boto3, Vertex, Entra, modelos xAI aposentados), `hermes fallback check [--live]`, `hermes portal info`, `hermes status`, `hermes config get model --json`, `hermes auth status nous`, `agent.log`. (fontes: integrations/providers.md § Named Custom Providers / Cookbook tip; guides/*.md § Diagnostics; user-guide/configuring-models.md § Auxiliary override "didn't take effect")

| Sintoma | Causa provável | Correção | Verificar |
|---|---|---|---|
| 401 em entrada `providers.<built-in>` sem chave | chave built-in não vai mais a outro host | `key_env: <VAR>` na entrada ou `hermes auth add <name>` com entrada configurada | warning único no log; `hermes doctor` (fonte: providers.md § Migration) |
| 401 em gateway enterprise no meio da sessão | token estático expirou | usar `key_cmd` | sessões longas sem 401 (fonte: providers.md § Command-minted credentials) |
| 401 / "re-authentication required" (Nous, Codex, xAI, MiniMax) | refresh token revogado → quarentena local | `hermes auth add nous` / `openai-codex` / `xai-oauth` / `minimax-oauth` | `hermes portal info`, `hermes doctor` (fonte: nous-portal.md § Token handling; providers.md § Codex Note) |
| 403 após login xAI OK | gating por tier xAI | `XAI_API_KEY` + `hermes config set model.provider xai` | inferência ok (fonte: xai-grok-oauth.md) |
| 403 `PERMISSION_DENIED` Gemini | chave/host cruzados (express vs AI Studio) | `GEMINI_BASE_URL=https://aiplatform.googleapis.com` para chave express | `hermes doctor` (fonte: google-gemini.md § Vertex AI Express Mode Keys) |
| 403 "Your request was blocked"/challenge | WAF/CDN rejeita User-Agent | `extra_headers` no provedor | Hermes reporta como bloqueio de firewall (fonte: configuring-models.md § Per-provider request options) |
| 403 Vertex | falta `roles/aiplatform.user` ou API desativada | conceder papel / habilitar API | `hermes doctor` (fonte: google-vertex.md) |
| 404 model not found (Gemini) | modelo indisponível para conta/região | `hermes model` e escolher outro | — (fonte: google-gemini.md § "404 model not found") |
| 404 Gemini 3.x no Vertex | endpoint regional | `vertex.region: global` / desfazer `VERTEX_REGION` | — (fonte: google-vertex.md) |
| Bedrock "on-demand throughput isn't supported" | ID de modelo base | usar `us.`/`global.` | — (fonte: aws-bedrock.md) |
| Azure 400 "The requested operation is unsupported." / 401 gpt-5.x | API mode errado | ver contradição §7; ajustar `api_mode` | `hermes model` re-probe (fonte: azure-foundry.md) |
| "provider 'ollama' has no endpoint configured" | `--provider ollama`/`vllm` sem URL | `providers.ollama.base_url` | — (fonte: local-ollama-setup.md § Troubleshooting) |
| "the local model server isn't running" | `llamacpp` sem servidor | iniciar runtime/servidor | — (fonte: local-models.md § Configuration) |
| "Connection refused" | Ollama parado / WSL2 NAT | `sudo systemctl start ollama` / `ollama serve`; mirrored networking ou IP do host | `curl http://localhost:11434/v1/models` (fonte: local-ollama-setup.md; providers.md § WSL2) |
| Recusa no startup por contexto / "Context limit: 2048 tokens" | servidor serve janela pequena ou não reporta | subir contexto no servidor; `model.context_length` ou `model.ollama_num_ctx` | linha de startup "Context limit: X tokens"; `ollama ps`; `curl http://localhost:8080/props \| jq '.default_generation_settings.n_ctx'` (fonte: providers.md § Troubleshooting Local Models) |
| Tool calls aparecem como JSON em texto | servidor sem tool calling | llama.cpp `--jinja`; vLLM `--enable-auto-tool-choice --tool-call-parser hermes`; SGLang `--tool-call-parser qwen`; Ollama `ollama show <model>`; LM Studio ≥0.3.6 | `/props` com `chat_template` (fonte: providers.md § Tool calls appear as text) |
| Modelo local não chama tools | modelo sem suporte | trocar modelo; Hermes tem auto-repair de tool calls malformadas; configurar fallback cloud | — (fonte: local-ollama-setup.md § Model doesn't follow tool calls) |
| Resposta vazia / só `reasoning` | parser joga tudo em reasoning | `chat_template_kwargs.enable_thinking: false` ou `answer_in_reasoning: true` (nunca vale para OpenRouter) | — (fonte: configuring-models.md § Per-provider request options; providers.md § vLLM) |
| Resposta HTTP 200 "Connect timeout, please try again later." | router | tratada como inválida → retry/fallback | — (fonte: fallback-providers.md § When Fallback Triggers) |
| Corte no meio da frase | cap de saída do servidor ou contexto esgotado | `--default-max-tokens` no servidor; `model.context_length`/compressão | — (fonte: providers.md § Responses get cut off) |
| Lento/timeout em local | prefill, swap, CPU | `HERMES_STREAM_READ_TIMEOUT=1800`, `HERMES_API_TIMEOUT=1800`, `OLLAMA_KEEP_ALIVE=24h`, GPU offload | `ollama ps` (fonte: local-llm-on-mac.md § Timeouts; local-ollama-setup.md) |
| Fallback não dispara | entrada sem `provider`/`model`; já ativado no turno; reset curto < `min_switch_reset_seconds`; cron/delegation "pinados"; 429 transitório em aux explícito; `llamacpp` desligado (pulado) | corrigir YAML; `hermes fallback check --live` | status `ready`/`live_*` (fonte: fallback-providers.md) |
| Tarefa auxiliar "não fez efeito" | sessão velha; `provider: auto`; provedor sem credencial | nova sessão; escolher provedor real; autenticar | `agent.log` (fonte: configuring-models.md § Troubleshooting) |
| "No authenticated providers" no picker | sem credencial válida | `hermes setup` ou Keys | — (fonte: configuring-models.md) |
| Cobrança não aparece no Portal | `model.provider` ≠ `nous`, refresh falhou e caiu em outro provedor, profile errado | `hermes model` → Nous; `hermes profile list` | `hermes portal info` (fonte: run-hermes-with-nous-portal.md § Billing) |
| Device login Codex `[SSL: UNEXPECTED_EOF_WHILE_READING]` | middlebox rejeita grupos pós-quânticos (OpenSSL 3.5+) | `OPENSSL_CONF` restringindo `Groups = x25519:secp256r1:secp384r1:x448` | — (fonte: providers.md § Codex Note) |
| Codex 400 `invalid_encrypted_content` / 401 `token_expired` em sessão retomada | itens de reasoning cacheados | auto-heal: remove e reenvia 1x | — (fonte: provider-runtime.md § OpenAI Codex path) |
| `hermes model` falha em `/v1/models` (ex. Perplexity) | endpoint sem listagem | modelo é salvo com warning; ou `discover_models: false` + `models:` | — (fonte: providers.md § Cookbook tip; configuring-models.md) |

Notificação de fallback: `⚠️ Model fallback: <model> via <prov> could not respond (...); using <model> via <prov>.` — oculta se `display.suppress_warning_notifications`. (fonte: user-guide/features/fallback-providers.md § When Fallback Triggers)

---

## 6. Segurança

- **Armazenamento**: API keys em `~/.hermes/.env`; tokens OAuth (Nous, Codex, xAI, MiniMax) e credential pool em `~/.hermes/auth.json`; config sem segredos em `~/.hermes/config.yaml` (credenciais e config separados "by design"). Anthropic OAuth usa o store do Claude Code. Vertex: só o **caminho** do JSON vai no `.env`; project/region no YAML. Azure Entra: nenhum segredo no `.env`; `azure-identity` cacheia em memória/keychain; JWT não persistido em `auth.json`. (fonte: integrations/nous-portal.md § Configuration reference / No credentials in your dotfiles; integrations/providers.md § Anthropic; guides/google-vertex.md § Configuration; guides/azure-foundry.md § Configuration written / Limitations)
- **Cache**: `~/.hermes/cache/model_catalog.json`, `~/.hermes/provider_models_cache.json`. Bearers mintados por `key_cmd` **nunca** vão para `config.yaml`. (fonte: reference/model-catalog.md; integrations/providers.md § Command-minted credentials)
- **Refresh**: Portal minta JWT curto por requisição a partir do refresh token; keepalive em gateway/dashboard (`nous.keepalive_interval_seconds`, teto 900). Login device-code do Nous expira após **30 dias sem refresh** (aviso nos últimos 3 dias via `hermes auth status nous` e mensagem diária no home channel; renovar com `/login` em DM ao bot ou `hermes auth add nous --type oauth`). Vertex: refresh a 5 min do fim, re-mint em 401, fallback para SA JSON se ADC expira. MiniMax: refresh no início da sessão se faltam ≤60 s. xAI: refresh antes da sessão e reativo em 401. Falha terminal (`invalid_grant`, 4xx) → **quarentena** local do refresh token. (fonte: integrations/nous-portal.md § Token handling; guides/google-vertex.md; guides/minimax-oauth.md § The OAuth Flow; guides/xai-grok-oauth.md § Troubleshooting)
- **Usuário certo**: tokens ficam no home do usuário que rodou `hermes auth add` — alinhar com o usuário do serviço systemd/container. (fonte: guides/oauth-over-ssh.md § Tokens land in the wrong `~/.hermes`)
- **Escopo de chaves**: cada chave só vai ao host do seu provedor; alias nunca herda chave de outro host; aux com `base_url` nunca reusa `OPENROUTER_API_KEY`; token Claude Code nunca vai a host `azure.com`. (fonte: developer-guide/provider-runtime.md § OpenRouter, AI Gateway…; user-guide/configuring-models.md § Custom aliases; user-guide/features/fallback-providers.md § Direct Endpoint Override; guides/azure-foundry.md § Alternative)
- **Sem palpites de cobrança**: com provedor principal definido, auxiliares não caem em outra conta logada; local `llamacpp` desligado nunca manda o nome do modelo local a outro provedor; `--provider ollama` sem endpoint não cai no OpenRouter. (fonte: user-guide/features/fallback-providers.md § Auto-Detection Chain / Supported Providers; guides/local-ollama-setup.md § Troubleshooting)
- **O que sai da máquina**: header `client=hermes-client-v<version>` em todo request ao Portal; `x-opencode-session` (derivado do id de sessão, sem dados pessoais) no OpenCode; `x-grok-conv-id` no xAI; header de billing NIM para build.nvidia.com; `session_affinity_header` só se configurado ("Hermes never sends a session identifier to an endpoint that did not ask for one"); `openai_native_compaction` envia payload ao `base_url` — só para endpoint confiável. `extra_headers` nunca são logados. (fonte: integrations/providers.md § Nous Portal / Inference Providers / xAI / NVIDIA NIM; user-guide/configuring-models.md § Per-provider request options)
- **Local**: com runtime gerenciado, nada sai após o download (sem conta, sem key). (fonte: user-guide/local-models.md § Local Models)
- **Subscription proxy** (`hermes proxy start`, `http://127.0.0.1:8645/v1`, provedores `nous` e `xai`): aceita **qualquer bearer** e anexa a credencial real; sem auth própria. Bind padrão `127.0.0.1` com checagem de `Host`/`Origin`/`Sec-Fetch-Site`; `--host 0.0.0.0` expõe a assinatura para toda a rede — usar firewall/VPN/reverse proxy com auth. Não loga corpo de requisições; só repassa `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/models`. (fonte: user-guide/features/subscription-proxy.md)
- `hermes fallback check` nunca imprime credenciais e redige erros; modo estático pode refrescar e salvar token OAuth. (fonte: user-guide/features/fallback-providers.md § Checking the chain)
- Logout: `hermes auth logout nous|xai-oauth|minimax-oauth`; `hermes auth remove xai-oauth <index|id|label>`; `hermes auth list xai-oauth`. (fonte: guides/run-hermes-with-nous-portal.md; guides/xai-grok-oauth.md § Logging Out)

---

## 7. Lacunas e contradições

1. **Fallback por sessão vs por turno**: providers.md diz "activation is one-shot per session"; fallback-providers.md diz que é **turn-scoped** (primário restaurado a cada nova mensagem, no máximo uma ativação por turno); provider-runtime.md descreve `_fallback_activated = True — prevents firing again`. (fonte: integrations/providers.md § Fallback Providers; user-guide/features/fallback-providers.md § Per-Turn, Not Per-Session; developer-guide/provider-runtime.md § How it works internally)
2. **Fallback em subagentes**: provider-runtime.md diz que delegação **não** suporta fallback; fallback-providers.md diz que suporta (`delegation.fallback_providers`, ou herança para filhos não-pinados). Idem auxiliares: provider-runtime diz que usam cadeia independente; fallback-providers diz que `auto` segue `fallback_providers`. (fontes: developer-guide/provider-runtime.md § What does NOT support fallback; user-guide/features/fallback-providers.md § Where Fallback Works)
3. **Auxiliar sem credencial**: configuring-models.md diz que "falls back to the openrouter default and logs a warning"; fallback-providers.md diz que a tarefa é pulada com warning e nunca cai em outro provedor. (fontes: user-guide/configuring-models.md § Auxiliary override "didn't take effect"; user-guide/features/fallback-providers.md § Auto-Detection Chain)
4. **Contexto default do Ollama**: providers.md dá tabela por VRAM (<24 GB → 4.096; 24–48 → 32.768; 48+ → 256.000); local-ollama-setup.md diz "By default, Ollama uses a 2048-token context". (fontes: integrations/providers.md § Ollama; guides/local-ollama-setup.md § Increase Ollama's Context Window)
5. **xAI OAuth**: tabela de providers.md chama de "browser login" e manda ver OAuth over SSH "for the required `ssh -L` tunnel"; guia xAI e oauth-over-ssh dizem device code, **sem túnel**. (fontes: integrations/providers.md § xAI (Grok); guides/xai-grok-oauth.md § Remote / headless sessions)
6. **Nous Portal remoto**: nous-portal.md e run-hermes-with-nous-portal.md mandam `ssh -L` (porta `8642` no guia); oauth-over-ssh.md lista `nous-portal` como device code sem túnel. (fontes: integrations/nous-portal.md § Headless / SSH / remote setup; guides/run-hermes-with-nous-portal.md § What if I'm SSH'd; guides/oauth-over-ssh.md § Which Providers Need This)
7. **Profiles e Portal**: nous-portal.md diz que o refresh token é compartilhado automaticamente entre profiles; run-hermes-with-nous-portal.md diz que cada profile é "independent credential island" que falha fechado e precisa `hermes -p <name> portal` (com oferta de importar). (fontes: integrations/nous-portal.md § Profile setup; guides/run-hermes-with-nous-portal.md § Profiles and multi-user setups)
8. **MiniMax OAuth**: chamado de "PKCE redirect flow"/"browser PKCE" mas o fluxo descrito é user_code + polling (device-code-like), e oauth-over-ssh lista `minimax` como device code. Auxiliar default: providers.md diz `MiniMax-M2.7-highspeed`; guia diz `MiniMax-M2.7` para visão e delegação. Região CN: providers.md diz login global ou CN; guia diz CN deve usar `minimax-cn` (só API key). (fontes: integrations/providers.md § MiniMax (OAuth); guides/minimax-oauth.md § Overview / Models / China region)
9. **Azure gpt-5.x**: azure-foundry.md diz que GPT-5.x/codex/o-series são auto-roteados para Responses (`/chat/completions` dá 400), mas o Troubleshooting diz "Azure serves gpt-5.x on `/chat/completions`, not `/responses`" e manda manter `api_mode: chat_completions`. (fonte: guides/azure-foundry.md § OpenAI-style endpoints / Troubleshooting)
10. **Default de `sort`**: providers.md comenta `"price" (default)`; provider-routing.md diz que sem `provider_routing` o agregador usa sua própria lógica. (fontes: integrations/providers.md § OpenRouter Provider Routing; user-guide/features/provider-routing.md § Default Behavior)
11. **Tabela de fallback** lista `gmi` e `stepfun` duas vezes; inclui `upstage`/`solar` que não aparece na lista de provedores; a lista em providers.md não inclui `llamacpp`/`upstage`/`moa`/`meta-ai`/`deepinfra`/`vertex`. Lista de famílias em provider-runtime.md omite vários (Vertex, Fireworks, Novita, Ramp…). (fontes: user-guide/features/fallback-providers.md § Supported Providers; integrations/providers.md § Fallback Providers; developer-guide/provider-runtime.md § Providers)
12. **Alibaba coding key**: providers.md diz que `alibaba_coding` usa o mesmo `DASHSCOPE_API_KEY` "no separate key needed"; a tabela do mesmo arquivo cita `ALIBABA_CODING_PLAN_API_KEY` com fallback para `DASHSCOPE_API_KEY`. (fonte: integrations/providers.md § Inference Providers / Alibaba Cloud (Coding Plan))
13. **Contagem de backends de web/Tool Gateway** fora do escopo, mas index.md diz "four Tool Gateway tools" e nous-portal.md lista cinco. (fontes: integrations/index.md § Start here; integrations/nous-portal.md § The Nous Tool Gateway)
14. **Defaults de Nous no setup**: nous-portal.md diz que `hermes setup --portal` deixa escolher modelo (ou pular); o guia diz que "Picks a default agentic model". Modelos de exemplo divergem entre arquivos (`gpt-5.5-pro`/`gemini-3-pro-preview` vs `gpt-5.4`/`gemini-2.5-pro`). (fontes: integrations/nous-portal.md § Fresh install; guides/run-hermes-with-nous-portal.md § 2)
15. **Não documentado nesta fatia**: chave de `temperature`; contagem/config de retries; cap de output (explicitamente inexistente); semântica de cota do Codex; detalhes do credential pool (`credential-pools.md` não lido); referência completa de env vars (`reference/environment-variables.md` não lido); `user-guide/configuration.md#auxiliary-models` (não lido). `CUSTOM_BASE_URL` só é citado como referência a issue #15103, sem explicação.
16. **Docker**: nenhuma das fontes desta fatia detalha como apontar um Hermes em container para Ollama/llama.cpp no host (além da menção a "Docker service names" no refusal de contexto e da seção WSL2/bind address).
