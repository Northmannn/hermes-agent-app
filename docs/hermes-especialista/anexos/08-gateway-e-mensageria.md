# 08 — Gateway de mensageria e plataformas de homelab (Hermes Agent)

Escopo: o processo `hermes gateway` e as plataformas mais usadas em homelab (Telegram, WhatsApp/Baileys, WhatsApp Cloud API, Webhooks, Email, Signal, Home Assistant, Open WebUI/API server, ntfy, SMS/Twilio). Base: docs em `website/docs/` do repositório `NousResearch/hermes-agent` (commit a58c96e). Caminhos de fonte abaixo são relativos a `website/docs/`. Abreviações: `MSG/` = `user-guide/messaging/`; `TEAM` = `guides/team-telegram-assistant.md`.

---

## 1. Modelo mental

### 1.1 O que é o gateway
- Um **único processo em background** que conecta todas as plataformas configuradas, gerencia sessões, roda os cron jobs e entrega mensagens de voz. (fonte: MSG/index.md § Messaging Gateway)
- Cada adapter de plataforma recebe mensagens → *session store por chat* → `AIAgent` (`run_agent.py`). O gateway também roda o **scheduler de cron, que dá tick a cada 60 s**. (fonte: MSG/index.md § Architecture)
- Agentes rodam como **threads dentro do único processo do gateway**; os únicos processos-filho são subprocessos de ferramentas (terminal, browsers), que nunca guardam credenciais de provedor. (fonte: MSG/index.md § macOS (launchd), tip "Picking up new credentials")
- Cada plataforma tem seu toolset: `hermes-telegram`, `hermes-whatsapp` (compartilhado por Baileys e Cloud API), `hermes-signal`, `hermes-sms`, `hermes-email`, `hermes-homeassistant` (plugin), `hermes-webhook`, `hermes-api-server` (remove `clarify` e `text_to_speech`). Todos "Full tools including terminal", exceto as ressalvas citadas. (fonte: MSG/index.md § Platform-Specific Toolsets)
- Status "Saved" no Desktop/dashboard significa só credenciais salvas, não gateway rodando. Credenciais salvas por `hermes gateway setup` podem habilitar uma plataforma sem entrada `platforms` no `config.yaml`; `platforms.<name>.enabled: false` explícito ainda desabilita. Outro profile nunca herda credenciais do processo. (fonte: MSG/index.md § Messaging status in Desktop and the dashboard)
- `platforms.<name>.enabled: false` é autoritativo: credenciais no `.env` (`TELEGRAM_BOT_TOKEN`, `HASS_TOKEN`, `EMAIL_*`, `TWILIO_ACCOUNT_SID`…) ficam disponíveis para ferramentas send-only mas **não iniciam** o adapter; o gateway loga um WARNING por plataforma. Omitir a chave `enabled` mantém o comportamento "credencial presente → adapter inicia". (fonte: MSG/index.md § Disabling a platform whose credentials are still in `.env`)

### 1.2 Como iniciar e supervisionar
| Comando | Efeito |
|---|---|
| `hermes gateway` | roda em foreground (também aparece como `hermes gateway run`) |
| `hermes gateway setup` | wizard interativo de plataformas; oferece iniciar/reiniciar ao fim |
| `hermes gateway install` | instala **serviço de usuário** (Linux, systemd) / launchd (macOS) / Scheduled Task (Windows) |
| `sudo hermes gateway install --system` | Linux: serviço de sistema que sobe no boot (roda como seu usuário) |
| `hermes gateway start\|stop\|status` | gerencia o serviço padrão; `--system` para o de sistema |
| `hermes gateway restart` | reinício com drenagem (SIGUSR1), espera e verifica o substituto |
| `hermes gateway install --force` | regenera a unit (necessário após mudar `gateway.systemd_watchdog_seconds`) |
| `hermes gateway install --force-unit-path` | aponta deliberadamente um serviço existente para o `HERMES_HOME` atual |
| `hermes gateway ensure` | usado pelo Hermes Desktop para iniciar/entrar no gateway do profile |
(fonte: MSG/index.md § Gateway Commands; § Service Management; § Optional Linux event-loop watchdog; nota "Connecting Hermes Desktop"; MSG/webhooks.md § Agent not responding)

- **Usuário vs sistema:** user service para laptops/dev; system service para VPS/headless que deve voltar no boot sem depender de linger. Logs: `journalctl --user -u hermes-gateway -f` (user) e `journalctl -u hermes-gateway -f` (system). (fonte: MSG/index.md § Linux (systemd))
- **Lingering:** `sudo loginctl enable-linger $USER` mantém o user service rodando após logout e o inicia no boot. Para VM headless, user service + linger dá start-at-boot sem root e permite que `hermes update` reinicie o gateway sem privilégios. (fonte: MSG/index.md § Linux (systemd), tip "Headless VMs")
- Com system service, `hermes update` como não-root tenta `sudo systemctl` sem senha; se indisponível, pula o restart e imprime `sudo systemctl restart hermes-gateway`. Se o `ExecStart` instalado não bate com o que a instalação gera, deixa rodando e imprime `sudo env HERMES_HOME=<home> hermes gateway restart --system`. Alternativas: `sudo hermes update` ou sudoers (exemplo em `/etc/sudoers.d/hermes-gateway`):
  `hermes ALL=(root) NOPASSWD: /usr/bin/systemctl --no-ask-password reset-failed hermes-gateway*, /usr/bin/systemctl --no-ask-password start hermes-gateway*, /usr/bin/systemctl --no-ask-password restart hermes-gateway*` (fonte: MSG/index.md § Linux (systemd), tip "Headless VMs")
- Unit instalada: `KillMode=mixed` + `KillSignal=SIGTERM`, `Restart=always` com `RestartForceExitStatus`; `ExecStop=` grava marcador de parada planejada → `systemctl --user restart hermes-gateway` sai limpo (exit `0`, `gateway_state=stopped`). `systemctl reload hermes-gateway` = SIGUSR1 = drenar, sair e o supervisor relançar (**não** é reload de config em processo). Após atualizar, rode `hermes gateway restart` uma vez para pegar a unit regenerada (`hermes gateway status` avisa se está desatualizada). (fonte: MSG/index.md § Direct `systemctl restart` / `stop` exits cleanly)
- Múltiplas instalações (`HERMES_HOME` distintos): `~/.hermes` usa `hermes-gateway`; outras `hermes-gateway-<hash>`. Uma unit pertence ao `HERMES_HOME` que fixa; gateway de outro home recusa reescrevê-la (`gateway run`, `start`, `restart`, `install --force`). (fonte: MSG/index.md § Linux (systemd), info "Multiple installations")
- **Em container:** `hermes gateway install` e o wizard **recusam serviço de usuário** dentro de container (home bind-montado faria o `systemd --user` do host subir um segundo gateway no mesmo token). Rode `hermes gateway run` como processo principal com restart policy do container, ou em container com systemd como PID 1: `sudo hermes gateway install --system --run-as-user <user>`. (fonte: MSG/index.md § Linux (systemd), note "Inside a container")
- **Watchdog interno (todas as plataformas):** thread fora do loop sonda o asyncio a cada `gateway.loop_watchdog_probe_interval_s` (padrão 30 s); após `gateway.loop_watchdog_max_strikes` (padrão 3) falhas, despeja stacks no log, grava `gateway_state: degraded` / `exit_reason: loop_liveness_watchdog` em `gateway_state.json` e sai com código `75` para o supervisor reiniciar. Desligar: `gateway.loop_watchdog: false`. Housekeeping re-carimba `updated_at` a cada 60 s; se >120 s com processo vivo, `hermes gateway status` mostra `⚠ Gateway heartbeat stale` → reinicie. (fonte: MSG/index.md § Built-in event-loop liveness watchdog)
- **Watchdog systemd opcional (Linux):** `gateway.systemd_watchdog_seconds: 120` → unit com `Type=notify`, `NotifyAccess=main`, `WatchdogSec`; padrão `0` = `Type=simple`. Exige `hermes gateway install --force`. Com `Type=notify`, "ready" só após primeira tentativa de conexão de todos os adapters; usa `EXTEND_TIMEOUT_USEC` (boot multi-profile pode passar dos 90 s padrão). (fonte: MSG/index.md § Optional Linux event-loop watchdog)
- **Dump de stacks sob demanda:** `kill -USR2 <gateway pid>` anexa stacks em `~/.hermes/logs/gateway_faulthandler.log` sem parar o gateway. (fonte: MSG/index.md § Stack dump on demand (`SIGUSR2`))
- macOS: plist em `~/Library/LaunchAgents/ai.hermes.gateway.plist` captura `PATH`, `VIRTUAL_ENV`, `HERMES_HOME` no momento do install; reinstale após instalar ferramentas novas (Node, ffmpeg). Logs `~/.hermes/logs/gateway.log`. Windows: Scheduled Task `Hermes_Gateway`; `RestartOnFailure` cobre só o launcher, não reinicia gateway que crashou. (fonte: MSG/index.md § macOS (launchd); § Windows (Task Scheduler))

### 1.3 Mensagens → sessões
- Sessões persistem entre mensagens até serem resetadas. Sessão é por chat; topics/threads do Telegram têm chave isolada `agent:main:telegram:dm:{chat_id}:{thread_id}`. (fonte: MSG/index.md § Session Persistence; MSG/telegram.md § How it works)
- **Política de reset:** conversas do gateway **não resetam** por inatividade nem em fronteira diária. Use `/new` ou `/reset`. O core **ignora** `session_reset` legado (`session_reset.mode: idle|daily|both`), overrides e env vars de timer; startup e `hermes doctor` avisam. Para manter reset por tempo: `hermes plugins install hermes-session-reset-policy`. Compressão de contexto continua automática. (fonte: MSG/index.md § Session continuity)
- `/model` numa conversa persiste e **sobrevive a restart**; `/model reset` limpa o override; `/model <name> --global` grava em `config.yaml`; `--once` vale um turno. Prioridade: `/model` da sessão → `channel_overrides` → config global. (fonte: MSG/index.md § Persistent `/model` Overrides; § Per-Channel Model & System Prompt Overrides)
- `/resume` lista sessões nomeadas do chat; `/resume full` inclui não nomeadas; `/resume search <query>`; `/resume all` é admin-only. (fonte: MSG/index.md § Finding Past Sessions (`/resume`))
- **Ledger de entrega** (`state.db`): resposta final sobrevive a crash; at-least-once com prefixo "♻️ Recovered reply — … may be a duplicate" quando ambígua; flood control re-tentado após penalidade; outros erros com backoff 30 s, 2 min; 3 tentativas, frescor 24 h; linhas entregues podadas após 7 dias. Desligar: `gateway.delivery_ledger: false`. (fonte: MSG/index.md § Delivery Reliability)
- **Auto-resume após restart:** sessões com turno em andamento viram `restart_interrupted`; no boot o usuário recebe aviso e o turno retoma na próxima mensagem (log `Scheduled auto-resume for N restart-interrupted session(s)`). (fonte: MSG/index.md § Session resume across gateway restarts)
- `/bg <prompt>`: sessão isolada separada, mesma config; resultado volta ao mesmo chat ("✅ Background task complete" / "❌ Background task failed"). (fonte: MSG/index.md § Background Sessions)

### 1.4 Autorização
- **Padrão: nega todos** que não estejam em allowlist ou pareados por DM. Env vars `<PLATAFORMA>_ALLOWED_USERS`, `GATEWAY_ALLOWED_USERS` (todas), `GATEWAY_ALLOW_ALL_USERS=true` (não recomendado com terminal). (fonte: MSG/index.md § Security)
- **Pairing por DM:** desconhecido recebe código de uso único (ex. `XKGH5N7P`); aprovar com `hermes pairing approve telegram XKGH5N7P`; `hermes pairing list`; `hermes pairing revoke telegram 123456789`; `hermes pairing clear-pending`. Códigos expiram em 1 h, rate-limited, aleatoriedade criptográfica. **Email é exceção** (pairing opt-in). (fonte: MSG/index.md § DM Pairing; TEAM § Approach B)
- Detalhes adicionais do tutorial: 1 requisição por usuário a cada 10 min, máx. 3 códigos pendentes por plataforma, 5 tentativas de aprovação falhas → lockout de 1 h; dados de pairing com `chmod 0600` em `~/.hermes/pairing/`; aprovação tem efeito imediato sem restart. (fonte: TEAM § Security Considerations; § Log Locations; tip em § Approach B)
- `unauthorized_dm_behavior`: `pair` (padrão global), `ignore` (silêncio), e para email também `decline`. (fonte: MSG/whatsapp.md § Step 3; MSG/email.md § Access Control)
- **Admin vs usuário** (gate de slash commands, não de chat): `allow_admin_from`, `user_allowed_commands`, `group_allow_admin_from`, `group_user_allowed_commands` sob `...platforms.<p>.extra`. Sem `allow_admin_from` para o escopo → gating desligado (todos têm acesso total). Piso sempre permitido: `/help`, `/whoami`. Responder aprovação (`yes`, botões) conta como rodar `/approve`/`/deny`. (fonte: MSG/index.md § Admins vs Regular Users)
- Outros bots: admitidos só via `*_ALLOW_BOTS`; `gateway.bot_loop_guard` (`max_hops` padrão 4; `bot_replies_expect_reply`; `enabled`); em plataformas sem flag de bot, liste em `bot_users`. (fonte: MSG/index.md § Other bots in a chat)

### 1.5 Home channel / alvos de entrega
- Home channel recebe cron e mensagens proativas; sem ele, tarefas agendadas não têm onde entregar. Defina com `/sethome` no chat ou via env (`TELEGRAM_HOME_CHANNEL`, `SIGNAL_HOME_CHANNEL`, `SMS_HOME_CHANNEL`, `EMAIL_HOME_ADDRESS`, `HASS_HOME_CHANNEL`, `NTFY_HOME_CHANNEL`, `WHATSAPP_CLOUD_HOME_CHANNEL`, `WHATSAPP_HOME_CHANNEL`). (fonte: TEAM § Set a Home Channel; MSG/telegram.md § Home Channel; páginas de cada plataforma)
- Notificação de restart vai ao home channel: `gateway.platforms.<p>.home_channel: {platform, chat_id}`, `gateway_restart_notification` (padrão `true`); loop de restart limitado por `gateway.restart_loop_guard.max_restarts` (padrão 3) e `max_gap_seconds`. Avisos não entregues ficam guardados; reply de `/restart` descartado após 30 min. (fonte: MSG/index.md § Restart notifications)
- Circuit breaker: falhas retentáveis repetidas auto-pausam o adapter e notificam o home channel de outra plataforma viva; **não retoma sozinho** — `/platform resume <name>`. (fonte: MSG/index.md § Automatic circuit breaker)

### 1.6 Slash commands no chat
Lista principal: `/new`/`/reset`, `/model [provider:model]`, `/personality`, `/retry`, `/undo`, `/status`, `/whoami`, `/stop`, `/approve`, `/deny`, `/sethome`, `/compress`, `/title`, `/resume`, `/usage`, `/insights`, `/reasoning`, `/voice`, `/rollback`, `/bg`, `/btw`, `/reload mcp`, `/update`, `/help`, `/<skill-name>`. Também `/platform list|pause|resume <name>` (sem reiniciar o gateway), `/topic` (Telegram), `/cron list`, `/cron remove <job_id>`. (fonte: MSG/index.md § Chat Commands; § `/platform` command; MSG/telegram.md § `/topic` subcommands; TEAM § Managing Scheduled Tasks)

### 1.7 Agente ocupado: redirect / queue / steer
- Padrão (`interrupt`): mensagem a um agente ocupado **redireciona** o turno ativo; ferramentas em execução terminam com segurança (correção aplicada no próximo limite de tool-result); comando de terminal em foreground é movido para background, não morto. `/stop` é parada dura. (fonte: MSG/index.md § Redirecting the Agent; § Queue vs interrupt vs steer)
- `queue`: cada follow-up vira próximo turno, em ordem (rajada de fotos vira um álbum). `steer`: injeta via `/steer` após a próxima tool call; anexos não "steeram", são enfileirados. (fonte: idem)
- Chaves (por profile, sem override por env): `display.busy_input_mode` (`interrupt` padrão | `queue` | `steer`), `display.busy_ack_enabled` (true), `display.busy_text_debounce_seconds` (0.35), `display.busy_text_hard_cap_seconds` (1.0). Dica de primeira vez latched em `onboarding.seen.busy_input_prompt`. (fonte: idem)
- Telegram: updates de chats diferentes rodam concorrentes (`max_concurrent_updates`, padrão 32; `1` = sequencial); do mesmo chat, em ordem. (fonte: MSG/telegram.md § Concurrent update handling)

### 1.8 Silêncio intencional
Resposta final exatamente `[SILENT]`, `SILENT`, `NO_REPLY`, `NO REPLY` (e variantes chinesas) suprime a entrega; fica no transcript. Para mensagem humana que precisava de resposta, vira um aviso curto, salvo `allow_silence: true` (plataforma ou `channel_overrides`). Reinicie o gateway após editar. (fonte: MSG/index.md § Intentional Silence Tokens; § Per-Platform and Per-Room Intentional Silence)

---

## 2. Procedimentos

### 2.1 Gateway como serviço no Linux
1. Configurar plataformas: `hermes gateway setup` (ou editar `~/.hermes/.env` / `~/.hermes/config.yaml`). (fonte: MSG/index.md § Quick Setup)
2. Testar em foreground: `hermes gateway`; esperar linhas como `[Gateway] Telegram adapter connected`, `[Gateway] Cron scheduler started (tick every 60s)`; `Ctrl+C`. (fonte: TEAM § Quick Test)
3. Instalar: `hermes gateway install` (user) **ou** `sudo hermes gateway install --system`. Evite ter os dois instalados (Hermes avisa; start/stop/status ficam ambíguos). (fonte: MSG/index.md § Linux (systemd))
4. User service headless: `sudo loginctl enable-linger $USER`. (fonte: idem)
5. `hermes gateway start` / `sudo hermes gateway start --system`; verificar `hermes gateway status [--system]`; logs via `journalctl`. (fonte: idem; TEAM § Verify It's Running)
6. Após mudar config: `hermes gateway restart` (preferível a `systemctl restart` quando turnos em voo importam). (fonte: MSG/index.md § Direct `systemctl restart`)

### 2.2 Telegram
1. **BotFather:** `/newbot` → display name → username terminado em `bot` → token `123456789:ABC…`. Opcionais: `/setdescription`, `/setabouttext`, `/setuserpic`, `/setcommands`, `/setprivacy`, `/setprivacy_policy`, `/setinline` (picker inline). (fonte: MSG/telegram.md § Step 1; § Step 2; § Inline command picker; § Recent Bot API Features)
   - Atalho: dashboard/desktop **Messaging → Telegram → Create with QR** cria bot, detecta seu ID, grava `TELEGRAM_BOT_TOKEN`/`TELEGRAM_ALLOWED_USERS` e reinicia o gateway. (fonte: MSG/telegram.md § Quick setup)
2. **Privacy mode** (ligado por padrão): para grupos, `/mybots` → bot → **Bot Settings → Group Privacy → Turn off**, depois **remover e re-adicionar** o bot em cada grupo; alternativa: promover bot a admin. (fonte: MSG/telegram.md § Step 3)
3. **User ID numérico:** @userinfobot ou @get_id_bot. (fonte: MSG/telegram.md § Step 4)
4. **Configurar:** `hermes gateway setup` → Telegram, ou em `~/.hermes/.env`:
   ```bash
   TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrSTUvwxYZ
   TELEGRAM_ALLOWED_USERS=123456789
   ```
   Iniciar `hermes gateway`; o bot fica online em segundos. (fonte: MSG/telegram.md § Step 5)
5. **Grupos:** `TELEGRAM_GROUP_ALLOWED_USERS` (remetentes só em grupos), `TELEGRAM_GROUP_ALLOWED_CHATS` (todo membro do chat; IDs negativos `-100…`), `telegram.require_mention: true`, `mention_patterns`, `exclusive_bot_mentions`. (fonte: MSG/telegram.md § Group Allowlisting; § Group Chat Usage)
6. **Topics:** DM topics exigem **Threaded Mode** no Mini App do BotFather (**My bots → bot → Bot Settings → Threads Settings**); config em `platforms.telegram.extra.dm_topics` (o `thread_id` é gravado de volta no `config.yaml`). Modo multi-sessão pelo usuário: `/topic` na DM raiz (exige `has_topics_enabled` e `allows_users_to_create_topics`); `/topic off` desliga. Fórum de supergrupo: isolamento por tópico já embutido; skill por tópico em `extra.group_topics` com `thread_id` manual (visível em `t.me/c/<group_id>/<thread_id>`). (fonte: MSG/telegram.md § Private Chat Topics; § Multi-session DM mode; § Group Forum Topic Skill Binding)
7. **Polling vs webhook:** padrão long polling (saída; ideal local/always-on). Webhook (entrada; para nuvem com auto-wake): definir `TELEGRAM_WEBHOOK_URL=https://…/telegram` **e** `TELEGRAM_WEBHOOK_SECRET` (gateway recusa iniciar sem ele; gerar com `openssl rand -hex 32`); porta local `TELEGRAM_WEBHOOK_PORT` (8443); log esperado `[telegram] Connected to Telegram (webhook mode)`. (fonte: MSG/telegram.md § Webhook Mode)
8. **Home channel:** `/sethome` ou `TELEGRAM_HOME_CHANNEL=-1001234567890` + `TELEGRAM_HOME_CHANNEL_NAME`; em topic mode, `TELEGRAM_CRON_THREAD_ID=<topic_thread_id>`. DM home usa ID numérico (`@username` só funciona para canal/supergrupo público). (fonte: MSG/telegram.md § Home Channel)
9. **Arquivos >20 MB (Bot API local):** obter `api_id`/`api_hash` em my.telegram.org/apps → subir `aiogram/telegram-bot-api` com `TELEGRAM_LOCAL: "1"` em `127.0.0.1:8081` → `curl "https://api.telegram.org/bot<TOKEN>/logOut"` (uma vez) → `curl "http://127.0.0.1:8081/bot<TOKEN>/getMe"` → em `platforms.telegram.extra`: `base_url: "http://127.0.0.1:8081/bot"`, `base_file_url: "http://127.0.0.1:8081/file/bot"`, `local_mode: true` (e `local_bot_api_root` se montado em outro caminho) → `hermes gateway restart` → `grep -E "Using custom Telegram base_url|Using Telegram local_mode" ~/.hermes/logs/gateway.log`. (fonte: MSG/telegram.md § Large Files (>20MB) via Local Bot API Server)
10. **Múltiplos profiles:** um token por profile, um gateway por profile: `hermes -p research gateway start|status|stop`. (fonte: MSG/telegram.md § Multiple Hermes bots in one group)

### 2.3 WhatsApp (bridge Baileys)
1. Pré-requisitos: **Node.js v20+ e npm**; celular com WhatsApp; Chrome/Edge só se a conta exigir passkey. (fonte: MSG/whatsapp.md § Prerequisites)
2. `hermes whatsapp` → escolher modo (**bot** ou **self-chat**) → instala dependências da bridge → QR no terminal → no celular **Settings → Linked Devices → Link a Device**. Passkey: `hermes whatsapp --passkey-browser "/absolute/path/to/browser"` (requer terminal interativo + browser gráfico; não funciona via dashboard nem SSH headless). (fonte: MSG/whatsapp.md § Step 1)
3. Modo bot: número dedicado (Google Voice, SIM pré-pago — manter ativo, ligar a cada 90 dias — ou VoIP). (fonte: MSG/whatsapp.md § Step 2)
4. `~/.hermes/.env`: `WHATSAPP_ENABLED=true`, `WHATSAPP_MODE=bot` (ou `self-chat`), e uma forma de acesso: `WHATSAPP_ALLOWED_USERS=15551234567` (código do país, **sem `+`**), `*`, ou `WHATSAPP_ALLOW_ALL_USERS=true`; para usar pairing, remova ambas. Opcional `whatsapp.unauthorized_dm_behavior: ignore`. (fonte: MSG/whatsapp.md § Step 3)
5. Grupos: `WHATSAPP_GROUP_POLICY`/`whatsapp.group_policy` = `pairing` (padrão; nada de grupo passa) | `allowlist` + `WHATSAPP_GROUP_ALLOWED_USERS`/`whatsapp.group_allow_from` (JIDs `…@g.us`) | `open`. `require_mention`/`WHATSAPP_REQUIRE_MENTION`. (fonte: MSG/whatsapp.md § Group chats (bot mode))
6. Iniciar `hermes gateway` (ou instalar serviço); o gateway sobe a bridge com a sessão salva em `~/.hermes/platforms/whatsapp/session`. (fonte: MSG/whatsapp.md § Step 3; § Session Persistence)
7. Re-pareamento: `hermes whatsapp`. Perfis secundários: `hermes -p work whatsapp`. (fonte: MSG/whatsapp.md § Re-pairing; § Multiple profiles)
8. Bot para clientes: `display.platforms.whatsapp.tool_progress: "off"`, `interim_assistant_messages: false`, `platforms.whatsapp.home_channel` (seu chat), `allow_admin_from`/`group_allow_admin_from`. (fonte: MSG/whatsapp.md § Customer-facing bot)

### 2.4 WhatsApp Business Cloud API
1. Wizard: `hermes whatsapp-cloud` (valida credenciais; pega o erro de colar número no Phone Number ID). (fonte: MSG/whatsapp-cloud.md § Quick start)
2. Meta: developers.facebook.com/apps → Create App → "Connect with customers through WhatsApp" → portfolio → **API Setup**; coletar Phone Number ID (15–17 dígitos), Access Token (`EAA…`), App Secret (32 hex), opcionais App ID e WABA ID. (fonte: MSG/whatsapp-cloud.md § Creating the Meta app)
3. Produção: token permanente de **System User** (role Admin, assets app + WABA, permissões `business_management`, `whatsapp_business_messaging`, `whatsapp_business_management`, expiração Never) → `WHATSAPP_CLOUD_ACCESS_TOKEN` → reiniciar. (fonte: MSG/whatsapp-cloud.md § Permanent token)
4. Exposição HTTPS: `cloudflared tunnel --url http://localhost:8090` (ou `ngrok http 8090`, ou reverse proxy para `localhost:8090`). (fonte: MSG/whatsapp-cloud.md § Exposing Hermes to the internet)
5. Verify token: `python -c "import secrets; print(secrets.token_urlsafe(32))"` → `WHATSAPP_CLOUD_VERIFY_TOKEN`; iniciar `hermes gateway`; Meta → WhatsApp → Configuration → Callback URL `https://<host>/whatsapp/webhook` + Verify Token → **Verify and save** → Webhook fields → **Manage** → assinar **messages**. (fonte: MSG/whatsapp-cloud.md § Configuring the webhook on Meta's side)
6. Verificação: `curl -i "$TUNNEL/whatsapp/webhook?hub.mode=subscribe&hub.verify_token=$VERIFY&hub.challenge=hello"` (HTTP 200, corpo `hello`); `curl "$TUNNEL/health"` (`verify_token_configured: true`, `app_secret_configured: true`). (fonte: idem)
7. Dev mode: até 5 destinatários em **Manage phone number list**. Allowlist Hermes: `WHATSAPP_CLOUD_ALLOWED_USERS=15551234567,…`. (fonte: MSG/whatsapp-cloud.md § Recipient whitelist; § Allowlist)

### 2.5 Webhooks (entrada genérica)
1. `hermes gateway setup` ou `.env`: `WEBHOOK_ENABLED=true`, `WEBHOOK_PORT=8644`, `WEBHOOK_SECRET=…`. (fonte: MSG/webhooks.md § Setup)
2. Verificar: `curl http://localhost:8644/health` → `{"status": "ok", "platform": "webhook"}`. (fonte: idem)
3. Rotas estáticas em `platforms.webhook.extra.routes` (ou direto sob `platforms.webhook:`; `extra:` vence) **ou** dinâmicas: `hermes webhook subscribe <nome> --events … --signature github|gitlab|linear|generic --prompt … --deliver telegram --deliver-chat-id … [--deliver-only] [--cron-job …] [--route-profile …] [--mirror-to-session] [--secret …]`; `hermes webhook list|remove|test`. Dinâmicas em `~/.hermes/webhook_subscriptions.json`, recarregadas a cada request, **sem restart**. (fonte: MSG/webhooks.md § Configuring Routes; § Dynamic Subscriptions)
4. Apontar o serviço para `http://your-server:8644/webhooks/<route-name>` (multi-profile: `/p/<profile>/webhooks/<route>`). GitHub: Content type `application/json`, Secret = secret da rota; `github_comment` exige `gh auth login` no host. (fonte: MSG/webhooks.md § Quick Start; § GitHub PR Review; tabela de propriedades `profile`)

### 2.6 Email (IMAP/SMTP)
1. Conta dedicada, IMAP habilitado, app password (Gmail: 2FA → App Passwords, 16 caracteres; Outlook: `outlook.office365.com` / `smtp.office365.com`). (fonte: MSG/email.md § Prerequisites)
2. `hermes gateway setup` → Email, ou `.env`: `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, `EMAIL_IMAP_HOST`, `EMAIL_SMTP_HOST`, `EMAIL_ALLOWED_USERS`, `EMAIL_AUTHSERV_ID` (ex. `mx.google.com`). (fonte: MSG/email.md § Step 1)
3. Descobrir `authserv_id`: abrir mensagem entregue ("show original") e copiar o token antes do primeiro `;` do header `Authentication-Results` **mais acima**. (fonte: MSG/email.md § Access Control)
4. Proton Bridge/relay local: `platforms.email.extra.imap_security: starttls`, `imap_tls_verify: false`, `smtp_security: starttls`, `smtp_tls_verify: false`, `EMAIL_IMAP_PORT=1143`, `EMAIL_SMTP_PORT=1025`. (fonte: MSG/email.md § Proton Mail Bridge / local relays)
5. Iniciar o gateway; no boot o adapter testa IMAP/SMTP, **marca todo o inbox existente como "seen"** e começa a fazer polling. (fonte: MSG/email.md § Step 2)

### 2.7 Signal (signal-cli)
1. Instalar Java 17+ e signal-cli (não está em apt/snap; baixar release do GitHub para `/opt` e linkar em `/usr/local/bin/`). (fonte: MSG/signal.md § Installing signal-cli)
2. `signal-cli link -n "HermesAgent"` → celular: **Settings → Linked Devices → Link New Device**. (fonte: MSG/signal.md § Step 1)
3. Daemon: `signal-cli --account +1234567890 daemon --http 127.0.0.1:8080` (manter via systemd/tmux/screen); testar `curl http://127.0.0.1:8080/api/v1/check`. (fonte: MSG/signal.md § Step 2)
4. `hermes gateway setup` → Signal, ou `.env`: `SIGNAL_HTTP_URL=http://127.0.0.1:8080`, `SIGNAL_ACCOUNT=+…`, `SIGNAL_ALLOWED_USERS` (E.164 com `+` ou UUIDs), opcional `SIGNAL_GROUP_ALLOWED_USERS`, `SIGNAL_HOME_CHANNEL`. (fonte: MSG/signal.md § Step 3)

### 2.8 Home Assistant (plugin)
1. `hermes plugins install homeassistant` (por profile: `hermes -p <profile> plugins install homeassistant`). (fonte: MSG/homeassistant.md § Install)
2. HA → Profile → **Long-Lived Access Tokens** → Create Token. (fonte: MSG/homeassistant.md § 1)
3. `.env`: `HASS_TOKEN=…`, `HASS_URL=http://192.168.1.100:8123` (padrão `http://homeassistant.local:8123`), `HASS_HOME_CHANNEL=mobile_app_my_phone`. (fonte: MSG/homeassistant.md § 2)
4. Configurar filtros (obrigatório para receber eventos) em `platforms.homeassistant.extra` (`watch_domains`, `watch_entities` ou `watch_all`). (fonte: MSG/homeassistant.md § Event Filtering)
5. `hermes gateway`. Testar REST: `curl -H "Authorization: Bearer <token>" <url>/api/` → `{"message": "API running."}`. (fonte: MSG/homeassistant.md § 3; § Troubleshooting)

### 2.9 Open WebUI (via API server)
1. `hermes config set API_SERVER_ENABLED true`; `hermes config set API_SERVER_KEY your-secret-key` (flag vai ao `config.yaml`, segredo ao `.env`); reiniciar: `hermes gateway stop && hermes gateway`. Log: `[API Server] API server listening on http://127.0.0.1:8642`. (fonte: MSG/open-webui.md § 1; § 2)
2. `curl -s http://127.0.0.1:8642/health`; `curl -s -H "Authorization: Bearer your-secret-key" http://127.0.0.1:8642/v1/models` → `hermes-agent`. (fonte: MSG/open-webui.md § 3)
3. Open WebUI: `docker run -d -p 3000:8080 -e OPENAI_API_BASE_URL=http://host.docker.internal:8642/v1 -e OPENAI_API_KEY=your-secret-key -e ENABLE_OLLAMA_API=false --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main` (ou compose equivalente). Primeiro boot 15–30 s. Abrir http://localhost:3000; primeiro usuário vira admin. (fonte: MSG/open-webui.md § 4; § 5; § Docker Compose Setup)
4. Linux sem Docker Desktop: `--add-host=host.docker.internal:host-gateway`, `--network=host` com `http://localhost:8642/v1`, ou `http://172.17.0.1:8642/v1`. (fonte: MSG/open-webui.md § Linux Docker)
5. Multi-usuário: um profile por usuário com `API_SERVER_PORT` distinto (sugere `8650+`), `hermes -p alice gateway &`; nome do modelo = profile (`API_SERVER_MODEL_NAME` para sobrescrever). (fonte: MSG/open-webui.md § Multi-User Setup with Profiles)

### 2.10 ntfy
1. Escolher tópico; instalar app ntfy e assinar. (fonte: MSG/ntfy.md § Prerequisites)
2. `echo 'NTFY_TOPIC=hermes-myname-2026' >> ~/.hermes/.env`; `echo 'NTFY_ALLOWED_USERS=hermes-myname-2026' >> ~/.hermes/.env`; `hermes gateway restart`. (fonte: MSG/ntfy.md § Quick start)
3. Self-host: `docker run -p 80:80 -it binwiederhier/ntfy serve`; `NTFY_SERVER_URL=https://ntfy.mydomain.com`, `NTFY_TOKEN=tk_…`. (fonte: MSG/ntfy.md § Self-hosting ntfy)
4. Só saída: `NTFY_TOPIC` = `NTFY_PUBLISH_TOPIC` e sem `NTFY_ALLOWED_USERS`. Envio por script: `hermes send ntfy:alerts-channel "Done!"`. (fonte: MSG/ntfy.md § Outgoing-only setup; § Using ntfy with cron jobs)

### 2.11 SMS (Twilio)
1. Dependência: `cd ~/.hermes/hermes-agent && python -c "import pm; pm.sync_venv(['sms'], explicit=True)"` (aiohttp). (fonte: MSG/sms.md § Prerequisites)
2. Console Twilio: Account SID, Auth Token, número E.164. (fonte: MSG/sms.md § Step 1)
3. `hermes gateway setup` → SMS (Twilio), ou `.env`: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`, `SMS_ALLOWED_USERS`, `SMS_HOME_CHANNEL`. (fonte: MSG/sms.md § Step 2)
4. Twilio → Phone Numbers → Active Numbers → número → **Messaging → A MESSAGE COMES IN**: Webhook `https://your-server:8080/webhooks/twilio`, POST. Expor localmente com `cloudflared tunnel --url http://localhost:8080` ou `ngrok http 8080`. Definir `SMS_WEBHOOK_URL` idêntico. (fonte: MSG/sms.md § Step 3)
5. `hermes gateway` → log `[sms] Twilio webhook server listening on 127.0.0.1:8080, from: +1555***4567`. (fonte: MSG/sms.md § Step 4)

---

## 3. Parâmetros

### 3.1 Gateway (globais)
| Chave/env | Padrão | Efeito |
|---|---|---|
| `GATEWAY_ALLOWED_USERS` | — | allowlist cross-plataforma |
| `GATEWAY_ALLOW_ALL_USERS` | — | libera todos (não recomendado) |
| `gateway.loop_watchdog` / `_probe_interval_s` / `_max_strikes` | on / 30 s / 3 | watchdog do event loop; sai com `75` |
| `gateway.systemd_watchdog_seconds` | `0` | >0 → `Type=notify` + `WatchdogSec` (Linux) |
| `gateway.delivery_ledger` | on | ledger de entrega durável |
| `gateway.trust_env` | true (implícito) | `false` ignora `HTTP(S)_PROXY`/`NO_PROXY` herdados; proxies por plataforma (`TELEGRAM_PROXY`…) continuam valendo; reiniciar |
| `gateway.platforms.<p>.home_channel` | — | `{platform, chat_id}` |
| `gateway.platforms.<p>.gateway_restart_notification` | `true` | aviso de restart no home channel |
| `gateway.restart_loop_guard.max_restarts` / `max_gap_seconds` | 3 / não documentado | limita avisos em loop de restart |
| `gateway.platforms.<p>.typing_indicator` | `true` | indicador "typing…" |
| `gateway.message_timestamps.enabled` | `false` | prefixa timestamp nas mensagens do usuário no contexto |
| `gateway.bot_loop_guard.{enabled,max_events,window_seconds,cooldown_seconds,max_hops,bot_replies_expect_reply}` | true/20/300/600/4/false | anti-loop bot↔bot |
| `gateway.streaming.enabled` / `transport` | não documentado / `auto` | `auto|draft|edit|off` |
| `streaming.edit_interval` | não documentado | intervalo mínimo entre frames |
| `gateway.multiplex_profiles` | não documentado | um gateway servindo vários profiles |
| `platforms.<p>.channel_overrides.<id>` | — | `model`, `provider`, `system_prompt`, `allow_silence`, `idle_compact_after_seconds` (restart para aplicar) |
| `platforms.<p>.allow_silence` | null/false | permite silêncio com marcador |
(fonte: MSG/index.md §§ Security, Built-in event-loop liveness watchdog, Optional Linux event-loop watchdog, Delivery Reliability, Ignoring an inherited proxy, Restart notifications, Typing indicators, Message timestamps, Other bots; MSG/telegram.md § Streaming transport; § Multiple Hermes bots in one group; § Group Allowlisting)

### 3.2 Exibição (display)
| Chave | Padrão | Efeito |
|---|---|---|
| `display.tool_progress` | por plataforma (Telegram `off`; WhatsApp `new`) | `off|new|all|verbose|log`; `log` grava em `~/.hermes/logs/tool_calls.log` (5 MB × 3) sem bolhas; valor inválido → mantém padrão da plataforma |
| `display.tool_progress_command` | `false` | `true` habilita `/verbose` no chat |
| `display.tool_progress_grouping` | `accumulate` | `accumulate|separate` |
| `display.busy_ack_detail` | Telegram `off` | detalhe de iteração nos acks |
| `display.interim_assistant_messages` | on (WhatsApp `true`) | comentários no meio do turno |
| `display.long_running_notifications` | on | bolha "⏳ Working — N min" |
| `display.show_reasoning` | não documentado | — |
| `display.platforms.<p>.<chave>` | — | override por plataforma; chave global sob `display:` substitui o padrão da plataforma |
| `display.suppress_warning_notifications` | off | oculta avisos/erros automáticos (não em DM para o aviso de silêncio) |
| `display.platforms.<p>.cleanup_progress` | `false` | apaga bolhas de progresso (só Telegram e Discord) |
| `display.background_process_notifications` / env `HERMES_BACKGROUND_NOTIFICATIONS` | `concise` | `concise|all|result|error|off` |
| `display.status_phrases.{path,mode}` | — / `append` | frases de status customizadas |
| `display.platforms.telegram.notifications` / env `HERMES_TELEGRAM_NOTIFICATIONS` | `important` | `important|all` (push) |
(fonte: MSG/index.md §§ Tool Progress Notifications, Mobile-friendly progress defaults, Warning and error notifications, Progress bubble cleanup, Background Process Notifications; MSG/telegram.md § Push notification volume; MSG/whatsapp.md § Customer-facing bot)

Outros: `agent.clarify_timeout` (90 s), `agent.restart_after_turn_timeout` (1800), `agent.restart_drain_timeout` (0), `agent.cron_drain_timeout` (30 s). (fonte: MSG/telegram.md § Interactive Prompts; MSG/index.md § macOS (launchd) tip)

**Voz/STT:** `stt.provider` `local` (`faster-whisper`), `groq` (`GROQ_API_KEY`), `openai` (`VOICE_TOOLS_OPENAI_KEY`), `nous`; `stt.enabled: false` entrega o caminho do áudio (`[The user sent a voice message: …/.hermes/cache/audio/<hash>.ogg]`) sem transcrever; TTS em `tts.provider` (Edge TTS padrão gratuito precisa de **ffmpeg** para virar bolha de voz). `voice_mention_patterns: true` transcreve voice notes de grupo para casar wake words. (fonte: MSG/telegram.md § Voice Messages; § Notes on `mention_patterns`; MSG/whatsapp-cloud.md § STT)

**Mídia:** saída via tag `MEDIA:/path` com extensões imagens/áudio/vídeo/documentos/Office/arquivos/`epub`/`apk`/`ipa`; o caminho tem que existir **no host do gateway**. (fonte: MSG/telegram.md § Supported `MEDIA:` file extensions; § Sending Generated Files from Docker-backed Terminals)

### 3.3 Telegram
| Env / chave | Obrig.? | Padrão | Efeito |
|---|---|---|---|
| `TELEGRAM_BOT_TOKEN` | sim | — | token do BotFather |
| `TELEGRAM_ALLOWED_USERS` / `extra.allow_from` | recomendado | — | IDs numéricos (DM+grupos); `*` = todos |
| `TELEGRAM_GROUP_ALLOWED_USERS` / `extra.group_allow_from` | não | — | remetentes só em grupos |
| `TELEGRAM_GROUP_ALLOWED_CHATS` / `extra.group_allowed_chats` | não | — | chats inteiros autorizados |
| `TELEGRAM_ALLOWED_CHATS` / `telegram.allowed_chats` | não | — | onde o bot responde |
| `TELEGRAM_OBSERVE_UNMENTIONED_GROUP_MESSAGES` / `observe_unmentioned_group_messages` | não | não documentado | grava conversa do grupo como contexto sem disparar |
| `TELEGRAM_GUEST_MODE` / `extra.guest_mode` | não | `false` | grupo fora da allowlist só por @mention |
| `telegram.require_mention` | não | unset (=responde a tudo visível) | exige mention/reply/comando/padrão |
| `telegram.mention_patterns` | não | — | regex Python, case-insensitive |
| `telegram.exclusive_bot_mentions` | não | habilitado | roteamento multi-bot |
| `telegram.bots_require_mention` / `TELEGRAM_BOTS_REQUIRE_MENTION` | não | não documentado | bot só dispara com @mention explícito |
| `TELEGRAM_ALLOW_BOTS` | não | não documentado | `mentions` ou `all` |
| `telegram.ignored_threads`, `allowed_topics`, `free_response_chats`, `free_response_topics` | não | — | filtros de tópico |
| `TELEGRAM_HOME_CHANNEL`, `_NAME`, `TELEGRAM_HOME_CHANNEL_THREAD_ID`, `TELEGRAM_CRON_THREAD_ID` | não | — | entrega cron |
| `TELEGRAM_WEBHOOK_URL` | não (ativa webhook) | — | URL HTTPS pública |
| `TELEGRAM_WEBHOOK_SECRET` | sim se webhook | — | gateway recusa iniciar sem |
| `TELEGRAM_WEBHOOK_PORT` | não | `8443` | porta local |
| `TELEGRAM_WEBHOOK_HOST` / `extra.webhook_host` | não | dual-stack | bind |
| `TELEGRAM_PROXY` / `telegram.proxy_url` | não | — | `http://`, `https://`, `socks5://`; precede `HTTPS_PROXY` |
| `TELEGRAM_FALLBACK_IPS` / `extra.fallback_ips` | não | DoH automático | IPs alternativos de `api.telegram.org` |
| `HERMES_TELEGRAM_DISABLE_FALLBACK_IPS` | não | — | `true` desliga caminho de fallback |
| `HERMES_TELEGRAM_FALLBACK_DISCOVERY_TIMEOUT` | não | `5` | s |
| `TELEGRAM_REACTIONS` / `telegram.reactions` | não | off | 👀/👍/👎 |
| `extra.drop_pending_on_cold_boot` | não | `false` | descarta fila de até 24 h no boot |
| `extra.max_concurrent_updates` | não | `32` | — |
| `extra.media_group_wait_seconds` | não | `1.5` (máx 10) | debounce de álbuns |
| `extra.command_menu.{max_commands,priority_mode,priority}` | não | `60` / — | menu `/`, clamp 1..100 |
| `extra.status_indicator` (+`status_online/offline`) | não | off | short description Online/Offline |
| `extra.dm_topics`, `ignore_root_dm`, `dm_threads` (`per_thread`|`shared`), `dm_topic_auto_transfer` (false), `disable_topic_auto_rename`, `group_topics` | não | — | topics |
| `extra.base_url`, `base_file_url`, `local_mode`, `local_bot_api_root` | não | — | Bot API local |
| `extra.rich_messages` / `rich_drafts` / `allow_cjk_rich_messages` / `plain_drafts` | não | false | renderização |
| `extra.disable_link_previews` | não | não documentado | — |
| `extra.anchor_multipart_replies` | não | `true` | quote na 1ª parte |
| `extra.typing_indicator` | não | `true` | — |
| `extra.tls_classic_key_exchange` | não | `false` | X25519 só p/ Telegram (OpenSSL 3.5) |
| `telegram.channel_prompts` | não | — | prompt efêmero por chat/tópico |
| `GATEWAY_RELAY_ALLOW_DIRECT_PLATFORMS` | não | — | Hermes Cloud Team Gateway: manter bot próprio |
(fonte: MSG/telegram.md, seções homônimas)

### 3.4 WhatsApp (Baileys)
| Env / chave | Obrig.? | Padrão | Efeito |
|---|---|---|---|
| `WHATSAPP_ENABLED` | sim | — | — |
| `WHATSAPP_MODE` | sim | — | `bot` | `self-chat` |
| `WHATSAPP_ALLOWED_USERS` | um dos 3 | — | números sem `+`; `*` = todos |
| `WHATSAPP_ALLOW_ALL_USERS` | — | — | = `*` |
| `whatsapp.unauthorized_dm_behavior` | não | `pair` (global) | `ignore` |
| `WHATSAPP_GROUP_POLICY` / `whatsapp.group_policy` | não | `pairing` | `allowlist|open` |
| `WHATSAPP_GROUP_ALLOWED_USERS` / `whatsapp.group_allow_from` | não | — | JIDs de grupo |
| `WHATSAPP_REQUIRE_MENTION` / `require_mention` | não | off | — |
| `whatsapp.reply_prefix` | não | "☤ **Hermes Agent**" | `""` desliga |
| `whatsapp.send_read_receipts` | não | `false` | ticks azuis |
| `whatsapp.web_version` | não | automático | pin de build (emergência) |
| `platforms.whatsapp.extra.bridge_port` | não | `3000` (launch profile); secundários 3001–3999 | porta da bridge |
| `extra.text_batch_delay_seconds` / `text_batch_split_delay_seconds` | não | 0.3 (máx 2.0) / 1.0 (máx 4.0) | debounce; `0` desliga |
| `WHATSAPP_DEBUG` | não | — | eventos crus em `bridge.log` |
| `WHATSAPP_HOME_CHANNEL` / `platforms.whatsapp.home_channel` | não | — | — |
| `HERMES_WHATSAPP_BRIDGE_TOKEN` | — | — | bridge lançada à mão sem ele se recusa a servir |
Mudar qualquer configuração da bridge reinicia o subprocesso na próxima conexão, sem re-parear. (fonte: MSG/whatsapp.md §§ Step 3, Group chats, Voice Messages, WhatsApp Web version, Multiple profiles, Bridge API authentication, Message Batching, Customer-facing bot)

### 3.5 WhatsApp Cloud API
Obrigatórios: `WHATSAPP_CLOUD_PHONE_NUMBER_ID`, `WHATSAPP_CLOUD_ACCESS_TOKEN`, `WHATSAPP_CLOUD_APP_SECRET` (sem ele inbound → 503), `WHATSAPP_CLOUD_VERIFY_TOKEN`, `WHATSAPP_CLOUD_ALLOWED_USERS`. Opcionais: `WHATSAPP_CLOUD_ALLOW_ALL_USERS` (`false`), `WHATSAPP_CLOUD_APP_ID`, `WHATSAPP_CLOUD_WABA_ID`, `WHATSAPP_CLOUD_WEBHOOK_HOST` (dual-stack), `WHATSAPP_CLOUD_WEBHOOK_PORT` (`8090`), `WHATSAPP_CLOUD_WEBHOOK_PATH` (`/whatsapp/webhook`), `WHATSAPP_CLOUD_API_VERSION` (`v20.0`), `WHATSAPP_CLOUD_HOME_CHANNEL`. (fonte: MSG/whatsapp-cloud.md § Configuration reference)

### 3.6 Webhooks
Env: `WEBHOOK_ENABLED` (`false`), `WEBHOOK_PORT` (`8644`), `WEBHOOK_SECRET` (nenhum). `extra`: `port`, `host`, `secret`, `routes`, `rate_limit` (30 req/min por rota), `max_body_bytes` (1 MB). Propriedades de rota: `events`, `secret` (**obrigatório**, ou herdado; `"INSECURE_NO_AUTH"` só em bind loopback), `signature` (`generic|github|gitlab|linear`), `profile`, `prompt` (`{dot.path}`, `{__raw__}` 4000 chars), `filters` (`exists`, `missing`, `equals`, `not_equals`, `contains`, `in`, `in_file`, `regex`, `all|any|not`), `script` (em `~/.hermes/scripts/`), `skills`, `toolsets` (só edição manual), `deliver` (`log` padrão), `deliver_extra` (`chat_id`, `message_thread_id`, `repo`, `pr_number`…), `deliver_only`, `cron_job`, `coalesce` (`key`, `window_seconds` 30, `max_wait_seconds` 300), `mirror_to_session` (`false`). Toolset padrão de rota: `web_search`, `web_extract`, `vision_analyze`, `clarify`. (fonte: MSG/webhooks.md §§ Route properties, Security, Environment Variables, Per-route toolsets)

### 3.7 Email
`EMAIL_ADDRESS`, `EMAIL_PASSWORD`, `EMAIL_IMAP_HOST`, `EMAIL_SMTP_HOST` (obrig.); `EMAIL_IMAP_PORT` (`993`), `EMAIL_SMTP_PORT` (`587`), `EMAIL_POLL_INTERVAL` (`15` s), `EMAIL_ALLOWED_USERS`, `EMAIL_AUTHSERV_ID` (obrigatório salvo autenticação de remetente desligada) / `platforms.email.authserv_id`, `EMAIL_HOME_ADDRESS`, `EMAIL_ALLOW_ALL_USERS` (`false`), `platforms.email.require_authenticated_sender: false` ou `EMAIL_TRUST_FROM_HEADER=true` (opt-out), `platforms.email.unauthorized_dm_behavior` (`pair|decline`), `platforms.email.skip_attachments`, `extra.imap_security` (`tls` padrão|`starttls`|`plain`), `extra.smtp_security` (tls na 465, starttls nas demais), `*_tls_verify`. (fonte: MSG/email.md § Environment Variables Reference; § Access Control; § Proton Mail Bridge; § Skipping Attachments)

### 3.8 Signal
`SIGNAL_HTTP_URL` (obrig.; wizard sugere `http://127.0.0.1:8080`), `SIGNAL_ACCOUNT` (obrig., E.164), `SIGNAL_ALLOWED_USERS`, `SIGNAL_GROUP_ALLOWED_USERS` (unset = ignora grupos; `*` = todos), `SIGNAL_ALLOW_ALL_USERS` (`false`), `SIGNAL_HOME_CHANNEL`. Limites: anexo 100 MB; mensagem 8.000 chars (dividida `(1/3)`); typing a cada 8 s; reconexão SSE 2 s→60 s, ping após 120 s sem atividade. (fonte: MSG/signal.md §§ Environment Variables Reference, Features, Health Monitoring)

### 3.9 Home Assistant
`HASS_TOKEN` (obrig.), `HASS_URL` (`http://homeassistant.local:8123`), `HASS_HOME_CHANNEL`. `platforms.homeassistant.extra`: `url`, `watch_domains`, `watch_entities`, `watch_all` (`false`), `ignore_entities`, `cooldown_seconds` (`30`). WebSocket com heartbeat 30 s, reconexão 5→10→30→60 s. `security.allow_lazy_installs` controla auto-instalação do plugin. (fonte: MSG/homeassistant.md §§ 2, Event Filtering, Connection Management, Install)

### 3.10 API server / Open WebUI
`API_SERVER_ENABLED` (`false`), `API_SERVER_PORT` (`8642`), `API_SERVER_HOST` (`127.0.0.1`), `API_SERVER_KEY` (obrigatório), `API_SERVER_MODEL_NAME` (padrão = nome do profile). Lado Open WebUI: `OPENAI_API_BASE_URL` (com `/v1`), `OPENAI_API_KEY` (não vazio, = `API_SERVER_KEY`). `API_SERVER_CORS_ORIGINS` desnecessário (server-to-server). (fonte: MSG/open-webui.md § Configuration Reference; § Architecture)

### 3.11 ntfy
`NTFY_TOPIC` (obrig.), `NTFY_SERVER_URL` (`https://ntfy.sh`), `NTFY_TOKEN` (Bearer `tk_…` ou `user:pass`), `NTFY_PUBLISH_TOPIC` (= `NTFY_TOPIC`), `NTFY_MARKDOWN` / `platforms.ntfy.extra.markdown`, `NTFY_ALLOWED_USERS` (recomendado; = nome do tópico), `NTFY_ALLOW_ALL_USERS`, `NTFY_HOME_CHANNEL`, `NTFY_HOME_CHANNEL_NAME`. Limite 4096 chars (trunca). Keepalive 55 s; backoff 2→5→10→30→60 s. (fonte: MSG/ntfy.md)

### 3.12 SMS (Twilio)
`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`, `SMS_WEBHOOK_URL` (todos obrig.), `SMS_WEBHOOK_PORT` (`8080`), `SMS_WEBHOOK_HOST` (`127.0.0.1`), `SMS_INSECURE_NO_SIGNATURE` (só dev), `SMS_ALLOWED_USERS`, `SMS_ALLOW_ALL_USERS`, `SMS_HOME_CHANNEL`, `SMS_HOME_CHANNEL_NAME` (`Home`). Texto puro (markdown removido), limite 1600 chars. (fonte: MSG/sms.md § Environment Variables; § SMS-Specific Behavior)

### 3.13 Portas padrão (consolidado)
API server `8642`; webhook `8644`; wecom-callback `8645`; msgraph-webhook `8646`; WhatsApp Cloud `8090`; Telegram webhook `8443`; WhatsApp bridge `3000` (secundários `3001–3999`, loopback); SMS `8080` (bind `127.0.0.1`); signal-cli daemon (externo) `127.0.0.1:8080`; Bot API local `127.0.0.1:8081`; Open WebUI host `3000`→container `8080`; HA `8123`. (fonte: MSG/open-webui.md § Multi-User Setup; MSG/whatsapp-cloud.md; MSG/telegram.md; MSG/whatsapp.md § Multiple profiles; MSG/sms.md; MSG/signal.md; MSG/homeassistant.md)

---

## 4. Armadilhas e avisos

- **Um token por gateway.** Não reutilize o mesmo bot token em vários gateways rodando; Telegram rejeita polling concorrente. Dois profiles com o mesmo token: o segundo é recusado com `duplicate_credential` (ou `telegram-bot-token_lock` se for outro gateway local). (fonte: MSG/telegram.md § Multiple Hermes bots in one group; § Troubleshooting)
- **Privacy mode:** após mudar, **remover e re-adicionar** o bot em cada grupo (Telegram cacheia). (fonte: MSG/telegram.md § Step 3, warning)
- **Token vazado:** `/revoke` no BotFather. (fonte: MSG/telegram.md § Step 1, warning)
- **Bot API local:** porta 8081 aceita o token na URL sem auth extra — **nunca expor publicamente**; bind `127.0.0.1`. Use `platforms.telegram.extra`, **não** `telegram.extra` (chaves descartadas silenciosamente). Um bot só pode estar ativo em um servidor Bot API por vez (`logOut`). (fonte: MSG/telegram.md § Large Files, warnings/caution)
- **Docker + MEDIA:** arquivos são enviados pelo processo do gateway; caminho dentro do container não existe no host. Monte `docker_volumes` (`"/home/user/.hermes/cache/documents:/output"`) e emita o caminho do host. Chaves YAML duplicadas sobrescrevem silenciosamente. (fonte: MSG/telegram.md § Sending Generated Files from Docker-backed Terminals)
- **Não adicionar drop-in `ExecStopPost=/bin/kill -9 $MAINPID`**: causa loop infinito de restart (e flood de mensagens no Telegram). Remover com `systemctl --user edit hermes-gateway` + `systemctl --user daemon-reload`. (fonte: MSG/index.md § Linux (systemd), danger)
- **User service morre no logout** sem `sudo loginctl enable-linger $USER`. (fonte: MSG/index.md § Linux (systemd))
- **Usuário + sistema ao mesmo tempo:** ambíguo; Hermes avisa. Em container, user unit pode gerar segundo gateway no mesmo token. (fonte: MSG/index.md § Linux (systemd))
- **Env só no start:** HA: "env changes are only applied on process start" — reinicie após editar `.env`. Open WebUI: reinicie o gateway após `API_SERVER_ENABLED`. Mudanças em `channel_overrides`, `allow_silence`, `gateway.trust_env`, `whatsapp.web_version`, `tls_classic_key_exchange` exigem restart. Exceções sem restart: listas de allowlist do Telegram no `config.yaml`, pairing, subscriptions de webhook dinâmicas. (fonte: MSG/homeassistant.md § Troubleshooting; MSG/open-webui.md § 1; MSG/index.md §§ Per-Channel…, Per-Platform…, Ignoring an inherited proxy; MSG/whatsapp.md § WhatsApp Web version; MSG/telegram.md § Group Allowlisting; TEAM § Approach B; MSG/webhooks.md § How dynamic subscriptions work)
- **PATH do serviço (macOS):** launchd não herda PATH do shell; reinstale para capturar Node/ffmpeg ("Node.js not installed" mas node funciona no terminal). Para systemd no Linux o equivalente é **não documentado**. (fonte: MSG/index.md § macOS (launchd); MSG/whatsapp.md § Troubleshooting)
- **Proxy herdado** por serviço (ex. `127.0.0.1:7890`) → `gateway.trust_env: false`. (fonte: MSG/index.md § Ignoring an inherited proxy)
- **WhatsApp Baileys:** API não oficial — risco de restrição/ban; use número dedicado, nada de spam ou outbound não solicitado. Atualizações do protocolo WhatsApp Web quebram a bridge → atualize Hermes. **405 não é logout**: não re-pareie. WhatsApp desvincula aparelhos após longa inatividade. QR renova a cada ~20 s; terminal ≥60 colunas. Sessão em `~/.hermes/platforms/whatsapp/session` dá acesso total à conta — nunca commitar; em container, volume persistente. `bridge.log` contém payloads de QR (0600). (fonte: MSG/whatsapp.md §§ warnings iniciais, Session Persistence, WhatsApp Web version, Troubleshooting)
- **Conflito de porta da bridge:** profiles com gateways separados usam todos `3000` salvo configuração → defina `bridge_port` distinto; outro processo na porta → erro fatal só daquele profile (`whatsapp_bridge_foreign_session` / `whatsapp_bridge_unresponsive`). Não compartilhe `session_path` entre profiles. (fonte: MSG/whatsapp.md § Multiple profiles)
- **WhatsApp Cloud:** token temporário dura 24 h; janela de 24 h (fora dela, erro `131047`; templates não implementados); quick tunnels do cloudflared mudam de URL a cada restart; só DMs (sem grupos) na v1; sem rate limit client-side (80 msg/s Meta). (fonte: MSG/whatsapp-cloud.md §§ Permanent token, Known limitations, warning "Quick tunnels rotate")
- **Webhooks:** `deliver_only: true` com `deliver: log` impede o adapter de iniciar; `cron_job` e `deliver_only` (e `coalesce`) mutuamente exclusivos; `signature` desconhecido = erro de config; rota sem secret → falha no startup; `INSECURE_NO_AUTH` com bind não-loopback → recusa iniciar. Coalesce perde a janela em kill duro. (fonte: MSG/webhooks.md §§ Configuration gotchas, Event Coalescing, Pin the signature scheme, Secret is required)
- **Email:** sem `EMAIL_AUTHSERV_ID`, toda mensagem que exige `From:` autenticado é descartada. Inbox compartilhado: pairing por email é opt-in para não responder a contatos alheios. Mensagens existentes são marcadas como lidas no boot. (fonte: MSG/email.md §§ Access Control, Step 2)
- **Signal:** signal-cli não está em apt/snap; Java 17+; servidores Signal limitam upload (lotes de 32 imagens). Sem edição de mensagens → progresso de ferramentas suprimido. (fonte: MSG/signal.md)
- **Home Assistant:** sem `watch_domains`/`watch_entities`/`watch_all`, **nenhum evento** é encaminhado (warning no startup). Plugin é por profile; com `security.allow_lazy_installs` off, instale manualmente. (fonte: MSG/homeassistant.md §§ Event Filtering, Troubleshooting)
- **Open WebUI:** env vars só valem no **primeiro launch**; depois a conexão fica no banco interno (corrigir via Admin UI ou apagar volume). Ferramentas rodam no host do API server, não no cliente. (fonte: MSG/open-webui.md §§ Configuring via the Admin UI, Runtime location)
- **SMS:** sem `SMS_WEBHOOK_URL` → `Refusing to start: SMS_WEBHOOK_URL is required`. Porta 8080 em uso → `SMS_WEBHOOK_PORT` e atualizar URL no Twilio. (fonte: MSG/sms.md)
- **Cron:** prompts rodam em sessões novas sem memória — inclua todo o contexto. (fonte: TEAM § Step 6)

---

## 5. Diagnóstico (sintoma → causa → correção → verificação)

| Sintoma | Causa provável | Correção | Verificação |
|---|---|---|---|
| Bot Telegram mudo | token errado | conferir `TELEGRAM_BOT_TOKEN` | logs do `hermes gateway` (fonte: MSG/telegram.md § Troubleshooting) |
| "unauthorized" | ID fora de `TELEGRAM_ALLOWED_USERS` | adicionar ID numérico (@userinfobot) ou pairing | `/whoami` (fonte: idem; MSG/index.md § Inspecting your access) |
| Funciona em DM, não em grupo | privacy mode / sem rejoin / sem autorização de grupo / `require_mention` / multi-bot | checar os 5 gates em ordem | mensagem com `@bot` (fonte: MSG/telegram.md § Troubleshooting: works in DMs but not groups) |
| `Telegram polling conflict` (409) | outro poller no token | parar o outro; `hermes gateway restart`; se persistir, `hermes status` mostra `fatal` `token_in_use_elsewhere` | (fonte: MSG/telegram.md § Troubleshooting) |
| Webhook Telegram não recebe | URL não pública / proxy não roteia para `TELEGRAM_WEBHOOK_PORT` / sem TLS / firewall | corrigir rota/TLS | `curl` na URL (fonte: idem) |
| `[Telegram] Failed to cache voice: Not Found` | `local_mode` sem acesso ao arquivo | ajustar montagem/permissão ou `local_bot_api_root` | `ls -la /var/lib/telegram-bot-api/<TOKEN>/voice/` como usuário do gateway (fonte: MSG/telegram.md § Step 5) |
| Reconexões com `httpx.ConnectError` vazio / `SSL: UNEXPECTED_EOF_WHILE_READING` | ClientHello pós-quântico do OpenSSL 3.5 rejeitado | `extra.tls_classic_key_exchange: true` + restart | comparar handshake com X25519 (fonte: MSG/telegram.md § TLS handshake failures) |
| `Cannot connect to host 127.0.0.1:7890` a cada poll | proxy herdado pelo serviço | `gateway.trust_env: false` + restart | (fonte: MSG/index.md § Ignoring an inherited proxy) |
| Voz não transcrita | STT indisponível | instalar `faster-whisper` ou `GROQ_API_KEY`/`VOICE_TOOLS_OPENAI_KEY` | (fonte: MSG/telegram.md § Troubleshooting) |
| Voz chega como arquivo | falta ffmpeg | instalar ffmpeg | WA Cloud: `curl http://localhost:8090/health` → `"ffmpeg_present": true` (fonte: idem; MSG/whatsapp-cloud.md § Voice messages) |
| Respostas duplicadas (email) | mais de uma instância | manter um gateway | `hermes gateway status` (fonte: MSG/email.md § Troubleshooting) |
| Mensagens duplicadas (Signal) | duas instâncias signal-cli no número | uma só | (fonte: MSG/signal.md § Troubleshooting) |
| Respostas duplicadas (webhook) | fonte sem header de delivery ID | enviar `X-GitHub-Delivery`/`svix-id`/`webhook-id`/`X-Request-ID` | cache 1 h (fonte: MSG/webhooks.md § Duplicate responses) |
| "♻️ Recovered reply — … may be a duplicate" | crash no meio do envio | esperado (at-least-once) | (fonte: MSG/index.md § Delivery Reliability) |
| Loop de restart / flood de mensagens de restart | drop-in `ExecStopPost` kill | remover drop-in, `daemon-reload` | (fonte: MSG/index.md § Linux (systemd)) |
| `⚠ Gateway exited degraded: event loop stopped dispatching` | watchdog (exit 75) | supervisor reinicia; investigar `gateway_faulthandler`/dump | `hermes gateway status`; badge **Degraded** (fonte: MSG/index.md § Built-in event-loop liveness watchdog) |
| `⚠ Gateway heartbeat stale` | housekeeping parado >120 s | reiniciar o gateway | idem (fonte: idem) |
| Gateway travado | — | `kill -USR2 <pid>` | `~/.hermes/logs/gateway_faulthandler.log` (fonte: MSG/index.md § Stack dump) |
| Plataforma `paused-by-breaker` | falhas retentáveis | esperar upstream; `/platform resume <name>` | `/platform list`; log `circuit breaker` (fonte: MSG/index.md § Where to look when a platform is paused) |
| 401 após trocar credencial | outro processo gateway | parar PID extra | `hermes gateway status` (fonte: MSG/index.md § macOS tip) |
| Mensagens atrasadas (email) | polling 15 s | `EMAIL_POLL_INTERVAL=5` | (fonte: MSG/email.md § Troubleshooting) |
| Backlog respondido após boot (Telegram) | fila Bot API de até 24 h preservada | `extra.drop_pending_on_cold_boot: true` se quiser descartar | (fonte: MSG/telegram.md § Cold-boot pending queue) |
| Anexo não entregue (Telegram) | flood/5xx/rede | re-tentado até 3x; aviso "Couldn't deliver the file attachment" só se falhar; >20 MB entrada → Bot API local | (fonte: MSG/telegram.md § Long replies and flood control; § Large Files) |
| WhatsApp: `bridge.log` repete "WhatsApp refused WhatsApp Web … (405 …)" | build recusado | **não** re-parear; `hermes update` ou `whatsapp.web_version` + restart | `/health` da bridge: `waVersion`, `waVersionSource`, `versionRefusals` (fonte: MSG/whatsapp.md § WhatsApp Web version) |
| WhatsApp "Bad MAC" / `No session record` | sessão não decripta | re-parear (`hermes whatsapp`) | `/health` `healthy: false` com bloco `decrypt` (fonte: MSG/whatsapp.md § Troubleshooting) |
| WhatsApp deslogado | inatividade longa / unlink | celular online; `hermes whatsapp` | (fonte: idem) |
| WhatsApp mensagens não chegam | número fora da allowlist (sem `+`) | corrigir ou `*`; `WHATSAPP_DEBUG=true` + restart | `bridge.log` (fonte: idem) |
| WhatsApp: estranhos recebem código | `pair` padrão | `whatsapp.unauthorized_dm_behavior: ignore` | (fonte: idem) |
| `No WhatsApp bridge token` (cron/send) | sessão ainda não iniciada pelo gateway | iniciar o gateway | (fonte: MSG/whatsapp.md § Bridge API authentication) |
| WA Cloud "URL couldn't be validated" | tunnel trocou / verify token difere / gateway parado / App Secret ausente (503) | corrigir | curl do handshake (fonte: MSG/whatsapp-cloud.md § Troubleshooting) |
| WA Cloud `graph error 100` / `190` (463, 467) / `131047` / `media metadata fetch failed (status=401)` | Phone Number ID errado / token expirado-revogado-sem permissão / janela 24 h / token | ver §2.4 | (fonte: idem) |
| WA Cloud JSON cru / tool-call no texto | toolset vazio | conferir `hermes tools list`, toolset `hermes-whatsapp` | (fonte: idem) |
| Webhook não chega | porta/firewall/caminho | abrir `8644`; caminho `/webhooks/<route-name>` | `/health` (fonte: MSG/webhooks.md § Webhook not arriving) |
| Webhook 404 | rota inexistente **ou** assinatura inválida/ausente/V1/esquema não pinado (mesma resposta) | conferir secret e header | log `Invalid signature` / `is pinned to signature` (fonte: MSG/webhooks.md § Signature validation failing) |
| Webhook 401 | **não documentado** para o adapter de webhooks (usa 404) | — | — |
| Webhook 413/429/502/400 | corpo > `max_body_bytes` / rate limit / alvo rejeitou / JSON inválido | ajustar | (fonte: MSG/webhooks.md § Response codes) |
| Evento ignorado (200 `ignored`) | `events`/`filters`/`script` | revisar | (fonte: MSG/webhooks.md § Event being ignored) |
| Email "IMAP/SMTP connection failed" / "Authentication failed" | host/porta / IMAP desligado / senha normal no Gmail | app password | (fonte: MSG/email.md § Troubleshooting) |
| Email descartado `Dropping sender with unauthenticated From` / `authserv-id is not configured` | `EMAIL_AUTHSERV_ID` ausente/errado | pinar id correto | (fonte: idem) |
| Signal "Cannot reach signal-cli" / conexão cai | daemon parado / Java | subir daemon; Java 17+ | `curl …/api/v1/check` (fonte: MSG/signal.md) |
| HA plataforma/tools ausentes / 401 | plugin não instalado / token não long-lived / URL sem esquema | `hermes plugins list`; reinstalar; restart | `curl …/api/` (fonte: MSG/homeassistant.md § Troubleshooting) |
| Open WebUI sem modelos | falta `/v1`, gateway parado, `localhost` no container | corrigir URL / `host.docker.internal` | `curl …/health`, `/v1/models` (fonte: MSG/open-webui.md § Troubleshooting) |
| ntfy `fatal: ntfy_unauthorized` / `ntfy_topic_not_found` / sem mensagens | token / tópico inexistente em self-host / allowlist sem o tópico | corrigir + restart | (fonte: MSG/ntfy.md § Troubleshooting) |
| SMS não chega / não responde | URL Twilio, credenciais, allowlist, `TWILIO_PHONE_NUMBER` sem `+` | corrigir | Twilio **Monitor → Logs → Messaging** (fonte: MSG/sms.md § Troubleshooting) |

---

## 6. Segurança

- **Deny-by-default** em todo o gateway; sempre defina `<PLATAFORMA>_ALLOWED_USERS` ou use pairing. **Nunca** `GATEWAY_ALLOW_ALL_USERS=true` com terminal habilitado. (fonte: MSG/index.md § Security; TEAM § Security Considerations)
- Switches "allow all": `GATEWAY_ALLOW_ALL_USERS`, `WHATSAPP_ALLOW_ALL_USERS` (= `WHATSAPP_ALLOWED_USERS=*`), `WHATSAPP_CLOUD_ALLOW_ALL_USERS` (seguro só com a whitelist de destinatários da Meta), `SIGNAL_ALLOW_ALL_USERS`, `SMS_ALLOW_ALL_USERS`, `EMAIL_ALLOW_ALL_USERS`, `NTFY_ALLOW_ALL_USERS` (só tópicos privados com token), Telegram `*` nas listas. (fonte: páginas de cada plataforma)
- Admin/usuário para limitar slash commands (e impedir que clientes rodem `/sethome` e sequestrem entregas de cron). (fonte: MSG/index.md § Admins vs Regular Users; MSG/whatsapp.md § Customer-facing bot)
- Picker inline do Telegram só serve resultados a quem passa na allowlist. Canais de broadcast nunca recebem bypass `guest_mode`. (fonte: MSG/telegram.md § Inline command picker; § Guest @mention bypass)
- **Webhooks:** HMAC por rota; preferir `signature` pinado (V1 body-only rejeitado; rotacione o secret ao migrar V1→V2; GitHub/Linear dependem do cache de delivery-ID de 1 h); V2 exige timestamp ±300 s; 404 idêntico para rota/assinatura inválida (evita sondagem). "Authenticated does not mean trusted": sandboxe (backend Docker/SSH/VM), reduza toolsets, mantenha approvals, templates estreitos. `toolsets` elevados só por edição manual. `mirror_to_session` só para fontes confiáveis. (fonte: MSG/webhooks.md § Security; § Per-route toolsets; § Replying to a delivery)
- **Telegram webhook:** `TELEGRAM_WEBHOOK_SECRET` obrigatório (GHSA-3vpc-7q5r-276h). (fonte: MSG/telegram.md § Webhook Mode)
- **WhatsApp bridge:** escuta só em loopback com bearer token `platforms/whatsapp/session/.bridge-token` (owner-only) e prova `GET /auth-proof` antes de adotar processo existente; diretório de sessão `0700`; `chmod 700 ~/.hermes/platforms/whatsapp/session`; em comprometimento, desvincular em Linked Devices. (fonte: MSG/whatsapp.md § Bridge API authentication; § Security)
- **WhatsApp Cloud:** App Secret = senha (forja de payload); verify token não commitar; access token = API key de longa duração; `/health` é sem auth (só booleanos) — restrinja no proxy se quiser. (fonte: MSG/whatsapp-cloud.md § Security notes)
- **SMS:** validação `X-Twilio-Signature` (HMAC-SHA1) exige `SMS_WEBHOOK_URL`; `SMS_INSECURE_NO_SIGNATURE=true` só local. SMS sem criptografia — prefira Signal/Telegram. (fonte: MSG/sms.md § Security)
- **Email:** conta dedicada, app password, `chmod 600 ~/.hermes/.env`, `EMAIL_AUTHSERV_ID` + MTA que remove `Authentication-Results` forjados; `tls_verify: false` só em loopback. (fonte: MSG/email.md § Security; § Proton Mail Bridge)
- **Signal:** `~/.local/share/signal-cli/` contém credenciais; mantenha grupos desabilitados ou em allowlist; números redigidos nos logs. (fonte: MSG/signal.md § Security)
- **ntfy:** o tópico **é** a identidade (`title` ignorado); quem conhece o tópico fala com o agente → self-host com Access Control, tópico reservado + `NTFY_TOKEN`, ou nome longo inadivinhável. (fonte: MSG/ntfy.md § Identity model)
- **Home Assistant:** domínios bloqueados `shell_command`, `command_line`, `python_script`, `pyscript`, `hassio`, `rest_command`; entity_id validado por `^[a-z_][a-z0-9_]*\.[a-z0-9_]+$`; eventos HA sempre autorizados (sem allowlist). (fonte: MSG/homeassistant.md § Security; § Connection Management)
- **Exposição de portas:** Bot API local nunca pública; API server bind padrão `127.0.0.1`; `INSECURE_NO_AUTH` só loopback; SMS bind padrão `127.0.0.1`. Bot compartilhado: backend de terminal Docker (`TERMINAL_ENV=docker`, `TERMINAL_DOCKER_IMAGE=nousresearch/hermes-sandbox:desktop` ou `terminal.backend: docker`). (fonte: MSG/telegram.md § Step 2 (local server); MSG/open-webui.md; MSG/webhooks.md; MSG/sms.md; TEAM § Use Docker for Safety)

---

## 7. Lacunas e contradições

1. **Logs no Linux:** índice e tutorial dizem `journalctl --user -u hermes-gateway`; o tutorial atribui `~/.hermes/logs/gateway.log` só ao macOS, mas o índice ("Where to look") e a página do Telegram usam `~/.hermes/logs/gateway.log` também no Linux. Ambos aparentemente existem. (fonte: TEAM § Log Locations; MSG/index.md § Where to look when a platform is paused; MSG/telegram.md § Step 4 local server)
2. **Modos de `tool_progress`:** tutorial lista `off|new|all|verbose`; índice inclui `log`. Tutorial diz que usuários mudam com `/verbose`; índice exige `display.tool_progress_command: true` para habilitar `/verbose` no chat. (fonte: TEAM § Configure Tool Progress Display; MSG/index.md § Tool Progress Notifications)
3. **Restart após mudar allowlist Telegram:** tutorial manda reiniciar após editar `TELEGRAM_ALLOWED_USERS` no `.env`; telegram.md diz que edições no `config.yaml` valem na próxima mensagem sem restart (nada afirma sobre `.env` ao vivo). (fonte: TEAM § Approach A; MSG/telegram.md § Group Allowlisting)
4. **Onde colocar chaves de plataforma:** exemplos alternam `telegram.*` (top-level), `platforms.telegram.extra.*` e `gateway.platforms.telegram.extra.*`; a caution diz que só `platforms.<name>.extra` é deep-merged e `telegram.extra` é descartado. A relação exata entre `gateway.platforms.*` e `platforms.*` não é documentada. Idem webhook: exemplo de forum topic usa `webhooks: routes:` em vez de `platforms.webhook.extra.routes`. (fonte: MSG/telegram.md § Step 4 caution e demais exemplos; MSG/webhooks.md § Forum Topic Delivery)
5. **WhatsApp Baileys — capacidades conflitantes:** tabela de comparação da Cloud API diz que Baileys não tem read receipts, nem typing, e botões só por texto; whatsapp.md documenta `send_read_receipts`, o índice marca Typing ✅ e Baileys tem clarify-as-poll. Índice marca Voice "—" para WhatsApp, mas whatsapp.md documenta transcrição de voz de entrada e TTS de saída. (fonte: MSG/whatsapp-cloud.md § Comparison; MSG/whatsapp.md §§ Voice Messages, Native Polls; MSG/index.md § Platform Comparison)
6. **Tool progress no WhatsApp:** "enabled by default — no configuration needed" vs seção de customer-facing que diz padrão `new`; coerentes, mas a página de índice não lista padrão para WhatsApp. (fonte: MSG/whatsapp.md §§ Tool Progress, Customer-facing bot)
7. **Duas seções "Proxy Support" no Telegram:** a primeira dá precedência a `TELEGRAM_PROXY`/`telegram.proxy_url`; a segunda lista só `HTTPS_PROXY`→`HTTP_PROXY`→`ALL_PROXY`→minúsculas, sem mencionar `TELEGRAM_PROXY`. (fonte: MSG/telegram.md § Proxy Support (ambas))
8. **Conflitos de porta por padrão (inferência a partir de padrões documentados):** signal-cli daemon `127.0.0.1:8080` e listener SMS `8080` (bind `127.0.0.1`) colidem se ambos no mesmo host; Open WebUI publica host `3000` e a bridge WhatsApp usa `3000`. Nenhum doc alerta sobre isso. (fonte: MSG/signal.md § Step 2; MSG/sms.md § Step 3; MSG/open-webui.md § 4; MSG/whatsapp.md § Multiple profiles)
9. **SMS atrás de `127.0.0.1`:** bind padrão `127.0.0.1` mas exemplo de webhook `https://your-server:8080/webhooks/twilio`; a necessidade de tunnel/reverse proxy (ou `SMS_WEBHOOK_HOST`) só é sugerida no tip de execução local. (fonte: MSG/sms.md)
10. **Ambiente do serviço systemd:** como `.env`/PATH chegam à unit no Linux é **não documentado** (só o plist do macOS é descrito; HA diz que `.env` é "auto-merged at startup"). (fonte: MSG/index.md § macOS (launchd); MSG/homeassistant.md § Troubleshooting)
11. **`EMAIL_AUTHSERV_ID`:** exemplo manual o coloca sob "Security (recommended)", mas comentário e tabela dizem obrigatório. Índice diz que email ignora desconhecidos "unless email pairing is explicitly enabled" — o mecanismo é `platforms.email.unauthorized_dm_behavior: pair`. (fonte: MSG/email.md § Manual Configuration; § Environment Variables Reference; MSG/index.md § DM Pairing)
12. **Formato de números:** WhatsApp/WA Cloud sem `+`; Signal/SMS E.164 com `+`; exemplos do índice usam `+155****4567` (redigido). (fonte: MSG/whatsapp.md; MSG/signal.md; MSG/sms.md; MSG/index.md § Security)
13. **Lista de `deliver` em webhooks:** tabela de propriedades inclui `qqbot`; tabela "Delivery Options" não. (fonte: MSG/webhooks.md)
14. **Tabela de chat commands incompleta:** `/topic`, `/platform`, `/queue`, `/steer`, `/verbose`, `/cron` aparecem em outras seções, não na tabela. (fonte: MSG/index.md § Chat Commands)
15. **Não documentado nestes arquivos:** padrões de `gateway.streaming.enabled`, `streaming.edit_interval`, `restart_loop_guard.max_gap_seconds`, `TELEGRAM_ALLOW_BOTS`; timeout de resposta do agente por plataforma; respostas HTTP 401 do adapter de webhooks; integração Google Workspace (fora deste recorte); como o WhatsApp bridge encontra Node sob systemd.
16. **Session reset:** o pedido de "políticas de reset" esbarra no fato de o core não ter mais reset automático; só via plugin `hermes-session-reset-policy` (cujas opções não estão descritas aqui). (fonte: MSG/index.md § Session continuity)
