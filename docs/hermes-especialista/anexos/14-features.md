# 14 — Features de capacidade: browser, web search, visão, voz (STT/TTS) e demais features

Extrato da documentação oficial do Hermes Agent (repo `NousResearch/hermes-agent`, commit a58c96e). Caminhos de fonte relativos a `website/docs/`. Tudo que não está nos arquivos lidos é marcado "não documentado".

---

## 1. Modelo mental

### 1.1 Browser (`browser` toolset)

- Uma ferramenta principal, **`browser_exec`**, que executa Python escrito pelo modelo contra o browser via Chrome DevTools Protocol (CDP), com helpers pré-importados (`new_tab`, `goto_url`, `wait_for_load`, `page_info`, `js`, `fill_input`, `click_at_xy`, `capture_screenshot`, `cdp`, `ensure_real_tab`). Companheiras: `browser_cdp` e `browser_dialog` (só existem enquanto um endpoint CDP está configurado: `/browser connect`, `BROWSER_CDP_URL` ou `browser.cdp_url`) e `browser_vault` (preenche logins/cartões/2FA sem o segredo entrar na conversa). (fonte: user-guide/features/browser.md § Browser Automation; § Companion tools)
- O driver é o `browser-harness` (motor do Browser Use CLI), dependência Python normal do Hermes — não há download separado. (fonte: user-guide/features/browser.md § How `browser_exec` works)
- **`browser_exec` só é oferecido a sessões que também têm o toolset `terminal`** (executa Python na máquina). Plataforma sem terminal = sem browser. (fonte: user-guide/features/browser.md § How `browser_exec` works; § Limitations)
- Fontes de browser (escolha separada da ferramenta):
  | Fonte | Local/cloud | Chave | Observação |
  |---|---|---|---|
  | Local Chromium (padrão) | local | nenhuma | Hermes lança seu próprio Chromium headless, um por sessão, perfil descartável; funciona em servidor headless sem browser desktop |
  | Nous Subscription (`nous`) | cloud | assinatura Nous Portal | via Tool Gateway |
  | Browserbase | cloud | `BROWSERBASE_API_KEY` + `BROWSERBASE_PROJECT_ID` | stealth/proxies |
  | Browser Use cloud | cloud | `BROWSER_USE_API_KEY` | stealth, proxies residenciais, CAPTCHA |
  | Firecrawl | cloud (ou self-hosted) | `FIRECRAWL_API_KEY` | `FIRECRAWL_API_URL` p/ instância própria |
  | Lightpanda | local (engine) | nenhuma | binário no `PATH`; sem screenshots |
  | Seu Chrome via CDP | local | nenhuma | `/browser connect` (só CLI interativo) |
  | Perfil real | local | nenhuma | `browser.use_real_profile: true` (opt-in) |
  (fonte: user-guide/features/browser.md § Browser Automation; § Cloud browsers; § Lightpanda local engine)
- **Seleção:** `browser.cloud_provider` gravado por `hermes tools` → Browser Automation (`local`, `browserbase`, `browser-use`, `firecrawl`, `nous`; plugins adicionam nomes). As chaves no `.env` são **só credenciais**: depois que existe uma seleção, adicionar/remover chave não troca provedor; provedor selecionado sem chave dá erro mandando rodar `hermes tools`. Instalações nunca configuradas autodetectam pelas credenciais. (fonte: user-guide/features/browser.md § Cloud browsers, nota "Selecting the provider")
- **Precedência:** `browser.engine` é a configuração de menor precedência; provedor cloud (incl. Nous e autodetecção por `BROWSERBASE_API_KEY`/`BROWSER_USE_API_KEY` em setups nunca configurados), `browser.cdp_url`/`/browser connect` ou `browser.use_real_profile` vencem. `/browser status` e `hermes doctor` informam quando o engine está sombreado. (fonte: user-guide/features/browser.md § Lightpanda local engine)
- **Qual Chromium local** (primeiro que existir): 1) `browser.executable_path`; 2) Chromium (Chrome for Testing) instalado pelo package manager do Hermes (instaladores de fonte e `hermes update` instalam por padrão; apps desktop baixam ~200 MB no primeiro uso, condicionado a `security.allow_lazy_installs`, para `~/.hermes/tools`); 3) `/etc/hermes/chromium-executable-path` na imagem Docker oficial; 4) `chromium`/`chromium-browser` do sistema no `PATH`. (fonte: user-guide/features/browser.md § Local Chromium (default))
- **Headless em servidor:** padrão headless; `browser.headed: true` abre janela, mas "em host sem display (servidores, CI) o browser sempre roda headless". (fonte: user-guide/features/browser.md § Headed mode (visible browser window))
- **Roteamento híbrido:** com provedor cloud, URLs privadas/LAN/loopback vão para um sidecar Chromium local automático (`browser.auto_local_for_private_urls`, ligado por padrão, **não** governado por `security.allow_private_urls`). Em Hermes hospedado (Docker/VPS) o agente consegue navegar serviços loopback e a LAN do host via sidecar. (fonte: user-guide/features/browser.md § Hybrid routing: cloud for public URLs, local for LAN/localhost)

### 1.2 Web search (`web_search` / `web_extract`)

- Duas ferramentas com uma seleção de backend; search e extract podem usar provedores diferentes. (fonte: user-guide/features/web-search.md § Web Search & Extract)
- Backends:
  | Provedor | Env var | Search | Extract | Grátis |
  |---|---|---|---|---|
  | Firecrawl (padrão) | `FIRECRAWL_API_KEY` (opcional; keyless quando selecionado) | ✔ | ✔ | 500 créditos/mês |
  | SearXNG | `SEARXNG_URL` | ✔ | — | grátis (self-hosted) |
  | Brave Search (free tier) | `BRAVE_SEARCH_API_KEY` | ✔ | — | 2 000 consultas/mês |
  | DDGS (DuckDuckGo) | — | ✔ | — | grátis |
  | Exa | `EXA_API_KEY` (opcional) | ✔ | ✔ | keyless ring; 1 000/mês com chave |
  | Parallel | `PARALLEL_API_KEY` (opcional) | ✔ | ✔ | keyless ring; pago com chave |
  | Tavily | `TAVILY_API_KEY` (opcional) | ✔ | ✔ | keyless opt-in quando selecionado |
  | Perplexity | `PERPLEXITY_API_KEY` | ✔ | ✔ (snippets) | pago |
  | Keenable | `KEENABLE_API_KEY` (opcional) | ✔ | ✔ | keyless ring; pago com chave |
  | xAI (Grok) | `XAI_API_KEY` ou `hermes auth add xai-oauth` | ✔ | — | pago |
  | OpenAI Native (Codex) | `hermes auth add openai-codex` | ✔ | — | requer assinatura ChatGPT/Codex |
  (fonte: user-guide/features/web-search.md § Backends)
- **Self-hosted documentado:** SearXNG (Docker) e Firecrawl self-hosted (`FIRECRAWL_API_URL=http://localhost:3002`, chave opcional). (fonte: user-guide/features/web-search.md § SearXNG (free, self-hosted); § Firecrawl (default))
- **Keyless ring:** instalação sem nenhuma credencial já tem web funcionando, rodando round-robin nos free tiers de Exa, Parallel, Firecrawl e Keenable, com failover multi-hop em rate limit/401/402/403/5xx. É último recurso; desligável com `web.keyless_fallback: false`. (fonte: user-guide/features/web-search.md § Backends, info "Works out of the box")
- **Prioridade por capacidade:** 1) `web.search_backend` / `web.extract_backend`; 2) `web.backend`; 3) autodetecção por env (só se nenhuma seleção compartilhada jamais foi gravada). `nous` = Tool Gateway gerenciado. (fonte: user-guide/features/web-search.md § Per-capability configuration)
- **Ordem de autodetecção:** `TAVILY_API_KEY` → `PERPLEXITY_API_KEY` → `EXA_API_KEY` → `PARALLEL_API_KEY` → `FIRECRAWL_API_KEY`/`FIRECRAWL_API_URL` → Nous Tool Gateway (assinatura) → `SEARXNG_URL` → `BRAVE_SEARCH_API_KEY` → `ddgs` importável → identidade Nous (qualquer, inclusive guest; só `web_search`) → keyless ring. xAI **não** entra na autodetecção. (fonte: user-guide/features/web-search.md § Auto-detection)
- Headless: nada específico — todos os backends são HTTP; nenhum requisito de display documentado.

### 1.3 Visão

- Imagens vão ao modelo como content block base64 (formato OpenAI `image_url`). (fonte: user-guide/features/vision.md § Supported Models)
- **Roteamento automático:** modelo com visão → pixels nativos; modelo só-texto → ferramenta auxiliar `vision_analyze` (modelo de visão auxiliar descreve e o texto é injetado). Decisão por metadados do provedor. Vale para CLI, gateway (fotos do Telegram/Discord), screenshots do browser, capturas de `computer_use` e imagens de MCP. (fonte: user-guide/features/vision.md § Image Routing (Vision-Capable vs Text-Only Models))
- Override: `agent.image_input_mode` (`auto`|`native`|`text`). O modelo auxiliar é `auxiliary.vision` (detalhes em `user-guide/configuration.md` § Auxiliary Models — fora deste extrato). Configurar `auxiliary.vision` explícito (provider ≠ `auto`, ou `model`/`base_url`) já força o caminho de descrição mesmo com modelo principal com visão. (fonte: user-guide/features/vision.md § Image Routing)
- `vision_analyze` devolve pixels crus como tool-result quando o modelo principal tem visão **e** o provedor aceita imagem em tool result (Anthropic, OpenAI, Azure-OpenAI, Gemini 3.x); senão chama o auxiliar. (fonte: user-guide/features/vision.md § `vision_analyze` has the same dual behavior)
- Headless/servidor: colar imagem da área de transferência **não funciona via SSH** (o clipboard lido é o do servidor). Alternativas: enviar a imagem pelo Telegram/WhatsApp/Discord/Slack, URL (o agente usa `vision_analyze`), `scp` do arquivo, ou `ssh -X`. (fonte: user-guide/features/vision.md § SSH & Remote Sessions)

### 1.4 Voz — STT (transcrição)

- Mensagens de voz no Telegram, Discord, WhatsApp, Slack ou Signal são transcritas automaticamente e injetadas como texto. (fonte: user-guide/features/tts.md § Voice Message Transcription (STT))
- Provedores embutidos (8): `local`, `local_command`, `groq`, `openai`, `mistral`, `xai`, `elevenlabs`, `deepinfra`; mais registry `stt.providers.<name>` (type: command) e plugins Python. (fonte: user-guide/features/tts.md § Python plugin providers (STT))
- **Local:** faster-whisper (CPU por padrão, GPU se houver); modelos `tiny`(~75 MB) `base`(~150 MB, padrão) `small`(~500 MB) `medium`(~1.5 GB) `large-v3`(~3 GB) e `turbo`; download do `huggingface.co` no primeiro uso. Fallback local: CLI `whisper` em locais comuns ou `HERMES_LOCAL_STT_COMMAND`. (fonte: user-guide/features/tts.md § Provider Details; info "Zero Config")
- **Cloud:** Groq (`GROQ_API_KEY`, free tier), OpenAI (`VOICE_TOOLS_OPENAI_KEY`, fallback `OPENAI_API_KEY`), Mistral (`MISTRAL_API_KEY`), xAI (`XAI_API_KEY` ou OAuth), ElevenLabs, DeepInfra. (fonte: user-guide/features/tts.md § Provider Details; user-guide/features/voice-mode.md § Live transcription (streaming STT))
- **Seleção:** `stt.provider`. Seleção **explícita** é estrita — se não roda, falha com erro claro (não troca de motor); `stt.provider: local` no config conta como explícito. Sem seleção, autodetecta: local faster-whisper → whisper CLI/`HERMES_LOCAL_STT_COMMAND` → provedores cloud com chave; nada disponível = mensagem passa com nota ao usuário. (fonte: user-guide/features/tts.md § Fallback Behavior) Prioridade de fallback citada na página de voz: **local > groq > openai**. (fonte: user-guide/features/voice-mode.md § STT Provider Comparison)
- Faster-Whisper local **excluído** em Windows ARM64 nativo e macOS Intel. (fonte: user-guide/features/voice-mode.md § Python Packages)

### 1.5 Voz — TTS

- Onze provedores: Edge TTS (padrão, grátis, sem chave), ElevenLabs (`ELEVENLABS_API_KEY`), OpenAI (`VOICE_TOOLS_OPENAI_KEY`), MiniMax (`MINIMAX_API_KEY`/`MINIMAX_CN_API_KEY`), Mistral Voxtral (`MISTRAL_API_KEY`), Google Gemini (`GEMINI_API_KEY`, free tier), xAI (`XAI_API_KEY`), DeepInfra (`DEEPINFRA_API_KEY`), e locais grátis NeuTTS, KittenTTS, Piper; mais `nous` (Tool Gateway), command providers e plugins. (fonte: user-guide/features/tts.md § Text-to-Speech; § Configuration)
- Seleção: `tts.provider`. (fonte: user-guide/features/tts.md § Configuration)
- Entrega: Telegram = voice bubble Opus `.ogg`; Discord = voice bubble Opus/OGG com fallback para anexo; **WhatsApp = anexo de áudio MP3**; CLI = `~/.hermes/audio_cache/` MP3. (fonte: user-guide/features/tts.md § Platform Delivery)
- Headless: TTS cloud e Edge não exigem áudio local; para voice bubble no Telegram com Edge/MiniMax/xAI/NeuTTS/KittenTTS/Piper/Gemini é preciso **ffmpeg**. PortAudio só é necessário para o modo voz do CLI (microfone/alto-falante). (fonte: user-guide/features/tts.md § Telegram Voice Bubbles & ffmpeg; user-guide/features/voice-mode.md § System Dependencies)

---

## 2. Procedimentos

### 2.1 Browser em servidor headless — Chromium local (padrão)

1. Não configure provedor cloud; Hermes lança Chromium headless por sessão. (fonte: user-guide/features/browser.md § Local Chromium (default))
2. Garanta o Chromium: se instalou com `--skip-browser` ou o download falhou:
   ```bash
   hermes pm install chromium
   ```
   No Linux pode precisar de libs do sistema: `npx playwright install-deps chromium` (Debian/Ubuntu). (fonte: user-guide/features/browser.md § Local Chromium (default))
3. Na imagem Docker oficial o caminho vem de `/etc/hermes/chromium-executable-path`. (fonte: user-guide/features/browser.md § Local Chromium (default))
4. Garanta que a plataforma (ex.: telegram) tenha o toolset `terminal`, senão `browser_exec` não aparece. (fonte: user-guide/features/browser.md § How `browser_exec` works)
5. Opcional — persistir logins entre sessões: `browser.user_data_dir: <dir>` (todas as sessões compartilham o perfil). (fonte: user-guide/features/browser.md § Local Chromium (default))
6. Verificar: `/browser status`, `hermes doctor`. (fonte: user-guide/features/browser.md § Lightpanda local engine)

### 2.2 Browser — CDP para um Chrome próprio

1. Iniciar Chromium com perfil dedicado (obrigatório no Chrome 136+):
   ```bash
   google-chrome --remote-debugging-port=9222 --user-data-dir=$HOME/.hermes/chrome-debug --no-first-run --no-default-browser-check &
   ```
2. No CLI interativo: `/browser connect` (ou `/browser connect ws://host:port`); `/browser status`; `/browser disconnect`.
3. Persistente/sem CLI: `browser.cdp_url` em `config.yaml` ou `BROWSER_CDP_URL`.
4. Teste de porta: `curl http://127.0.0.1:9222/json/version`.
(fonte: user-guide/features/browser.md § Your own browser via CDP (`/browser connect`))
- **`/browser connect` não funciona via gateway** (Telegram/WebUI etc.: vira texto para o agente). Em homelab com gateway, use `browser.cdp_url`/`BROWSER_CDP_URL`. (fonte: mesma seção, nota)
- WSL2 + Chrome Windows: prefira `chrome-devtools-mcp` via MCP. (fonte: user-guide/features/browser.md § WSL2 + Windows Chrome: prefer MCP over `/browser connect`)

### 2.3 Browser — provedores cloud

1. Credencial em `~/.hermes/.env` (`BROWSERBASE_API_KEY`+`BROWSERBASE_PROJECT_ID` | `BROWSER_USE_API_KEY` | `FIRECRAWL_API_KEY`).
2. Selecionar em `hermes tools` → Browser Automation (grava `browser.cloud_provider`). Nous: `hermes setup --portal` (instalação nova) ou escolher **Nous Subscription** em `hermes model`/`hermes tools`.
3. Opcional: `browser.auto_local_for_private_urls: false` para mandar tudo à nuvem (privadas então bloqueadas, salvo `security.allow_private_urls: true`).
(fonte: user-guide/features/browser.md § Cloud browsers; § Hybrid routing)

### 2.4 Browser — Lightpanda

Instalar binário no `PATH`, então `hermes tools` → Lightpanda, ou:
```yaml
browser:
  cloud_provider: local
  engine: lightpanda
```
Hermes roda `lightpanda serve --host 127.0.0.1 --port <free>`; cache em `$HERMES_HOME/cache/browser-use/lightpanda/http-cache`. Não precisa Chromium nem Node.js. (fonte: user-guide/features/browser.md § Lightpanda local engine)

### 2.5 Desligar browser
```bash
hermes tools disable browser
hermes tools disable browser --platform telegram
```
Não há switch de config. (fonte: user-guide/features/browser.md § Turning browsing off)

### 2.6 Web search — escolher provedor

- Rápido: `hermes tools` → Web Search & Extract. (fonte: user-guide/features/web-search.md § Quick setup via `hermes tools`)
- **SearXNG self-hosted (Docker):**
  1. `mkdir -p ~/searxng/searxng && cd ~/searxng`
  2. `docker-compose.yml` com `image: searxng/searxng:latest`, `ports: "8888:8080"`, volume `./searxng:/etc/searxng:rw`, `SEARXNG_BASE_URL=http://localhost:8888/`, `restart: unless-stopped`.
  3. `docker compose up -d`
  4. `docker cp searxng:/etc/searxng/settings.yml ~/searxng/searxng/settings.yml` e adicionar `search: formats: [html, json]` (JSON vem desabilitado).
  5. `docker cp ~/searxng/searxng/settings.yml searxng:/etc/searxng/settings.yml && docker restart searxng`
  6. Verificar: `curl -s "http://localhost:8888/search?q=test&format=json"` (esperado ~`10 results`; 403 = JSON ainda desligado).
  7. `.env`: `SEARXNG_URL=http://localhost:8888`; `config.yaml`: `web.search_backend: "searxng"` + `web.extract_backend: "firecrawl"` (ou tavily/perplexity/keenable/exa/parallel), pois SearXNG é só search.
  (fonte: user-guide/features/web-search.md § Option A — Self-host with Docker (recommended); § Pair SearXNG with an extract provider)
- **Instância pública:** `SEARXNG_URL=https://...` escolhida em searx.space com JSON habilitado; rate limits e uptime variáveis. (fonte: user-guide/features/web-search.md § Option B — Use a public instance)
- **Firecrawl self-hosted:** `FIRECRAWL_API_URL=http://localhost:3002`; chave opcional (servidor com `USE_DB_AUTHENTICATION=false`). (fonte: user-guide/features/web-search.md § Firecrawl (default))
- **xAI:** `XAI_API_KEY` ou `hermes auth add xai-oauth`, e `web.backend: "xai"` explícito. (fonte: user-guide/features/web-search.md § xAI (Grok))
- **OpenAI Native:** `hermes auth add openai-codex` e `web.search_backend: "openai-native"`; só funciona no endpoint Codex Responses. (fonte: user-guide/features/web-search.md § OpenAI Native (Codex Responses))
- **Verificar:** `hermes setup` mostra `✅ Web Search & Extract (searxng)`; em checkout de fonte `source ./activate && python -m tools.web_tools`. (fonte: user-guide/features/web-search.md § Verify your setup)

### 2.7 Configurar visão

1. Use um modelo principal com visão (pixels nativos) — nada a configurar em `auto`. (fonte: user-guide/features/vision.md § Image Routing)
2. Modelo principal só-texto (ou backend que rejeita imagem, ex. conta `openai-codex` respondendo `server_error`): aponte `auxiliary.vision` para provedor/modelo com visão diferente (com `auxiliary.vision.provider: auto` ele autodetectaria o mesmo modelo principal); opcionalmente `agent.image_input_mode: text`. (fonte: user-guide/features/vision.md § Image Routing)
3. Ajustar custo: `vision.embed_target_bytes`, `vision.max_calls_per_image`, `vision.replay_recent_images`. (fonte: user-guide/features/vision.md § Native embeds ride the session; § Images in follow-up turns)

### 2.8 STT + TTS para mensagens de voz no Telegram/WhatsApp

1. Extras (checkout preparado por PM):
   ```bash
   cd ~/.hermes/hermes-agent && python -c "import pm; pm.sync_venv(['messaging'], explicit=True)"
   python -c "import pm; pm.sync_venv(['voice', 'messaging', 'tts-premium', 'edge-tts'], explicit=True)"
   ```
   O extra `all` **não** inclui esses extras de voz/mensageria. (fonte: guides/use-voice-mode-with-hermes.md § Step 2: install the right extras)
2. Sistema (Ubuntu/Debian): `sudo apt install portaudio19-dev ffmpeg libopus0` (+ `espeak-ng` só para NeuTTS). Em servidor de gateway sem microfone, o essencial é **ffmpeg** (conversão MP3→Opus, divisão de áudios longos); PortAudio é para o modo voz do CLI; Opus para canais de voz do Discord. (fonte: user-guide/features/voice-mode.md § System Dependencies)
3. Config conservadora (zero custo):
   ```yaml
   stt:
     provider: "local"
     local:
       model: "base"
   tts:
     provider: "edge"
     edge:
       voice: "en-US-AriaNeural"
   ```
   (fonte: guides/use-voice-mode-with-hermes.md § Step 5: recommended config)
   Para pt-BR: `stt.language` é uma dica global (padrão `"en"`; `""` = autodetectar). (fonte: user-guide/features/voice-mode.md § config.yaml) A voz Edge pt-BR específica: não documentado nestes arquivos.
4. STT cloud alternativo: `GROQ_API_KEY` (rápido, free tier) ou `VOICE_TOOLS_OPENAI_KEY`. (fonte: user-guide/features/voice-mode.md § API Keys)
5. Subir gateway: `hermes gateway` (ou `hermes gateway setup`). (fonte: user-guide/features/voice-mode.md § Gateway Voice Reply (Telegram & Discord))
6. No chat: `/voice on` (responde em voz só a mensagens de voz), `/voice tts` (voz para tudo), `/voice off`, `/voice status`. Persistido entre reinícios. Modos `off` | `voice_only` | `all`. Documentado para Telegram e Discord. (fonte: user-guide/features/voice-mode.md § Commands; § Modes)
   Alternativa via config: `voice.auto_tts: true` + `voice.auto_tts_mode: "voice_only"|"all"`. (fonte: user-guide/features/voice-mode.md § config.yaml)
7. Caminho curto recomendado: `hermes setup tts` → CLI local+Edge → `/voice on` no Telegram. (fonte: guides/use-voice-mode-with-hermes.md § Suggested first-week setup)
8. Mirror do Hugging Face se `huggingface.co` estiver inacessível (no shell/serviço que inicia o Hermes): `HF_ENDPOINT=https://...` e `HF_HUB_DISABLE_XET=1`. (fonte: user-guide/features/tts.md § Provider Details)

### 2.9 TTS — provedores específicos

- **Piper (local, 44 idiomas, CPU):** `hermes tools` → Voice & TTS → Piper, ou `python -c "import pm; pm.sync_venv(['piper'], explicit=True)"`; `tts.provider: piper`, `tts.piper.voice: en_US-lessac-medium`; voz baixada via `python -m piper.download_voices <name>` (~20–90 MB) em `~/.hermes/cache/piper-voices/`. (fonte: user-guide/features/tts.md § Piper (local, 44 languages))
- **ElevenLabs:** extra `tts-premium`; `ELEVENLABS_API_KEY` com permissões **Text to Speech** e **Voices: Read**. (fonte: user-guide/features/tts.md § ElevenLabs: agent-selected voices; guides/use-voice-mode-with-hermes.md § Premium ElevenLabs TTS)
- **MiniMax:** `region: "global"` → `https://api.minimax.io/v1/t2a_v2` + `MINIMAX_API_KEY`; `region: "cn"` → `https://api.minimaxi.com/v1/t2a_v2` + `MINIMAX_CN_API_KEY`; nunca empresta a chave da outra região. (fonte: user-guide/features/tts.md § Configuration)
- **Servidor TTS self-hosted OpenAI-compatível** (Kokoro-FastAPI, Speaches, Piper-backed): `tts.provider: openai`, `tts.openai.base_url`, `pcm_sample_rate` (ex. `22050` p/ Piper), `language` (`lang_code`), `consent_attestation`. (fonte: user-guide/features/tts.md § Configuration; texto após § Audio Tags)
- **Command provider** (qualquer CLI): `tts.providers.<name>` com `type: command`, `command` com `{input_path}`/`{output_path}`, `voice_compatible: true` para voice bubble. (fonte: user-guide/features/tts.md § Custom command providers)
- **Plugin Python:** `~/.hermes/plugins/my-tts/` com `ctx.register_tts_provider()`, `hermes plugins enable my-tts`, `tts.provider: my-tts`. (fonte: user-guide/features/tts.md § Python plugin providers)

### 2.10 STT — command provider / CLI local
- `stt.providers.<name>` com `type: command`, `command`, `format: txt`, `timeout`, `normalize`. (fonte: user-guide/features/tts.md § STT custom command providers)
- Legado: `HERMES_LOCAL_STT_COMMAND` (placeholders `{input_path}`, `{output_dir}`, `{language}`, `{model}`; tokenizado sem shell) + `stt.provider: local_command`. (fonte: user-guide/features/tts.md § Provider Details; § Example: Doubao / Volcengine ASR)

---

## 3. Parâmetros

### 3.1 Browser (`~/.hermes/config.yaml`, `browser:`)
| Chave/env | Default | Valores | Efeito |
|---|---|---|---|
| `browser.executable_path` | `""` | caminho | binário Chromium a usar |
| `browser.user_data_dir` | `""` | dir | perfil persistente; `""` = perfil novo por sessão |
| `browser.chromium_args` | `[]` | lista | flags extras (ex. `["--lang=de-DE"]`) |
| `browser.headed` | `false` | bool | janela visível + mantém browser entre turnos; ignorado sem display |
| `browser.command_timeout` | `30` | s | piso do timeout de launch |
| `browser.inactivity_timeout` | `120` | s | fecha browser ocioso (também libera sessão cloud) |
| `browser.cloud_provider` | (não gravado) | `local`, `browserbase`, `browser-use`, `firecrawl`, `nous`, plugins | fonte do browser |
| `browser.engine` | `auto` | `auto` (Chromium) \| `lightpanda` | engine local; menor precedência |
| `browser.auto_local_for_private_urls` | ligado | bool | sidecar local p/ URLs privadas |
| `browser.cdp_url` / `BROWSER_CDP_URL` | — | URL CDP | anexa a browser existente |
| `browser.use_real_profile` | `false` | bool | snapshot do perfil real em `~/.hermes/browser-profile/<browser>/` |
| `browser.real_profile_pin` | — | ex. `"Profile 2"` | fixa perfil de origem |
| `browser.real_profile_autoclose` | — | bool | oferece fechar browser que segura lock (pede aprovação) |
| `browser.dialog_policy` | `must_respond` | `must_respond` \| `auto_dismiss` \| `auto_accept` | diálogos JS |
| `browser.dialog_timeout_s` | `300` | s | auto-dismiss de segurança |
| `security.allow_private_urls` (legado `browser.allow_private_urls`) | — | bool | libera URLs privadas p/ cloud/web tools |
| `security.allow_lazy_installs` | — | bool | permite download lazy do Chromium |
| `browser_exec` `timeout_s` | `300` (máx 1800) | s | por chamada |
(fonte: user-guide/features/browser.md § Local Chromium (default); § Cloud browsers; § Lightpanda local engine; § Hybrid routing; § Real profile browsing; § `browser_dialog`; § How `browser_exec` works)

Env cloud: `BROWSER_USE_API_KEY`; `BROWSERBASE_API_KEY`, `BROWSERBASE_PROJECT_ID`, `BROWSERBASE_PROXIES` (padrão `true`), `BROWSERBASE_ADVANCED_STEALTH` (padrão `false`, requer Scale Plan), `BROWSERBASE_KEEP_ALIVE` (padrão `true`, plano pago), `BROWSERBASE_SESSION_TIMEOUT` (máx 21600); `FIRECRAWL_API_KEY`, `FIRECRAWL_API_URL` (padrão `https://api.firecrawl.dev`), `FIRECRAWL_BROWSER_TTL` (padrão 300). (fonte: user-guide/features/browser.md § Browser Use cloud; § Browserbase; § Firecrawl)

### 3.2 Web (`web:`)
| Chave/env | Default | Valores | Efeito |
|---|---|---|---|
| `web.backend` | (auto) | `firecrawl`\|`searxng`\|`brave-free`\|`ddgs`\|`tavily`\|`perplexity`\|`keenable`\|`exa`\|`parallel`\|`xai`\|`nous` | backend compartilhado |
| `web.search_backend` / `web.extract_backend` | vazio (→ `web.backend`) | idem + `openai-native` (search) | por capacidade |
| `web.provider_tier.<name>` | unset (auto) | `free`\|`paid` | fixa endpoint anônimo ou pago (Exa/Parallel/Keenable) |
| `web.keyless_fallback` | ligado | bool | keyless ring |
| `web.keyless_rescue` | ligado | bool | retry one-shot no ring quando backend escolhido falha |
| `web.extract_char_limit` | `15000` | 2 000–500 000 | orçamento por página (head+tail + `[TRUNCATED]`) |
| `web.extract_timeout` | `120` | s; `0` desliga | timeout por despacho |
| `web.cache_enabled` | `true` | bool | caches search/extract |
| `web.cache_ttl_minutes` | `20` | 1–1440 | frescor |
| `web.cache_exempt_hosts` | — | lista (exato, `*.`, sufixo) | sempre live |
| `web.xai.model` | `grok-build-0.1` | modelo | — |
| `web.xai.allowed_domains` / `excluded_domains` | — | máx 5, mutuamente exclusivos | — |
| `web.xai.timeout` | `90` | s | — |
| `SEARXNG_URL`, `FIRECRAWL_API_URL`, `PERPLEXITY_BASE_URL` | — | URL | endpoints |
(fonte: user-guide/features/web-search.md § Backends; § How `web_extract` handles long pages; § Result caching; § xAI (Grok); § Configuration; § Auto-detection)

### 3.3 Visão
| Chave | Default | Valores | Efeito |
|---|---|---|---|
| `agent.image_input_mode` | `auto` | `auto`\|`native`\|`text` | pixels vs descrição |
| `auxiliary.vision` | provider `auto` | provider/model/base_url | modelo descritor |
| `vision.embed_target_bytes` | `262144` | 64 KiB–4 MiB | downscale JPEG acima disso ou >1568 px |
| `vision.max_calls_per_image` | unset (=3 em subagentes, ilimitado no principal) | int; `0` ilimitado | limita re-embeds |
| `vision.replay_recent_images` | `3` | int ≥0; `0` nunca | reenvia imagens recentes em turnos reconstruídos |
(fonte: user-guide/features/vision.md § Image Routing; § Native embeds ride the session; § Images in follow-up turns)

### 3.4 Voz / STT (`voice:`, `stt:`)
| Chave/env | Default | Valores | Efeito |
|---|---|---|---|
| `voice.record_key` | `ctrl+b` | tecla | push-to-talk CLI |
| `voice.max_recording_seconds` | `120` | s | — |
| `voice.auto_tts` | `false` | bool | respostas faladas no gateway |
| `voice.auto_tts_mode` | `"all"` | `all`\|`voice_only` | — |
| `voice.beep_enabled` | `true` | bool | bipes |
| `voice.silence_threshold` | `200` | RMS 0–32767 | maior = menos sensível |
| `voice.silence_duration` | `3.0` | s | fim de fala |
| `voice.stop_phrases` | `["stop"]` | lista; `[]` desliga | encerra chat de voz |
| `voice.submit_mode` | `direct` | `direct`\|`draft` (TUI) | — |
| `voice.barge_in` / `barge_in_threshold_multiplier` / `barge_in_grace_seconds` | ligado / `3.0` / `0.5` | — | interrupção |
| `voice.client_direct` | (ligado) | bool | desktop remoto chama provedores direto |
| `voice.voice_chat_mode` | `chained` | `chained`\|`gpt-live` | desktop full-duplex ($0.05/min) |
| `auxiliary.voice_chat` | `auto` | provider/model/`reasoning_effort` (padrão `none`) | modelo dos turnos de voz |
| `stt.enabled` | `true` | bool | `false` = não transcreve, passa caminho do áudio |
| `stt.provider` | `"local"` | `local`\|`local_command`\|`groq`\|`openai`\|`mistral`\|`xai`\|`elevenlabs`\|`deepinfra`\|nome de command/plugin | — |
| `stt.language` | `"en"` | ISO-639-1; `""` autodetect | dica global |
| `stt.local.model` | `"base"` | `tiny`,`base`,`small`,`medium`,`large-v3`,`turbo` | — |
| `stt.openai.model` | `whisper-1` | `whisper-1`,`gpt-4o-mini-transcribe`,`gpt-4o-transcribe`,`gpt-transcribe` | — |
| `stt.mistral.model` | `voxtral-mini-latest` | `voxtral-mini-2602` | — |
| `stt.xai.model` / `STT_XAI_MODEL` | `grok-voice-transcribe-2.0` | `grok-voice-transcribe-1.0` | — |
| `stt.streaming` | — | bool | transcrição ao vivo (openai/xai/elevenlabs) |
| `stt.openai.streaming_model` | `gpt-live-transcribe` | — | — |
| `HERMES_LOCAL_STT_LANGUAGE` | — | ISO | usado se nenhuma dica no config |
| `HERMES_LOCAL_STT_COMMAND` | — | template | CLI local |
| `STT_GROQ_MODEL` / `STT_OPENAI_MODEL` | `whisper-large-v3-turbo` / `whisper-1` | — | overrides |
| `GROQ_BASE_URL` / `STT_OPENAI_BASE_URL` | APIs oficiais | URL | endpoints |
| `HERMES_VOICE_DEBUG=1` | — | — | diagnóstico VAD em stderr |
(fonte: user-guide/features/voice-mode.md § Configuration Reference; § Barge-in; § Live transcription (streaming STT); § Desktop remote; § Desktop: GPT-Live voice chat mode; § Voice chat model; guides/use-voice-mode-with-hermes.md § Step 5; user-guide/features/tts.md § Voice Message Transcription (STT) § Configuration; § Provider Details)

### 3.5 TTS (`tts:`)
| Chave | Default | Valores/efeito |
|---|---|---|
| `tts.provider` | `"edge"` | `edge`\|`elevenlabs`\|`openai`\|`minimax`\|`mistral`\|`gemini`\|`xai`\|`deepinfra`\|`neutts`\|`kittentts`\|`piper`\|`nous`\|nome command/plugin |
| `tts.speed` | `1.0` | global; provider-specific vence |
| `tts.edge.voice` | `en-US-AriaNeural` | 322 vozes, 74 idiomas |
| `tts.elevenlabs.voice_id` / `model_id` | `pNInz6obpgDQGcFmaJgB` / `eleven_multilingual_v2` | — |
| `tts.openai.model` / `voice` / `base_url` | `gpt-4o-mini-tts` / `alloy` / `https://api.openai.com/v1` | `pcm_sample_rate` 24000; `speed` 0.25–4.0 |
| `tts.minimax.region` / `model` / `voice_id` | `global` / `speech-02-hd` / `English_expressive_narrator` | — |
| `tts.mistral.model` / `voice_id` | `voxtral-mini-tts-2603` / `c69964a6-...` (Paul) | — |
| `tts.gemini.model` / `voice` | `gemini-2.5-flash-preview-tts` / `Kore` | `audio_tags`, `persona_prompt_file` |
| `tts.xai.voice_id` / `language` | `eve` / `en` (BCP-47 ou `auto`) | `speed` 0.7–1.5, `sample_rate` 24000 |
| `tts.neutts.model` / `device` | `neuphonic/neutts-air-q4-gguf` / `cpu` | — |
| `tts.kittentts.model` / `voice` | `KittenML/kitten-tts-nano-0.8-int8` / `Jasper` | — |
| `tts.piper.voice` | `en_US-lessac-medium` | nome ou `.onnx` absoluto; `voices_dir` padrão `~/.hermes/cache/piper-voices/` |
| `tts.streaming.min_len` | `20` | ~6 p/ CJK |
| `tts.<provider>.max_text_length` | ver limites | só inteiros positivos |
| `tts.keep_warm_seconds` | `60` | `0` descarrega imediato (Piper/KittenTTS) |
| `auxiliary.tts_audio_tags` | modelo principal | reescrita de tags |
(fonte: user-guide/features/tts.md § Configuration; § Input length limits; § Warm-up and unload via speech toggles (local engines))

Limites de entrada (chars): Edge 5000, OpenAI 4096, xAI 15000, MiniMax 10000, Mistral 4000, Gemini 32000, NeuTTS 2000, KittenTTS 2000, Piper 5000; ElevenLabs por `model_id` (flash_v2_5 40000, flash_v2 30000, multilingual_v2 10000, v3 5000). Textos maiores são divididos em chunks por sentença. (fonte: user-guide/features/tts.md § Input length limits)

Command provider TTS: `timeout` 120 (idle), `output_format` `mp3`, `voice_compatible` `false`, `max_text_length` 5000, `env_passthrough`, `warm_command`/`release_command`. STT command: `timeout` 300, `format` `txt`, `language` `en`, `normalize` `false`. (fonte: user-guide/features/tts.md § Optional keys; § STT command-provider optional keys)

---

## 4. Armadilhas e avisos

**Dependências de sistema**
- ffmpeg: obrigatório para voice bubble no Telegram com Edge (padrão), MiniMax, xAI, Gemini (PCM→Opus), NeuTTS, KittenTTS, Piper e servidores OpenAI-compatíveis sem Opus; sem ele o áudio vai como arquivo comum (player retangular). OpenAI, ElevenLabs e Mistral produzem Opus nativo. (fonte: user-guide/features/tts.md § Telegram Voice Bubbles & ffmpeg)
- ffmpeg também é exigido para re-encode/divisão de gravações longas acima do limite do provedor STT. (fonte: user-guide/features/voice-mode.md § Long recordings and upload limits)
- Chromium no Linux pode exigir libs: `npx playwright install-deps chromium`. (fonte: user-guide/features/browser.md § Local Chromium (default))
- Ubuntu 23.10+ com `kernel.apparmor_restrict_unprivileged_userns=1`, usuário não-root: o Chromium gerenciado sai com `FATAL: No usable sandbox!`; use `browser.executable_path: /usr/bin/chromium` (documentado no contexto do Bot Screen). (fonte: user-guide/features/bot-screen.md § Browser sessions that survive the handoff)
- Docker: "inclui um subconjunto curado e **desabilita instalações on-demand**" para voz — quais engines estão no subconjunto: não documentado. (fonte: user-guide/features/voice-mode.md § Python Packages)
- PortAudio só para CLI; Hermes em Docker num desktop Linux precisa acesso ao socket de áudio do host (ver `user-guide/docker.md`). (fonte: user-guide/features/voice-mode.md § "No audio device found" (CLI))

**Headless / Docker**
- `browser.headed: true` não tem efeito sem display (sempre headless). (fonte: user-guide/features/browser.md § Headed mode)
- `/browser connect` não é despachado pelo gateway. (fonte: user-guide/features/browser.md § Your own browser via CDP)
- Clipboard de imagem não funciona via SSH. (fonte: user-guide/features/vision.md § SSH & Remote Sessions)
- Sidecar local + Hermes em Docker/VPS: o agente alcança loopback e LAN do host mesmo com `security.allow_private_urls` desligado; desligue `browser.auto_local_for_private_urls` se não quiser. URLs de metadata cloud (`169.254.169.254`, `metadata.google.internal`) escritas no código são sempre recusadas, mas redirecionamento feito pela própria página não. (fonte: user-guide/features/browser.md § Hybrid routing; § Local Chromium (default))
- Real-profile browsing: o doc só cobre copiar o perfil ativo do browser padrão do SO (Chrome, Edge, Brave, Brave Origin, Chromium); uso em servidor sem browser desktop não documentado. Em cron/sessões sem ninguém para responder, sites que exigem login/2FA precisam do credential vault. (fonte: user-guide/features/browser.md § Scheduled and unattended runs)

**Custos**
- Sessões cloud de browser consomem créditos; liberadas no fim da conversa, após `inactivity_timeout` e ao sair. (fonte: user-guide/features/browser.md § Cloud browsers; § Limitations)
- Browserbase faz fallback automático (desliga keepAlive, depois proxies) em planos sem recurso pago. (fonte: user-guide/features/browser.md § Browserbase)
- Web: cache evita repetir chamadas pagas (TTL 20 min); para dados ao vivo reduza TTL. (fonte: user-guide/features/web-search.md § Result caching)
- x_search: com `XAI_API_KEY` configurada é cobrado na API medida mesmo tendo assinatura. (fonte: user-guide/features/x-search.md § Authentication)
- Visão: embed nativo é reenviado em toda chamada da sessão; um loop em subagente já gastou 158 chamadas em cinco arquivos (motivo do cap 3). (fonte: user-guide/features/vision.md § Native embeds ride the session)
- GPT-Live: $0.05/min de sessão, inclusive ocioso. (fonte: user-guide/features/voice-mode.md § Desktop: GPT-Live voice chat mode)
- Image gen: `provider: nous` ignora `FAL_KEY`; `provider: fal` sem `FAL_KEY` erra (não reroteia). (fonte: user-guide/features/image-generation.md § Configure and Pick a Model)

**Limites de provedores**
- Upload STT: OpenAI e Groq 25 MB; Mistral 500 MB (60 min); xAI 500 MB; ElevenLabs ~5 GB. `gpt-4o-transcribe`/`gpt-4o-mini-transcribe` ~7.5 min; `whisper-1` 10 min. Local sem limite. (fonte: user-guide/features/voice-mode.md § Long recordings and upload limits)
- Streaming STT `openai` precisa de `OPENAI_API_KEY` próprio (gateway gerenciado Nous serve só transcrição de arquivo); `xai` live precisa `XAI_API_KEY` (OAuth não). (fonte: user-guide/features/voice-mode.md § Live transcription (streaming STT))
- KittenTTS indisponível em macOS Intel e Windows ARM64. (fonte: user-guide/features/tts.md § Configuration)
- NeuTTS: dependência declarada requer Python < 3.14, runtime Hermes requer 3.14 → o extra **não instala** NeuTTS; use outro provedor ou um command provider em ambiente Python separado. (fonte: guides/use-voice-mode-with-hermes.md § Local NeuTTS (optional))
- Biblioteca de vozes ElevenLabs via API só em planos pagos. (fonte: user-guide/features/tts.md § ElevenLabs: agent-selected voices)
- Lightpanda: sem screenshots, uma página por sessão. (fonte: user-guide/features/browser.md § Limitations)
- xAI web search é gerado por LLM (URLs podem ser manipuladas por prompt injection na query). (fonte: user-guide/features/web-search.md § xAI (Grok), caution "Trust model")
- Backends Responses (ex. `openai-codex`) só aceitam JPEG/PNG/GIF/WebP inline; SVG é rasterizado se houver `cairosvg`/`svglib`+`reportlab`/`rsvg-convert`/`inkscape`, senão vira placeholder. (fonte: user-guide/features/vision.md § SVG and other non-raster images on Responses backends)
- Gateway: cópia retida de imagem é removida após 24 h; follow-up depois disso vê `[screenshot]`. (fonte: user-guide/features/vision.md § Images in follow-up turns)

**Segurança**
- Command providers TTS/STT rodam shell com permissões do usuário; segredos do Hermes são removidos do ambiente filho; chaves gerenciadas (ex. `OPENAI_API_KEY`) são recusadas em `env_passthrough`. (fonte: user-guide/features/tts.md § Custom command providers; § Security)
- Real profile = agente age com seus logins; não é fronteira de isolamento. (fonte: user-guide/features/browser.md § Real profile browsing)

---

## 5. Diagnóstico

| Sintoma | Causa | Correção | Verificação |
|---|---|---|---|
| Agente não tem browser num chat do gateway | plataforma sem toolset `terminal` ou `browser` desabilitado | habilitar `terminal` e Browser Automation em `hermes tools` p/ a plataforma | ferramenta `browser_exec` aparece (fonte: user-guide/features/browser.md § How `browser_exec` works; § Turning browsing off) |
| Browser tool retorna dica de Chromium ausente | instalado com `--skip-browser` ou download falhou | `hermes pm install chromium`; libs `npx playwright install-deps chromium` | `/browser status`, `hermes doctor` (fonte: user-guide/features/browser.md § Local Chromium (default)) |
| Provedor cloud erra com "run hermes tools" | `browser.cloud_provider` selecionado sem chave | adicionar chave ou trocar seleção em `hermes tools` | — (fonte: user-guide/features/browser.md § Cloud browsers) |
| `"Blocked: URL targets a private or internal address"` | `auto_local_for_private_urls: false` | reativar sidecar ou `security.allow_private_urls: true` | — (fonte: user-guide/features/browser.md § Hybrid routing) |
| `/browser connect` → connection refused | Chrome 136+ ignora debug port no perfil padrão | usar `--user-data-dir` dedicado | `curl http://127.0.0.1:9222/json/version` (fonte: user-guide/features/browser.md § Your own browser via CDP) |
| Lightpanda configurado mas não usado | sombreado por cloud/CDP/real profile | remover override | `/browser status`, `hermes doctor` (fonte: user-guide/features/browser.md § Lightpanda local engine) |
| Primeiro resultado diz `real_profile_unavailable` | perfil não copiável (lock Windows, browser não-Chromium, pin inválido, DB corrompido) | fechar browser / corrigir pin / usar `/browser connect` | mensagem no resultado (fonte: user-guide/features/browser.md § Real profile browsing) |
| `web_search` → `{"success": false}` (SearXNG) | URL inalcançável, JSON desativado (403) ou container parado | corrigir `SEARXNG_URL`; adicionar `json` em `formats`; `docker ps \| grep searxng` | `curl -s "http://localhost:8888/search?q=test&format=json"` (fonte: user-guide/features/web-search.md § Troubleshooting) |
| `web_extract` diz "search-only backend" | backend só-search | `web.extract_backend: "firecrawl"` (etc.) | `python -m tools.web_tools` (fonte: user-guide/features/web-search.md § Troubleshooting) |
| Extract com `[TRUNCATED]` | página acima do orçamento | `web.extract_char_limit` ou `char_limit`; `read_file` no caminho indicado | — (fonte: user-guide/features/web-search.md § Troubleshooting) |
| Resultado cita `rescued_from` / `backend_error` | backend escolhido falhou, keyless ring atendeu | verificar chave/gateway | próxima chamada tenta o backend de novo (fonte: user-guide/features/web-search.md § Auto-detection) |
| Imagens rejeitadas (`server_error`) num backend | backend aceita texto mas não imagem nativa | `auxiliary.vision` apontando outro provedor + `agent.image_input_mode: text` | — (fonte: user-guide/features/vision.md § Image Routing) |
| `vision_analyze refused: this image has already been loaded...` | cap `max_calls_per_image` | ajustar `vision.max_calls_per_image` | — (fonte: user-guide/features/vision.md § Native embeds ride the session) |
| Modelo diz figura "unreadable" | downscale para 256 KB | `vision.embed_target_bytes: 1048576` | — (fonte: idem) |
| Voz recebida não é transcrita | STT indisponível | instalar `faster-whisper` ou `GROQ_API_KEY`/`VOICE_TOOLS_OPENAI_KEY` | `tail -f ~/.hermes/logs/gateway.log` (fonte: user-guide/features/voice-mode.md § Bot hears me but doesn't respond) |
| Erro `stt is configured to use <provider> ... Run 'hermes tools' to change it.` | seleção explícita não roda | corrigir dependência/chave ou trocar em `hermes tools` | — (fonte: user-guide/features/tts.md § Fallback Behavior) |
| Download do modelo whisper falha | `huggingface.co` inacessível | `HF_ENDPOINT` + `HF_HUB_DISABLE_XET=1` no ambiente do serviço | — (fonte: user-guide/features/tts.md § Provider Details) |
| Transcreve mas não fala | TTS falhando (chave/quota) ou sem ffmpeg nos caminhos Edge | checar config/chave; instalar ffmpeg | logs; Edge é o fallback padrão (fonte: guides/use-voice-mode-with-hermes.md § Common failure modes; user-guide/features/voice-mode.md § Bot responds in text but not in voice channel) |
| Áudio chega como arquivo, não voice bubble (Telegram) | sem ffmpeg (Edge/MiniMax/NeuTTS/KittenTTS/Piper) ou command provider sem `voice_compatible` | `sudo apt install ffmpeg` ou trocar p/ OpenAI/ElevenLabs/Mistral | — (fonte: user-guide/features/tts.md § Telegram Voice Bubbles & ffmpeg; § Behavior notes) |
| Fala em velocidade/tom errados (servidor OpenAI-compatível) | sample rate PCM não reportado | `tts.openai.pcm_sample_rate` | — (fonte: user-guide/features/tts.md § Audio Tags, parágrafo "Streaming sample rate") |
| `400 consent_required` | servidor exige atestado p/ voz clonada | `tts.openai.consent_attestation` | — (fonte: user-guide/features/tts.md, parágrafo "Cloned-voice consent") |
| Whisper gera texto fantasma | ruído/silêncio | ambiente mais quieto, `silence_threshold` maior, outro modelo | filtro de 26 frases já ativo (fonte: user-guide/features/voice-mode.md § Hallucination Filter; § Whisper returns garbage text) |
| "No audio device found" (CLI) | PortAudio ausente | `sudo apt install portaudio19-dev` | — (fonte: user-guide/features/voice-mode.md § Troubleshooting) |
| Command STT: "wrote no output file and produced no stdout" | comando não gerou transcrição | ajustar comando/`format` | — (fonte: user-guide/features/tts.md § How the transcript is read back) |

---

## 6. Outras features (uma entrada cada)

**Image Generation** — ferramenta `image_generate` (gera e edita). Seleção única `image_gen.provider` (`nous`, `fal`, `openai`, `xai`, `krea`, `openrouter`, `meta-ai`, ...) + `image_gen.model` (padrão `fal-ai/flux-2/klein/9b`) + `image_gen.max_parallel_requests` (4), via `hermes tools` → 🎨 Image Generation. Chaves: `FAL_KEY`, `OPENAI_API_KEY`, xAI OAuth, `KREA_API_KEY`, `MODEL_API_KEY` (Meta). Endpoint OpenAI-compatível próprio: `image_gen.openai.base_url` + `key_env`. Upscale só com `upscale: true`. Debug `IMAGE_TOOLS_DEBUG=true` → `./logs/image_tools_debug_<session_id>.json`. Pegadinha: a seleção gravada manda — trocar chaves no `.env` não reroteia; Codex-auth trata qualidade/tamanho como sugestão. Entrega WhatsApp = media message. (fonte: user-guide/features/image-generation.md § Configure and Pick a Model; § Custom OpenAI-compatible image endpoint; § Upscaling; § Debugging; § Platform Delivery)

**Document Extraction** — `read_file` converte `.ipynb`, `.docx`, `.xlsx`, SQLite (stdlib, sempre) e PDF/Office legado/ODF/RTF/EPUB via `firecrawl-anydoc` (instalado lazy se `security.allow_lazy_installs`). Lê só camada de texto: PDFs escaneados geram aviso `EXTRACTION COVERAGE WARNING` (>20% ou 10+ páginas sem texto), que exige poppler (`pdftotext`; sem ele o check é pulado). Recuperação: `pdftoppm -jpeg -r 150 -f N -l M doc.pdf $TMPDIR/page` + `vision_analyze`, ou skill `ocr-and-documents` (marker-pdf, ~3–5 GB). Limite 50 MB. Funciona com terminal Docker/Modal/SSH. (fonte: user-guide/features/document-extraction.md § Supported formats; § Scanned PDFs: the coverage warning)

**Computer Use** — toolset `computer_use` falando MCP stdio com `cua-driver` (instalado por padrão pelo PM em glibc Linux/macOS/Windows; `hermes computer-use install|status|doctor`; opt-out `--skip-computer-use`). Ativar: `hermes -t computer_use chat` ou adicionar ao toolset. Linux exige display (`DISPLAY` ou Wayland + XWayland, AT-SPI); em servidor headless o display vem do Bot Screen. Config `computer_use.permission_mode` (`standard`|`bounded` + `capability_manifest`). Pegadinha: ações destrutivas exigem aprovação e em execuções headless/cron são **recusadas** (salvo `--yolo`); para tarefas só web use `browser`. (fonte: user-guide/features/computer-use.md § Enabling; § Permission modes; § Safety; § Limitations)

**LSP** — language servers (ty, tsrs, gopls, rust-analyzer...) alimentam `lsp_diagnostics` após `write_file`/`patch`; só roda dentro de repositório git (dormente em gateway com cwd = home). `lsp.enabled: true` (padrão), `install_strategy: auto` (instala em `<HERMES_HOME>/lsp/bin`), `lsp.trusted_workspaces`. Pegadinha: workspaces não confiáveis (incluindo cron e workers Kanban) só iniciam servidores seguros; demais são pulados. CLI `hermes lsp status|install <id>|restart`. (fonte: user-guide/features/lsp.md § When LSP runs; § Workspace trust; § CLI; § Configuration)

**X Search** — ferramenta `x_search` (xAI Responses, `https://api.x.ai/v1/responses`), auto-habilitada com `XAI_API_KEY` ou `hermes auth add xai-oauth`; toggle em `hermes tools` → 🐦 X (Twitter) Search. Config `x_search.model` (`grok-4.5`), `timeout_seconds` (180, mín 30), `retries` (2), `reasoning_effort`. Pegadinha: com ambos, a chave API vence (OAuth dá respostas degradadas sem citações); `degraded: true` = resposta sem fonte; é só leitura (ações usam skill `xurl`). Obs.: a seção "Enabling the tool" diz que OAuth é preferido quando ambos existem — contradiz a seção Authentication. (fonte: user-guide/features/x-search.md § Authentication; § Enabling the tool; § Configuration; § Troubleshooting)

**Kanban** — quadro de tarefas durável em SQLite (`~/.hermes/kanban.db`; boards extras em `~/.hermes/kanban/boards/<slug>/`) onde perfis nomeados são workers (`hermes -p <assignee> chat -q`) e dirigem o quadro via toolset `kanban_*`; humanos via `hermes kanban …`, `/kanban` ou dashboard (`hermes dashboard`, `http://127.0.0.1:9119`). Início: `hermes kanban init`, `hermes gateway start`, `hermes kanban create "..." --assignee <perfil>`. Dispatcher roda no gateway (`kanban.dispatch_in_gateway: true`, tick `dispatch_interval_seconds: 60`); sem gateway, tarefas `ready` ficam paradas. Pegadinhas: sob systemd, workers precisam do bus do usuário — `sudo loginctl enable-linger <user>`; `hermes kanban daemon` está deprecado; não rodar dispatcher no gateway e daemon juntos. Multi-gateway: só um gateway despacha, os demais `kanban.dispatch_in_gateway: false` (ou `HERMES_KANBAN_DISPATCH_IN_GATEWAY=false`). Worker lanes: env `HERMES_KANBAN_TASK`, `HERMES_KANBAN_DB`, `HERMES_KANBAN_WORKSPACE` etc.; assignee não resolvido fica em `ready` com `skipped_nonspawnable`. Workspace `scratch` é apagado ao concluir. (fonte: user-guide/features/kanban.md § Two surfaces; § Core concepts; § Quick start; § Gateway-embedded dispatcher (default); § Workers and systemd cgroups; user-guide/features/kanban-multi-gateway.md § Single-dispatcher posture; user-guide/features/kanban-worker-lanes.md § What a lane provides; user-guide/features/kanban-tutorial.md § Setup)

**Mixture of Agents** — provedor virtual `moa`; presets em `moa.presets.<nome>` com `reference_models` e `aggregator` (provider/model); seleção `/model <preset> --provider moa`, `hermes moa configure`, `/moa <prompt>` (one-shot). Padrão: referências `openai-codex:gpt-6.1-sol` e `openrouter:deepseek/deepseek-v4-pro`, agregador `openrouter:anthropic/claude-opus-4.8`. Pegadinha de custo: o agregador é cobrado pela execução inteira (roda todo o loop de ferramentas), mesmo que o modelo principal esteja em assinatura. (fonte: user-guide/features/mixture-of-agents.md § Select a MoA preset as your model; § Configure presets; info "Who pays for a MoA run")

**Deliverable Mode** — no gateway, caminhos absolutos/`~/` com extensão suportada mencionados em texto puro na resposta são extraídos e enviados como anexos nativos (imagens inline, áudio como voz/áudio, docs como arquivo). Sem config; o agente precisa ser incentivado (prompt, `SOUL.md`, `agent.personalities`). Pegadinhas: caminhos dentro de blocos/inline code são ignorados; `.py`/`.log` excluídos; artefatos Kanban via `kanban_complete(artifacts=[...])`, arquivos inexistentes são pulados em silêncio. (fonte: user-guide/features/deliverable-mode.md § How it works; § Supported file extensions; § Kanban: artifacts ride completion notifications)

**Wake Word** — hotword on-device ("hey hermes") que abre sessão de voz no CLI/TUI/desktop; `wake_word.enabled` (padrão `false`), `/wake on|off|status`, `provider: auto` (openWakeWord → sherpa → Porcupine com `PORCUPINE_ACCESS_KEY`), `sensitivity` 0.6, `capture: auto|local|client`. Pegadinha: backend headless/Docker sem microfone falha com "Failed to open the wake-word microphone" — use `capture: client` (desktop transmite PCM via `wake.feed`); instalação do engine respeita `security.allow_lazy_installs`. Não se aplica a Telegram/WhatsApp. (fonte: user-guide/features/wake-word.md § How it works; § Remote desktop (client capture); § Engines; § Configuration)

**Codex App-Server Runtime** — opt-in que entrega turnos `openai/*`/`openai-codex/*` ao `codex app-server`; requer `npm i -g @openai/codex` (≥0.130.0) e `codex login` (separado de `hermes auth add openai-codex`). Ativar com `/model --runtime codex_app_server` (grava `model.openai_runtime: codex_app_server`; vale na próxima sessão). Pegadinhas: indisponíveis `delegate_task`, `memory`, `session_search`, `todo` e **todas as ferramentas de browser**; em gateway/cron/workers defina `model.codex_bin` se `codex` não estiver no `PATH`; global afeta workers Kanban. (fonte: user-guide/features/codex-app-server-runtime.md § Prerequisites; § Enabling; § What's NOT available on this runtime; § Trade-offs)

**Batch Processing** — `python batch_runner.py --dataset_file=... --batch_size=... --run_name=... [--model ...] [--num_workers 4] [--resume]` processa JSONL com campo `prompt` gerando trajetórias ShareGPT; padrão `--base_url https://openrouter.ai/api/v1`, `--max_turns 10`, distribuições de toolsets (`--list_distributions`). Uso: dados de treino/avaliação, não operação do homelab. Pegadinha: muitas sessões concorrentes multiplicam custos de modelo e ferramentas. (fonte: user-guide/features/batch-processing.md § Quick Start; § Configuration Options)

**Skins** — aparência do CLI (cores, spinner, branding); `/skin <nome>` ou `display.skin` (`default`, `ares`, `mono`, `slate`, `daylight`, `warm-lightmode`, `poseidon`, `sisyphus`, `charizard`); custom em `~/.hermes/skins/<nome>.yaml`. Pegadinha: no Desktop `default` = tema Nous, não o dourado (esse é `classic`). Sem efeito em gateway. (fonte: user-guide/features/skins.md § Change skins; § Built-in skins; § On the Desktop app)

**Pets** — mascote animado cosmético (petdex) no CLI/TUI/desktop; `hermes pets install <slug> --select`, `hermes pets doctor`; grava `display.pet.slug`/`display.pet.enabled`; desligado por padrão, sem efeito em tokens. Pegadinha: sem TTY (pipe/redirect) não renderiza. (fonte: user-guide/features/pets.md § How it works; § Rendering; § Quick start (CLI))

**Language Packs** — 17 idiomas de UI (`display.language`; `HERMES_LANGUAGE` no `.env` sobrepõe); packs são plugins com `provides_locales` ou overlay `<HERMES_HOME>/locales/<lang>.yaml`. Traduz só texto estático da UI (inclusive respostas do gateway), não as respostas do agente. Pegadinha: reiniciar gateways/TUIs após instalar; placeholder divergente cai para inglês. (fonte: user-guide/features/language-packs.md § Where languages come from; § Using a pack; § Troubleshooting) Se pt-BR está entre os 17 bundled: não documentado nesta página (o exemplo de lista mostra `en, af, ar, de, es, ...`).

**Spotify** — plugin oficial (`hermes plugins install spotify`, por perfil), toolset `hermes tools enable spotify`, login `hermes spotify login` (PKCE; requer app próprio no dashboard Spotify, redirect `http://127.0.0.1:43827/spotify/callback`; `HERMES_SPOTIFY_CLIENT_ID` salvo no `.env`). Playback exige Premium e dispositivo Spotify Connect ativo (senão 403). Pegadinha headless/SSH: o listener roda no host remoto na porta 43827 — use `ssh -N -L 43827:127.0.0.1:43827 user@remote-host`. Verificar: `hermes spotify status`. (fonte: user-guide/features/spotify.md § Install; § Prerequisites; § Setup; § Running over SSH / in a headless environment; § Verify)

**Bot Screen** — em gateway Linux headless, cada perfil ganha um desktop Xfce sobre TigerVNC transmitido ao Hermes Desktop, para ver/assumir (login, 2FA, CAPTCHA) e devolver controle; requer pacotes no host (Debian: `tigervnc-standalone-server xfce4-panel xfwm4 xfdesktop4 xfce4-settings xfce4-terminal dbus-x11 x11-xserver-utils x11-utils xauth fonts-dejavu-core`), Computer Use e ~1.1–1.5 GB RAM por tela com browser. CLI `hermes computer-use screen status|start|stop|install`. Config `bot_desktop.auto_start` (padrão off), `idle_stop_minutes` (30), `min_free_memory_mb` (1536), `placement` (`auto`|`gateway`|`terminal`). Docker oficial: gateway sem root e sem sudo → rodar `docker exec -u 0 <container> apt-get install -y …` ou usar tags `:latest-desktop`; build próprio `--build-arg HERMES_BOT_DESKTOP=1`. Com `terminal.backend: docker` a tela roda dentro do sandbox (imagem `nousresearch/hermes-sandbox:desktop`); Modal/Daytona/Vercel recusam. Pegadinha: não é fronteira de segurança (mesmo usuário do SO; porta DevTools do Chromium visível a qualquer usuário local). (fonte: user-guide/features/bot-screen.md § Requirements; § Baking the packages into a container image; § CLI; § Where the screen runs; § The sandbox image)

**Overview** — `hermes setup --portal` configura provedor de modelo + as quatro ferramentas do Tool Gateway (web search, image gen, TTS, browser) num comando. (fonte: user-guide/features/overview.md § Features Overview, tip)

---

## 7. Lacunas e contradições

1. **Número de provedores TTS:** `tts.md` diz "eleven providers" (inclui DeepInfra); `overview.md` diz "ten native provider options" (sem DeepInfra); o comentário de `tts.provider` em `voice-mode.md` lista 10 valores sem `deepinfra`. (fonte: user-guide/features/tts.md § Text-to-Speech; user-guide/features/overview.md § Media & Web; user-guide/features/voice-mode.md § config.yaml)
2. **NeuTTS:** `voice-mode.md` e o guia o recomendam como TTS local grátis e mostram config `tts.provider: neutts`, mas o próprio guia diz que a dependência requer Python < 3.14 e o runtime Hermes é 3.14 — o extra não instala. (fonte: guides/use-voice-mode-with-hermes.md § Local NeuTTS (optional); § Provider recommendations)
3. **x_search precedência de credencial:** § Authentication diz que `XAI_API_KEY` vence quando ambos existem; § Enabling the tool diz "If both end up configured, OAuth is preferred at call time". (fonte: user-guide/features/x-search.md)
4. **Image generation:** `overview.md` e o frontmatter falam em "FAL.ai — 11 models"; a página documenta também OpenAI, xAI, Krea, OpenRouter, Meta, Codex-auth e Nous. (fonte: user-guide/features/overview.md; user-guide/features/image-generation.md)
5. **Overview do browser** lista "Browserbase, Browser Use, CDP ou local Chromium", omitindo Firecrawl, Nous, Lightpanda e perfil real. (fonte: user-guide/features/overview.md § Media & Web vs user-guide/features/browser.md)
6. **Privileged intents Discord:** guia diz habilitar os três; `voice-mode.md` diz Server Members só se `DISCORD_ALLOWED_USERS` usa nomes. (fonte: guides/use-voice-mode-with-hermes.md § Required Discord permissions; user-guide/features/voice-mode.md § 2. Privileged Gateway Intents)
7. **Nome da chave OpenAI STT:** tabela do `tts.md` indica `VOICE_TOOLS_OPENAI_KEY` ou `OPENAI_API_KEY`; `voice-mode.md` só cita `VOICE_TOOLS_OPENAI_KEY`. Para TTS OpenAI só `VOICE_TOOLS_OPENAI_KEY` é citado (fallback para `OPENAI_API_KEY` não documentado). (fonte: user-guide/features/tts.md § Voice Message Transcription (STT); user-guide/features/voice-mode.md § API Keys)
8. **WhatsApp e `/voice`:** comandos `/voice on|tts|off` e modos documentados apenas para Telegram e Discord; comportamento no WhatsApp não documentado (só a entrega MP3 e a transcrição de mensagens de voz). (fonte: user-guide/features/voice-mode.md § Commands; user-guide/features/tts.md § Platform Delivery)
9. **Docker + voz:** "subconjunto curado" de dependências de voz na imagem Docker não é especificado (faster-whisper, Piper, edge-tts?) — não documentado; instalações on-demand ficam desabilitadas. (fonte: user-guide/features/voice-mode.md § Python Packages)
10. **ffmpeg na imagem Docker:** presença não documentada nestes arquivos.
11. **Vozes Edge em pt-BR / idioma STT pt:** só existe a afirmação "322 voices, 74 languages"; nomes de voz pt-BR não documentados.
12. **Configuração detalhada de `auxiliary.vision`** está em `user-guide/configuration.md` (fora deste lote).
13. **`voice.client_direct` default:** apenas o exemplo `false` para forçar relay é dado; o default (ligado) é inferido do texto "There is nothing to configure on the client".
14. **Bot Screen vs Computer Use (sandbox):** Bot Screen diz que `nousresearch/hermes-sandbox:desktop` é a imagem padrão para Docker, Modal, Daytona, Singularity, mas também que Modal/Daytona/Vercel não podem hospedar display — a imagem é padrão, mas a tela é recusada nesses backends. (fonte: user-guide/features/bot-screen.md § Where the screen runs; § The sandbox image)
15. **Prioridade STT local > groq > openai** (voice-mode) vs ordem de autodetecção mais longa (tts.md cita mistral e xAI "after Mistral"); ordem completa entre todos os provedores cloud não documentada explicitamente. (fonte: user-guide/features/voice-mode.md § STT Provider Comparison; user-guide/features/tts.md § Provider Details; § Fallback Behavior)
