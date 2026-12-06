# 09 — Gateway: operação, multi-perfil, monitoramento, Discord/Slack/Matrix

Extrato do repositório oficial `NousResearch/hermes-agent` (commit a58c96e). Todos os caminhos de fonte são relativos a `website/docs/`. Comandos, chaves, variáveis, caminhos, portas, métricas e defaults estão verbatim. Onde a documentação não diz algo, está marcado "não documentado".

Abreviações de fonte usadas abaixo:
- `MPG` = `user-guide/multi-profile-gateways.md`
- `GI` = `developer-guide/gateway-internals.md`
- `GM` = `developer-guide/gateway-monitoring.md`
- `GSL` = `developer-guide/gateway-session-lifecycle.md`
- `DC` = `user-guide/messaging/discord.md`, `SL` = `user-guide/messaging/slack.md`, `MX` = `user-guide/messaging/matrix.md`

---

## 1. Modelo mental

### 1.1 Arquitetura do processo gateway
- O gateway é um processo de longa duração (`GatewayRunner`, fachada em `gateway/run.py` que compõe mixins `gateway/run_*.py`). Ele contém um adapter por plataforma; cada adapter normaliza o evento bruto em `MessageEvent` e o entrega a `_handle_message()`, que despacha slash commands, cria `AIAgent` ou enfileira; a persistência é o `SessionStore` (SQLite) (fonte: `GI` § Architecture Overview; § Key Files).
- Adapters ficam em `plugins/platforms/<name>/adapter.py`; `gateway/platforms/` guarda `base.py` e os adapters HTTP de ingresso (`api_server`, `webhook`, `msgraph_webhook`). Interface comum: `connect()`/`disconnect()`, `send()`, `handle_message()`. SDKs de plataforma são importados de forma lazy (só quando o gateway inicia, entrega ou roda setup/status) (fonte: `GI` § Platform Adapters).
- `hermes gateway run` funciona sem serviço instalado e até sem plataforma configurada; serviço de SO é opcional e separado (`gateway.service_install_choice`: `null` | `install` | `decline`) (fonte: `GI` § Optional service installation).
- Fontes de config do gateway: `~/.hermes/.env` (chaves, tokens), `~/.hermes/config.yaml`, variáveis de ambiente (sobrescrevem). Diferente do CLI, o gateway lê `config.yaml` **sem** `DEFAULT_CONFIG` mesclado (`load_user_config_effective()`): chave ausente fica ausente e cada leitor aplica seu fallback (fonte: `GI` § Config Sources).

### 1.2 Como um turno roda (fluxo de mensagem)
1. Adapter recebe e normaliza em `MessageEvent`.
2. Guarda nível 1 (adapter base, `gateway/platforms/base.py`): se a sessão está ativa (`_active_sessions`), a mensagem vai para `_pending_messages` e um evento de interrupção é sinalizado; `/approve`, `/deny`, `/stop` passam direto (inline).
3. `_handle_message()`: resolve chave de sessão, checa autorização, despacha slash command; se agente já roda, intercepta `/stop`, `/status` etc.; senão cria `AIAgent` e roda a conversa.
4. Guarda nível 2 (`gateway/run_inbound.py`, `_running_agents`): intercepta `/stop`, `/new`, `/queue`, `/status`, `/approve`, `/deny`; qualquer outra coisa chama `running_agent.interrupt()`.
5. Resposta sai pelo adapter.
(fonte: `GI` § Message Flow; § Two-Level Message Guard)
- Autorização, em ordem: allow-all por plataforma (`TELEGRAM_ALLOW_ALL_USERS` etc.) → allowlist (`*_ALLOWED_USERS`) → pareamento por DM (`/pair`) → allow-all global (`GATEWAY_ALLOW_ALL_USERS` ou `gateway.allow_all_users`) → **default: deny**. O estado de pareamento sobrevive a restart (fonte: `GI` § Authorization; § DM Pairing Flow).

### 1.3 Chaves de sessão
- Formato: `agent:{namespace}:{platform}:{chat_type}:{chat_id}`; namespace `main` para o perfil default, `<profile>` sob multiplexação; um perfil literalmente chamado `main` vira `main~` (fonte: `GI` § Session Key Format; `MPG` § 4. Session keys are namespaced by profile).
- Forma completa: `agent:main:{platform}:{chat_type}[:{chat_id}][:{thread_id}][:{participant_id}]` (fonte: `GSL` § 4. SessionKey Generation Rules).
- Isolamento: DM sempre privado; grupo/canal isolado por usuário (`group_sessions_per_user`, default `true`); thread compartilhada (`thread_sessions_per_user`, default `false`). Sem nenhum identificador, todas as DMs da plataforma colapsam em uma sessão (fonte: `GSL` § 4; § 5. Multi-User Isolation Strategy).
- `SessionStore`: dicionário em memória persistido em `{sessions_dir}/sessions.json` (mapeia `session_key → session_id` + flags/tokens); transcrição canônica em SQLite (`sessions`/`messages`); se SQLite indisponível, cai para JSONL (degradação). `session_id` tem formato `YYYYMMDD_HHMMSS_<8hex>` (fonte: `GSL` § 2; § 3 Storage Layout).

### 1.4 Ciclo de vida da sessão
- **Criação**: `get_or_create_session()`; prioridade: `suspended=True` → força nova sessão; `resume_pending=True` → preserva `session_id`; senão retorna a existente e atualiza `updated_at` (fonte: `GSL` § State Transition Logic).
- **Reset**: só explícito — `/new` ou `/reset` (`reset_session()`, marca `is_fresh_reset=True`). `/stop` marca `suspended` (força nova sessão no próximo acesso). Inatividade e horário **nunca** rotacionam conversa; configs legadas de timer (idle/daily) são ignoradas (fonte: `GSL` § 3 Operations; § 6. Explicit Conversation Boundaries; § Conversation lifetime).
- **Expiração**: não há expiração de conversa. Há apenas poda de entradas de roteamento (`session_store_max_age_days`, default `90`, executada de hora em hora; preserva a transcrição SQLite; sessões com processos ativos são protegidas) (fonte: `GSL` § 10. Background Housekeeping; § Appendix: Key Configuration).
- **Compactação**: `/compress` reescreve a transcrição (`rewrite_transcript`); "context compression continues to manage long histories" (fonte: `GSL` § 3 Operations; § 6). Parâmetros de compressão: não documentados nestes arquivos.
- **Fim de sessão e memória**: `/new`, `/reset`, `/resume` fazem flush/finalização da sessão que sai; ociosidade não finaliza. Evicção por TTL/LRU/pressão de memória faz commit da transcrição aos provedores de memória antes de liberar, mas **não** fecha a conversa (fonte: `GI` § Memory Flush Lifecycle).

### 1.5 Fila de mensagens durante um turno
- `adapter._pending_messages[session_key]`: slot único "próxima"; reenvios sobrescrevem (colapso de rajada).
- `queued_events`: overflow para `/queue`; cada `/queue` gera exatamente um turno completo, em ordem FIFO, sem merge.
- `/new` e `/reset` limpam a fila; `/stop` descarta o follow-up do slot. Wakes internos (conclusão de delegação assíncrona, `notify+wake` de kanban/cron) sobrevivem aos três comandos. `/stop`, `/new`, `/reset` também encerram delegações em background da sessão.
(fonte: `GSL` § 8. Message Queuing Flow)

### 1.6 Cache de agentes
- LRU de `AIAgent` por `session_key` (preserva prompt cache): máx `128` (`agent.agent_cache.max_size`), TTL ocioso `3600`s (`agent.agent_cache.idle_ttl_secs`), orçamento de memória `agent.agent_cache.memory_high_mb` (default `auto`) (fonte: `GSL` § 11. Agent Cache).
- Válvula de pressão (`_sweep_agent_cache_under_pressure()`): a cada tick compara memória anônima (cgroup `memory.stat` `anon` sob limite de cgroup, senão RSS anônimo do processo) com `memory_high_mb`; acima, evita agentes LRU e roda `malloc_trim`. `auto` deriva de `memory.high`, depois `memory.max`, depois cgroup v1, senão RAM total. `0`/`off` desativa. Nunca evita: agentes no meio do turno; os `protect_recent` mais recentes; sessões cuja transcrição não chegou ao disco (fonte: `GSL` § Memory-Pressure Eviction).
- Motivação documentada: sem isso o RSS cresce até o cgroup estrangular e o SIGTERM não consegue fazer flush dentro do stop timeout do systemd (#80764) (fonte: `GSL` § Memory-Pressure Eviction).

### 1.7 Restart, drain e trabalho em andamento
- Desligamento gracioso: o sistema de drain marca `resume_pending` (`mark_resume_pending()`) para sessões ainda no meio do turno quando o timeout de drain dispara; razões `"restart_timeout"`, `"shutdown_timeout"`; ao final escreve o marcador `.clean_shutdown` (fonte: `GSL` § Drain-Timeout Marking; § Clean Shutdown Marker). **Valor/chave do timeout de drain: não documentado** nestes arquivos.
- Na subida: se `.clean_shutdown` existe, pula recuperação de crash e descarta marcadores órfãos (evita auto-reset após `hermes update`, `hermes gateway restart`, `/restart`); senão roda `_recover_unclean_sessions()` → `_suspend_stuck_loop_sessions()` → enfileira inbound enquanto o restore roda (`_startup_restore_in_progress`) → para cada sessão `resume_pending` sintetiza um `MessageEvent` para o agente continuar sozinho (fonte: `GSL` § Startup Recovery Sequence).
- Crash recovery atua só sobre marcadores duráveis de turno ativo: (a) resposta persistida mas não registrada no ledger → entregue uma vez com aviso "Recovered reply", sem regenerar; (b) sem resposta persistida → `resume_pending=True`, `resume_reason="restart_interrupted"`, retoma uma vez (fonte: `GSL` § Crash recovery).
- Detecção de loop travado: `{HERMES_HOME}/restart_counts.json` conta restarts consecutivos; sessão ativa em 3+ restarts é suspensa (nova sessão limpa) (fonte: `GSL` § Stuck-Loop Detection).
- Camada de autoridade (admissões duráveis): um turno `started` quando o gateway morreu é recuperado como `unknown`; não é reexecutado e **pausa a FIFO da sessão**. Resolver com `prompt.resolve_unknown`, no Desktop ("Turn lost during restart" → **Discard**) ou no CLI `/discard <admission_id>`; o usuário de mensageria recebe um aviso uma vez por pausa e pode usar `/reset` (fonte: `GI` § Shared authority pending-input snapshots). Entradas nunca iniciadas são recuperadas após conectar adapters, revalidando rota/transporte/autorização; ficam na fila se algo faltar (fonte: `GI` § Native admission startup recovery).

### 1.8 Arquivos de estado, PID e locks
| Arquivo | Papel | Fonte |
|---|---|---|
| `~/.hermes/gateway.pid` (perfil nomeado: `~/.hermes/profiles/<profile>/gateway.pid`) | PID com escopo de perfil | `GI` § Process Management; `MPG` § Stale PID after a crash |
| `gateway_state.json` (home default) | estado do gateway; `served_profiles`; adapters secundários como `<profile>:<platform>` | `MPG` § 5. One PID/lock and one status surface |
| `gateway.lock` (por perfil) | reserva do perfil; o multiplexador toma o lock de cada perfil servido | `MPG` § Which profiles are served |
| `gateway.sock` / `gateway.sock.path` | socket de controle local (0600) / ponteiro | `GI` § Local control socket |
| `gateway.parked` (home do perfil) | perfil estacionado (não servido) | `MPG` § Stopping one profile without stopping the host |
| `profiles_run_elsewhere/<profile>.json` (raiz Hermes) | perfil roda em outro host via plugin | `MPG` § Profiles a plugin runs elsewhere |
| `.clean_shutdown` | marcador de saída limpa | `GSL` § Clean Shutdown Marker |
| `{HERMES_HOME}/restart_counts.json` | contador de restarts p/ stuck-loop | `GSL` § Stuck-Loop Detection |
| `{sessions_dir}/sessions.json` | mapa de sessões | `GSL` § 3 |
| `~/.hermes/gateway_migration.json` | manifesto de migração multiplex (retomada) | `MPG` § What the migration does |
| `gateway/discord_message_recovery.db` (por perfil) | ledger de backfill Discord | `DC` § `discord.missed_message_backfill` |
| `~/.hermes/platforms/matrix/store/` (`crypto.db`) | chaves E2EE Matrix | `MX` § Enable E2EE |
| `~/.hermes/slack_tokens.json` | tokens OAuth multi-workspace | `SL` § OAuth Token File |
- Liveness é decidida por PID + fingerprint de start-time (`gateway.status.live_gateway_pid_for_home`), nunca só pela existência do PID (fonte: `GI` § Process Management).
- Token locks: adapters com credencial única chamam `acquire_scoped_lock()`/`release_scoped_lock()` para impedir dois perfis no mesmo token (fonte: `GI` § Token Locks).

### 1.9 Logs
- Default: `~/.hermes/logs/gateway.log`, `~/.hermes/logs/gateway.error.log`; perfil nomeado: `~/.hermes/profiles/<name>/logs/gateway.log` e `gateway.error.log`. Sob multiplexação, `agent.log` / `errors.log` / `gateway.log` ficam na home de cada perfil; `logs/mcp-stderr.log` por perfil (fonte: `MPG` § Viewing logs; § What is isolated per profile).
- Viewer: `hermes logs -f`, `hermes -p coder logs -f`, `hermes logs --help` (fonte: `MPG` § Viewing logs).

### 1.10 Múltiplos perfis: um processo por perfil vs multiplexação
- **Multiplexação é o default** (`gateway.multiplex_profiles` default `true`): um único processo gateway (host) serve o perfil default + todo perfil vivo em `profiles/`, cada turno resolvendo config, skills, memória, SOUL e chaves do perfil roteado; credenciais nunca são compartilhadas (fonte: `MPG` § Alternative: one gateway for all profiles (multiplexing); § Pinning the flag).
- Chave não definida = pedido resolvido no boot por preflight: multiplexa só se ≥2 perfis, nenhum secundário rodando gateway próprio, sem credencial de bot duplicada e sem plataforma com bind de porta sem ingresso `/p/<profile>/`. Se nada bloqueia, escreve `gateway.multiplex_profiles: true` no `config.yaml` default; se bloqueia, sobe servindo só o default e exibe aviso em caixa (também em `hermes update`, `hermes gateway status` e `/api/status` → `multiplex_standalone_reason`). `false` está **aposentado** (reescrito para `true` com aviso). `GATEWAY_MULTIPLEX_PROFILES` no ambiente equivale a `true` explícito (fonte: `MPG` § Alternative…).
- Um-processo-por-perfil **não é mais topologia suportada implicitamente**: `hermes -p <name> gateway install|start|run` recusa com exit 78 sem `--force`. Saídas: `gateway.standalone: true` no `config.yaml` do perfil (shim temporário, será removido) ou `--force` apenas para fronteiras reais (frota em usuários UNIX diferentes; `HERMES_HOME` fora de `<default home>/profiles/`) (fonte: `MPG` § No new per-profile gateways; § Temporary: `gateway.standalone: true`).
- Compartilhado por design: o processo, PID/lock e `gateway_state.json` (home default), o único listener HTTP, e a tabela `profile_routes` (declarada no default) (fonte: `MPG` § What is isolated per profile).
- Conjunto servido é **vivo**: perfil criado é servido sem restart (ping no socket de controle + rescan a cada 30 s); perfil cujo `state.db` não abre é estacionado (`Profile '<name>' not served`) e os demais continuam (fonte: `MPG` § Which profiles are served).
- Sob multiplexação, `hermes gateway stop` no default derruba todos os perfis servidos; `hermes -p x gateway stop` num secundário servido o estaciona (park) (fonte: `MPG` § Stopping one profile…; `GI` § Process Management). Nota: `GI` § Process Management diz que `hermes -p x gateway stop` para secundário servido "refuses with exit 78" — ver §7.
- Códigos de saída de ciclo de vida: attach bem-sucedido sai 0 (75 sob supervisor, para o unit tentar de novo); 78 (`EX_CONFIG`) = recusa permanente/config; perfil marcado "run elsewhere" sai 78 (fonte: `MPG` § Alternative…; § Profiles a plugin runs elsewhere; `GI` § Process Management).

---

## 2. Procedimentos

### 2.1 Gateways para vários perfis num host (topologia recomendada: multiplexador)
1. Criar perfis: `hermes profile create coder` etc. Configurar cada um (`coder setup`); para perfil servido, o setup **pula** a instalação de serviço e imprime *"Profile 'coder' is already served by the default multiplexer"* (fonte: `MPG` § Quick start; § 1. Secondary profiles must not start their own gateway).
2. Instalar/iniciar só o host a partir do perfil default: `hermes gateway install` / `hermes gateway start` (fonte: `MPG` § No new per-profile gateways).
3. Fixar o flag (opcional): `hermes config set gateway.multiplex_profiles true` + `hermes gateway restart` (fonte: `MPG` § Pinning the flag).
4. Tokens: cada perfil com seu **próprio** token por plataforma de polling/conexão (Telegram, Discord, Slack, Matrix, Signal…), no `.env` do perfil (`~/.hermes/profiles/<name>/.env`, `chmod 600`) (fonte: `MPG` § 3. Per-credential platforms…; § Editing configuration).
5. Portas: nada de segunda porta. HTTP de secundários entra no listener do default com prefixo, ex.: `POST http://host:8644/p/coder/webhooks/<route>`; API: `/p/coder/v1/...` autenticado pelo `API_SERVER_KEY` do `.env` do próprio `coder`. Secundário **não** deve habilitar `api_server`/`webhook` próprio. Plataformas de porta (Twilio, LINE, Teams, BlueBubbles, Graph, WhatsApp Cloud, WeCom callback, Feishu webhook) usam `/p/<profile>/<path>`; `SMS_WEBHOOK_PORT`, `LINE_PORT`, `TEAMS_PORT` do secundário são ignorados (fonte: `MPG` § 2. HTTP-inbound platforms…; § Inbound-port platforms under the multiplexer).
6. Verificar: `hermes gateway status` (lista servidos e URLs de callback), `hermes -p coder gateway status` ("✓ Gateway is running via the default-profile multiplexer"), `hermes status --full` (`Serves: coder, research`) (fonte: `MPG` § Inbound-port platforms…; § 5).
7. Migrar frota antiga por-perfil: `hermes gateway migrate --multiplex --dry-run` (plano/bloqueios) e `hermes gateway migrate --multiplex` (`-y` pula confirmação). Passos: para/desinstala serviços secundários (registro em `~/.hermes/gateway_migration.json`), seta flag, reinicia default no mesmo gerenciador de serviço, espera `served_profiles` cobrir todos. Transacional com rollback; reexecutar retoma (fonte: `MPG` § Migrating from per-profile gateways; § What the migration does; § Failure handling and resuming).
8. Desligar migração automática do `hermes update`: `hermes config set gateway.auto_multiplex_migration false` (no default) (fonte: `MPG` § Opting out of the automatic migration).
9. Docker/s6: cada perfil tem slot `/run/hermes-service/gateway-<profile>`; o boot registra slots nomeados como down e multiplexa no slot raiz (fonte: `MPG` § Docker / Hermes Cloud (s6-supervised container)).
10. Rotear um bot compartilhado para perfis: `gateway.profile_routes` (campos `name`, `platform`, `guild_id`, `chat_id`, `thread_id`, `user_id`, `bot_profile`, `profile`; especificidade `user_id`=16, `thread_id`=8, `chat_id`=4, `guild_id`=2). Requer multiplexação; rota para perfil inexistente rejeita o ingresso (fonte: `MPG` § Routing shared-bot chats to profiles (`profile_routes`)).

### 2.2 Gerenciar um perfil dentro do host
```bash
hermes -p coder gateway stop     # estaciona (escreve gateway.parked); demais seguem
hermes -p coder gateway start    # desestaciona e serve de novo
hermes -p coder gateway restart  # reconecta coder relendo config
```
O host re-escaneia a cada 30 s; `gateway status` mostra `parked (hermes -p coder gateway start)`. O perfil de lançamento (default) não pode ser desservido (fonte: `MPG` § Stopping one profile without stopping the host).

### 2.3 Topologia legada (um serviço por perfil) — só com `--force`/standalone
- Atalhos por perfil: `coder gateway run|start|stop|restart|status|install|uninstall` = `hermes -p coder gateway <action>` (fonte: `MPG` § Manage one profile).
- Arquivos de serviço: macOS `~/Library/LaunchAgents/ai.hermes.gateway-<profile>.plist`; Linux `~/.config/systemd/user/hermes-gateway-<profile>.service`; default mantém `ai.hermes.gateway.plist` / `hermes-gateway.service`. Serviço de sistema: `sudo hermes gateway install --system` (roda como o usuário via `User=`) (fonte: `MPG` § Service files; § When to use this).
- Standalone com API/webhook próprios: dar `API_SERVER_PORT` / `WEBHOOK_PORT` distintos no `.env` do perfil (fonte: `MPG` § Temporary: `gateway.standalone: true`).
- Script `~/.local/bin/hermes-gateways {start|stop|restart|status|list}` (laço sobre perfis; default sem `-p`). **Não** usado em modo multiplex (fonte: `MPG` § Start, stop, or restart all gateways at once; § 1).
- Manter vivo após logout: `sudo loginctl enable-linger "$USER"`; inibir suspensão: `systemd-inhibit --what=idle:sleep --who=hermes --why="gateways running" sleep infinity &` (fonte: `MPG` § Linux — `systemd-inhibit` or `loginctl`).

### 2.4 Monitorar um gateway
- **Status/CLI**: `hermes gateway status`, `hermes -p <p> gateway status`, `hermes status --full`, `hermes profile list`, `hermes doctor` / `hermes -p <profile> doctor`, `hermes -p coder cron status` (heartbeat do ticker), `systemctl --user list-units 'hermes-gateway-*'` (fonte: `MPG` § Identify what's actually running; § Health check; § 5).
- **HTTP**: `/api/status` (dashboard; inclui `served_profiles`, `parked_profiles`, `gateway_shared_with`, `multiplex_standalone_reason`, bloco `memory`) (fonte: `MPG` § Stopping one profile…; § 1; `GM` § What gets exported). `GET /health` no API server (porta `8642` default) aparece como teste de alcance no proxy mode Matrix (fonte: `MX` § Step 1: Configure the Host (macOS)). Endpoint de métricas Prometheus/scrape local: não documentado — métricas saem via push OTLP.
- **OTLP** (opcional, sem sidecar): 
```yaml
monitoring:
  gateway_health_export:
    enabled: true
  export:
    otlp:
      enabled: true
      endpoint: http://collector-host:4318/v1/traces   # metrics/logs derive
      headers_env: {}   # header name -> ENV VAR NAME (values never stored)
```
Postura: `hermes monitoring status`. SDK vem do extra `otlp`; se faltar SDK ou o coletor cair, o gateway segue normal (fail-open) (fonte: `GM` § Enabling).
- Métricas (`/v1/metrics`): `hermes.gateway.up/state/busy/drainable/active_agents/background_work/background_delegations/restart_requested`, `hermes.platform.up/degraded` (atributo `error_code`), `hermes.gateway.previous_exit`, `hermes.gateway.memory_pressure`, gauges do cron (heartbeat, last-success age, catch-up, enabled/running, overdue). Traces: `gateway.lifecycle` (`starting -> running -> draining -> stopped`, `startup_failed`), `gateway.health_snapshot`, `hermes.cron_execution`. Logs: só avisos/erros com corpo constante (fonte: `GM` § What gets exported).
- `active_agents` = turnos foreground + cron em voo + API runs (o que é drenado no shutdown); `background_work` = subagentes de `delegate_task` em background, `terminal(background=true)`, workers kanban (por tarefa); `background_delegations` = unidades de delegação (alertar contra `delegation.max_concurrent_children`) (fonte: `GM` § What gets exported).
- Alertas sugeridos: `hermes_gateway_up == 0`; `absent_over_time(hermes_gateway_up[5m])`; `hermes_platform_up == 0`; `hermes_cron_scheduler_heartbeat_age_seconds > 180`; `hermes_cron_scheduler_last_success_age_seconds > 300`; `hermes_cron_jobs_overdue > 0`; `hermes_gateway_previous_exit{hermes_previous_exit=~"oom_kill_cgroup|watchdog_memory_starved"} == 1` (fonte: `GM` § Generic fleet queries and alerts).
- Status push para URL da implantação: `GATEWAY_STATUS_REPORT_URL` (só no ambiente de lançamento; ignorado em `.env`), POST ~a cada 2 min (60–600 s via `Report-Interval`), só o gateway do perfil default reporta (fonte: `GM` § Status reports to a deployment URL).

### 2.5 Restart gracioso
- `hermes gateway restart` (ou `coder gateway restart`; Linux: `systemctl --user restart hermes-gateway-<profile>.service`). Após editar `.env`/`config.yaml`, reiniciar o gateway afetado (fonte: `MPG` § Editing configuration; § Forcing a hard reset of one service).
- Restart drena turnos ativos; os que estouram o drain ficam `resume_pending` e retomam sozinhos; `.clean_shutdown` evita auto-reset (fonte: `GSL` § Drain-Timeout Marking; § Clean Shutdown Marker).
- No Desktop/dashboard, "Restart" de um perfil servido reinicia o multiplexador inteiro, após confirmação *"Restart the shared gateway? All bots on this device reconnect…"* (fonte: `MPG` § 1).
- Após `hermes update`: gateways são reiniciados pela própria atualização; se `client_code_sha` ≠ `endpoint.code_sha`, o gateway sobreviveu ao update → `hermes gateway restart` (fonte: `MPG` § Updating the code; `GI` § `hermes gateway attach`).

### 2.6 Configurar Discord
1. Developer Portal → **New Application**; anotar **Application ID** (fonte: `DC` § Step 1).
2. **Bot**: Public Bot ON (para link da aba Installation), Require OAuth2 Code Grant OFF (fonte: `DC` § Step 2).
3. **Privileged Gateway Intents**: ligar **Message Content Intent** (obrigatório) e **Server Members Intent** (obrigatório na tabela; necessário para usernames/roles) → Save Changes (fonte: `DC` § Step 3).
4. **Reset Token**, copiar (mostrado uma vez) (fonte: `DC` § Step 4).
5. Convite: escopos `bot` + `applications.commands`; URL manual `https://discord.com/oauth2/authorize?client_id=YOUR_APP_ID&scope=bot+applications.commands&permissions=309237763136`. Inteiros: Minimal `117760`, Recommended `309237763136`, Full (voz) `309240908864` (fonte: `DC` § Step 5).
6. Convidar (requer **Manage Server**); obter User ID com Developer Mode (fonte: `DC` § Step 6; § Step 7).
7. `hermes gateway setup` → Discord (valida token, checa intents, imprime convite, allowlista o dono) ou `.env`: `DISCORD_BOT_TOKEN=…`, `DISCORD_ALLOWED_USERS=…`; iniciar `hermes gateway` (fonte: `DC` § Step 8).
8. Opcional: `/sethome` ou `DISCORD_HOME_CHANNEL` (fonte: `DC` § Home Channel).

### 2.7 Configurar Slack
1. `hermes slack manifest --agent-view --write` → `~/.hermes/slack-manifest.json`; api.slack.com/apps → Create New App → From an app manifest (fonte: `SL` § Option A).
2. (Manual) Bot Token Scopes: `chat:write`, `app_mentions:read`, `channels:history`, `channels:read`, `groups:history`, `im:history`, `im:read`, `im:write`, `mpim:history`, `mpim:read`, `users:read`, `files:read`, `files:write`; opcionais `groups:read`, `assistant:write` (fonte: `SL` § Step 2).
3. Socket Mode ON → App-Level Token com `connections:write` (`xapp-` = `SLACK_APP_TOKEN`) (fonte: `SL` § Step 3).
4. Eventos: `message.im`, `message.mpim`, `message.channels`, `message.groups` (recomendado), `app_mention` (fonte: `SL` § Step 4).
5. App Home → Messages Tab ON + "Allow users to send Slash commands and messages from the messages tab" (fonte: `SL` § Step 5).
6. Install to Workspace → `xoxb-` = `SLACK_BOT_TOKEN`. Mudou escopo/evento → **reinstalar** (fonte: `SL` § Step 6).
7. `.env`: `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN`, `SLACK_ALLOWED_USERS` (Member IDs `U…`); opcional `SLACK_HOME_CHANNEL`, `SLACK_HOME_CHANNEL_NAME`. Iniciar: `hermes gateway` / `hermes gateway install` / `sudo hermes gateway install --system` (fonte: `SL` § Step 8).
8. `/invite @Hermes Agent` em cada canal (fonte: `SL` § Step 9).

### 2.8 Configurar Matrix
1. Conta do bot (ex.: `register_new_matrix_user -c /etc/synapse/homeserver.yaml http://localhost:8008`) (fonte: `MX` § Step 1).
2. Access token (Element → Settings → Help & About → Advanced, ou `POST /_matrix/client/v3/login`) ou login por senha (`MATRIX_USER_ID` + `MATRIX_PASSWORD`) (fonte: `MX` § Step 2).
3. `hermes gateway setup` → Matrix, ou `.env`: `MATRIX_HOMESERVER`, `MATRIX_ACCESS_TOKEN`, `MATRIX_ALLOWED_USERS`, `MATRIX_ALLOWED_ROOMS` (fonte: `MX` § Step 4; § Private Deployment Hardening).
4. E2EE: `hermes pm install --extra matrix-e2ee` + `libolm` (`sudo apt install libolm-dev`); `MATRIX_E2EE_MODE=required` (ou `optional`); `MATRIX_RECOVERY_KEY=…` para cross-signing (log esperado: `Matrix: cross-signing verified via recovery key`) (fonte: `MX` § Requirements; § Enable E2EE; § Cross-Signing Verification).
5. Iniciar `hermes gateway`; convidar o bot (auto-join) (fonte: `MX` § Start the Gateway).
6. macOS/Windows com E2EE: proxy mode — host com `API_SERVER_ENABLED=true`, `API_SERVER_KEY`, `API_SERVER_HOST=0.0.0.0` (porta `8642`); container Linux com credenciais Matrix + `GATEWAY_PROXY_URL` / `GATEWAY_PROXY_KEY` (fonte: `MX` § Proxy Mode (E2EE on macOS)).

---

## 3. Parâmetros

### 3.1 Runtime do gateway / sessões / cache
| Chave / env | Default | Efeito | Fonte |
|---|---|---|---|
| `gateway.multiplex_profiles` (ou top-level `multiplex_profiles`) | não definido → resolvido no boot (efetivamente `true`); `false` aposentado | um processo serve todos os perfis | `MPG` § Alternative… |
| `GATEWAY_MULTIPLEX_PROFILES` | — | equivale a `true` explícito | `MPG` § Alternative… |
| `gateway.standalone` | — | (só perfil nomeado) host não o serve; shim temporário; sem env var | `MPG` § Temporary… |
| `gateway.auto_multiplex_migration` | `true`/ausente | `false` impede fold automático no `hermes update`; relido a cada rescan (~30 s) | `MPG` § Opting out… |
| `gateway.profile_routes` | — | roteia chats de bot compartilhado a perfis | `MPG` § Routing… |
| `gateway.service_install_choice` | `null` | `install`/`decline`; reset com `hermes config set gateway.service_install_choice null` | `GI` § Optional service installation |
| rescan de perfis | 30 s | detecta parked/novos/standalone | `MPG` § Stopping one profile… |
| `hermes gateway ensure --json --timeout 60` | `60` s | prazo total para descobrir/iniciar runtime | `GI` § `hermes gateway ensure` |
| `agent.gateway_timeout` | `1800` | timeout de turno do agente (30 min) | `GSL` § Appendix |
| `agent.gateway_auto_continue_freshness` | `3600` | janela de frescor para resume | `GSL` § Appendix |
| `group_sessions_per_user` | `true` | isola sessão por usuário em grupos | `GSL` § Appendix |
| `thread_sessions_per_user` | `false` | threads compartilhadas | `GSL` § Appendix |
| `session_store_max_age_days` (ou `gateway.session_store_max_age_days`) | `90` (`0`=off) | poda horária de entradas de roteamento | `GSL` § Appendix |
| `agent.agent_cache.max_size` | `128` | teto LRU de agentes | `GSL` § Appendix |
| `agent.agent_cache.idle_ttl_secs` | `3600` | evicção por ociosidade | `GSL` § Appendix |
| `agent.agent_cache.memory_high_mb` | `auto` (`0`/`off` desativa) | orçamento anon-RSS | `GSL` § Memory-Pressure Eviction |
| `agent.agent_cache.max_evictions_per_pass` | `16` | máx sessões descartadas por passe | `GSL` § Appendix |
| `agent.agent_cache.protect_recent` | `8` | MRU nunca descartados | `GSL` § Appendix |
| stuck-loop | 3 restarts consecutivos | suspende sessão | `GSL` § Stuck-Loop Detection |
| timeout de drain (restart/shutdown) | não documentado | ao estourar → `resume_pending` | `GSL` § Drain-Timeout Marking |
| `gateway.bot_loop_guard` | 20 msgs de bot/canal em 5 min → drop 10 min; `max_hops` default 4; `bot_replies_expect_reply` | anti-loop entre bots | `DC` § Timing and limits; `MX` § Private Deployment Hardening |
| `agent.clarify_timeout` | `90` s (`0`=ilimitado) | espera de `clarify` | `DC` § Interactive Prompts (clarify) |
| `approvals.timeout` / `approvals.discord_prompt_timeout` | — / `300` (mín 30) | espera de aprovação / botões Discord | `DC` § Prompt layout |
| Portas: API server `8642`; webhook do exemplo `8644`; LINE `8646`; `msgraph_webhook` exemplo `8646`; A2A exemplo `9900` | — | — | `MX` § Configuration Reference; `MPG` § 2; small docs |
| Monitoring: `monitoring.gateway_health_export.enabled`, `monitoring.export.otlp.enabled/endpoint/headers_env` | off | export OTLP | `GM` § Enabling |
| `memory_pressure` → `unknown` | heartbeat > 150 s | — | `GM` § What gets exported |
| `GATEWAY_STATUS_REPORT_URL` | off | beats ~2 min (60–600 s) | `GM` § Status reports… |

### 3.2 Discord (principais)
| Chave | Default | Efeito |
|---|---|---|
| `DISCORD_BOT_TOKEN` | — (obrigatório) | credencial |
| `DISCORD_ALLOWED_USERS` / `DISCORD_ALLOWED_ROLES` | — | allowlist (OR); sem nenhum → nega todos |
| `DISCORD_ALLOW_ALL_USERS` / `GATEWAY_ALLOW_ALL_USERS` | `false` | abre tudo |
| `DISCORD_ALLOWED_CHANNELS` / `DISCORD_IGNORED_CHANNELS` / `DISCORD_NO_THREAD_CHANNELS` / `DISCORD_FREE_RESPONSE_CHANNELS` | — | escopo de canais |
| `DISCORD_REQUIRE_MENTION` | `true` | exige @menção em canais |
| `DISCORD_THREAD_REQUIRE_MENTION` | `false` | exige menção em threads (multi-bot) |
| `DISCORD_IGNORE_NO_MENTION` | `true` | silencia se menciona outros e não o bot |
| `DISCORD_AUTO_THREAD` / `DISCORD_FREE_RESPONSE_AUTO_THREAD` | `true` / `false` | auto-thread |
| `DISCORD_ALLOW_BOTS` / `DISCORD_BOTS_REQUIRE_INLINE_MENTION` | `"none"` / `true` | entrada de bots |
| `DISCORD_REACTIONS` / `DISCORD_HISTORY_BACKFILL` (`_LIMIT` `50`) | `true` / `true` | reações 👀/✅/❌ / contexto na menção |
| `DISCORD_COMMAND_SYNC_POLICY` | `"safe"` | `safe`/`bulk`/`off` sync de slash |
| `DISCORD_ALLOW_MENTION_EVERYONE/ROLES/USERS/REPLIED_USER` | `false`/`false`/`true`/`true` | o que o bot pode pingar |
| `DISCORD_PROXY` / `DISCORD_MAX_ATTACHMENT_BYTES` | — / `33554432` (`0`=sem teto) | proxy / anexo máx |
| `DISCORD_HOME_CHANNEL` | — | canal proativo |
| `discord.websocket_liveness_interval_seconds` | `15` | sonda WS |
| `discord.websocket_liveness_failure_threshold` | `2` | amostras ruins antes do fatal retryable |
| `discord.websocket_heartbeat_ack_max_age_seconds` | `60` | — |
| `discord.websocket_max_latency_seconds` | `30` | — |
| `discord.websocket_event_max_silence_seconds` | `14400` (`0` desliga só esta checagem) | silêncio de eventos |
| `discord.missed_message_backfill` (`enabled`, `channels`, `window_seconds`, `limit`, `max_dispatches`, `max_attempts`) | `false`, `[]`, `21600`, `100`, `10`, `3` | replay de mensagens perdidas |
| `gateway.platforms.discord.extra.slash_commands` | `true` | desligar no gateway "follower" |
| `gateway.platforms.discord.extra.allow_admin_from` / `user_allowed_commands` / `group_*` | — | gating de slash |
(fonte: `DC` § Environment Variables (`.env`); § Config File (`config.yaml`); § Gateway WebSocket health; § `discord.missed_message_backfill`; § Disabling Slash Command Registration; § Slash Command Access Control). Env vence `config.yaml` (fonte: `DC` § Configuration Reference).

### 3.3 Slack (principais)
| Chave | Default | Efeito |
|---|---|---|
| `SLACK_BOT_TOKEN` (aceita lista `xoxb-a,xoxb-b`) / `SLACK_APP_TOKEN` | — | tokens; primeiro token = conexão Socket Mode |
| `SLACK_ALLOWED_USERS` | — | sem ele, nega tudo |
| `SLACK_ALLOWED_CHANNELS` / `slack.allowed_channels` | vazio = sem restrição | DMs 1:1 isentas; MPIM não |
| `SLACK_HOME_CHANNEL` / `_NAME` | — | canal proativo |
| `slack.require_mention` | `true` | gating de canal |
| `slack.strict_mention` | `false` | toda msg precisa de menção nova |
| `slack.thread_require_mention` / `SLACK_THREAD_REQUIRE_MENTION` | `false` | — |
| `slack.ignore_other_user_mentions` / `SLACK_IGNORE_OTHER_USER_MENTIONS` | `false` | — |
| `slack.require_mention_channels` / `SLACK_REQUIRE_MENTION_CHANNELS` | — | força menção |
| `slack.free_response_channels` / `SLACK_FREE_RESPONSE_CHANNELS` | — | — |
| `slack.thread_followup_silence` / `SLACK_THREAD_FOLLOWUP_SILENCE` | `false` | — |
| `platforms.slack.extra.allow_bots` / `SLACK_ALLOW_BOTS` | `"none"` | `mentions` recomendado p/ multi-bot |
| `platforms.slack.extra.api_human_users` / `SLACK_API_HUMAN_USERS` | `[]` | posts user-token tratados como humanos |
| `platforms.slack.reply_to_mode` / `extra.reply_in_thread` | `"first"` / `true` | threading |
| `platforms.slack.typing_status_text` / `display.live_status` | `"is thinking..."` / `"full"` | status; requerem `assistant:write` |
| `slack.reaction_triggers` / `SLACK_REACTION_TRIGGERS` | off | requer `reactions:read` + eventos `reaction_added/removed` |
| `slack.unauthorized_dm_behavior` (ou global) | `"pair"` | `pair`/`ignore` |
(fonte: `SL` § Thread & Reply Behavior; § Working-State Status Line; § Live Status; § Mention & Trigger Behavior; § Channel allowlist; § Unauthorized User Handling; § Multi-Workspace Support; § Reaction Triggers)

### 3.4 Matrix (principais)
| Chave | Default | Efeito |
|---|---|---|
| `MATRIX_HOMESERVER` | — (obrigatório) | URL com `https://`, sem barra final |
| `MATRIX_ACCESS_TOKEN` ou `MATRIX_USER_ID`+`MATRIX_PASSWORD` | — | auth |
| `MATRIX_ALLOWED_USERS` / `MATRIX_ALLOWED_ROOMS` | — | allowlists (DMs isentas da de salas) |
| `MATRIX_REQUIRE_MENTION` | `true` | — |
| `MATRIX_FREE_RESPONSE_ROOMS` | — | — |
| `MATRIX_AUTO_THREAD` / `MATRIX_DM_AUTO_THREAD` / `MATRIX_DM_MENTION_THREADS` | `true` / `false` / `false` | threads |
| `MATRIX_SESSION_SCOPE` | `auto` | `auto`/`room`/`thread` |
| `MATRIX_IGNORE_USER_PATTERNS` | — | ghosts de bridge |
| `MATRIX_PROCESS_NOTICES` | `false` | `m.notice` |
| `MATRIX_REACTIONS` | `true` | — |
| `MATRIX_ALLOW_ROOM_MENTIONS` | `false` | `@room` |
| `MATRIX_E2EE_MODE` (ou `platforms.matrix.e2ee_mode`) | `off` | `off`/`optional`/`required`; `MATRIX_ENCRYPTION=true` = required |
| `MATRIX_RECOVERY_KEY` / `MATRIX_RECOVERY_KEY_OUTPUT_FILE` | — | cross-signing |
| `MATRIX_APPROVAL_REQUIRE_SENDER` | requester-bound | — |
| `MATRIX_MAX_MEDIA_BYTES` | `104857600` (100 MB) | — |
| `matrix.max_message_length` | `15000` (máx) | chunk em bytes UTF-8 |
| `platforms.matrix.extra.catch_up_window_seconds` | `0` (0–86400) | replay offline (20/sala, 100 total) |
| `MATRIX_HOME_ROOM` | — | sala proativa |
| `MATRIX_DEVICE_ID` | — | (exemplo proxy) |
| `GATEWAY_PROXY_URL` / `GATEWAY_PROXY_KEY` / `gateway.proxy_url` | — | proxy mode |
(fonte: `MX` § Mention and Threading Configuration; § Project Room Isolation; § Messages sent while the gateway is offline; § Enable E2EE; § Media Limits; § Configuration Reference)

### 3.5 Outras plataformas (só intros)
| Plataforma | O que é | Env vars / requisitos-chave |
|---|---|---|
| a2a | Protocolo Agent2Agent bidirecional (HTTP) | `gateway.platforms.a2a.extra.port` (ex. `9900`); toolset `a2a` off por padrão; `A2A_PORT`, `A2A_PUBLIC_URL`, `A2A_BEARER_TOKEN` |
| bluebubbles | iMessage via BlueBubbles num Mac sempre ligado | Server v1.0.0+; `BLUEBUBBLES_SERVER_URL`, `BLUEBUBBLES_PASSWORD` |
| buzz | Comunidade Buzz (Block/Nostr); saída CLI `buzz`, entrada WS Nostr | binário `buzz`, relay URL, `BUZZ_PRIVATE_KEY`; `BUZZ_TRANSPORT` |
| dingtalk | Plugin Hermes Labs (sem suporte) | `hermes plugins install dingtalk`; `DINGTALK_CLIENT_ID`, `DINGTALK_CLIENT_SECRET` |
| feishu | Feishu/Lark; plugin oficial | `hermes plugins install feishu`; `FEISHU_APP_ID`, `FEISHU_APP_SECRET` |
| google_chat | Bot Google Chat; Pub/Sub pull + Chat REST; sem URL pública | Workspace (não Gmail-only), GCP, SA com `roles/pubsub.subscriber`; `GOOGLE_CHAT_SERVICE_ACCOUNT_JSON`, `GOOGLE_CHAT_SUBSCRIPTION_NAME` |
| irc | IRC (asyncio stdlib), só texto | `IRC_SERVER`, `IRC_CHANNEL`, `IRC_NICKNAME` (default `hermes-bot`) |
| line | LINE Messaging API (webhook HTTPS público) | `LINE_CHANNEL_SECRET`, `LINE_CHANNEL_ACCESS_TOKEN`, `LINE_PORT` (default `8646`) |
| mattermost | Mattermost REST v4 + WebSocket | `MATTERMOST_URL`, `MATTERMOST_TOKEN`, `MATTERMOST_ALLOWED_USERS` |
| msgraph-webhook | Listener de notificações do Microsoft Graph | HTTPS público; `MSGRAPH_WEBHOOK_PORT` (ex. `8646`), `MSGRAPH_WEBHOOK_CLIENT_STATE` |
| photon | iMessage gerenciado; gRPC via sidecar Node | conta Photon, Node.js; `PHOTON_PROJECT_ID`, `PHOTON_PROJECT_SECRET` |
| qqbot | QQ Bot API v2; plugin oficial pré-instalado | `QQ_APP_ID`, `QQ_CLIENT_SECRET` |
| raft | Raft (agente externo, bridge loopback) | Raft CLI; `RAFT_PROFILE` (auto-habilita) |
| relay | Conector experimental; gateway só disca para fora, tokens no conector | `GATEWAY_RELAY_URL` (ou `gateway.relay_url`), `GATEWAY_RELAY_SECRET` |
| simplex | SimpleX via daemon `simplex-chat` (`ws://127.0.0.1:5225`) | `SIMPLEX_WS_URL`, `SIMPLEX_ALLOWED_USERS` |
| teams | Bot Teams; webhook HTTPS público | extra `teams`; `TEAMS_CLIENT_ID`, `TEAMS_CLIENT_SECRET`, `TEAMS_TENANT_ID` |
| teams-meetings | Resumo de reuniões via Graph | `hermes plugins install teams-pipeline --enable` |
| wecom | WeCom AI Bot; plugin Hermes Labs | `hermes plugins install wecom`; `WECOM_BOT_ID`, `WECOM_SECRET` |
| wecom-callback | WeCom app próprio; plugin `wecom` | `WECOM_CALLBACK_CORP_ID`, `WECOM_CALLBACK_CORP_SECRET` |
| weixin | WeChat pessoal (iLink); plugin pré-instalado | `hermes gateway setup` → QR; `WEIXIN_ACCOUNT_ID`, `WEIXIN_TOKEN` |
| yuanbao | Yuanbao; plugin Hermes Labs | `YUANBAO_APP_ID`, `YUANBAO_APP_SECRET` |
(fonte: intros de `user-guide/messaging/<plataforma>.md`, seções iniciais/Install/Prerequisites). Plugins são por perfil (`hermes -p <profile> plugins install …`) e exigem restart do gateway (fonte: `user-guide/messaging/dingtalk.md` § Install).

---

## 4. Armadilhas e avisos
- **Token duplicado entre perfis**: mesmo `(platform, token)` em dois perfis → sob multiplexação o adapter **duplicado** (sempre o do secundário) é estacionado como `fatal / duplicate_credential`, o resto segue; em per-profile o segundo gateway recusa iniciar. Auditar: `grep -H 'TELEGRAM_BOT_TOKEN\|DISCORD_BOT_TOKEN' ~/.hermes/.env ~/.hermes/profiles/*/.env`. Clones (`hermes profile create --clone`) não levam tokens (fonte: `MPG` § 3; § Token-conflict safety; § Clones do not carry channels).
- **Conflito de lock no startup**: lock vivo de outro processo é conflito de config; a plataforma fica `fatal`; se nada mais conectou, o gateway sai `78` (`gateway_state=startup_failed`) e o supervisor **para** de reiniciar (systemd `RestartPreventExitStatus=78`, s6 finish→125, launchd mapeia 78→0). Em reconexão no meio da execução, o lock é `retryable` (fonte: `GI` § Token Locks).
- **Units por perfil sob multiplexação**: unit de perfil servido faz attach e sai 75 (systemd/s6/launchd reiniciam) — loop de retry silencioso é esperado; drop-in antigo `hermes-gateway.service.d/20-replace.conf` é removido por `hermes update`/`hermes gateway restart` (fonte: `MPG` § Alternative…).
- **Portas padrão colidindo** em gateways standalone: dar `API_SERVER_PORT`/`WEBHOOK_PORT` próprios (fonte: `MPG` § Temporary…). LINE e o exemplo de `msgraph_webhook` usam ambos `8646` (fonte: `user-guide/messaging/line.md` § Step 2; `user-guide/messaging/msgraph-webhook.md` § Quick Start).
- **Plataforma de porta sem ingresso `/p/<profile>/` num secundário** bloqueia a migração/faz o multiplexador pular o perfil inteiro (fonte: `MPG` § Blockers and fixes).
- **Credencial rotacionada só no ambiente do processo** (`systemctl set-environment`, wrapper `op run` sem re-exec) não é relida quando o processo já serve outro perfil — usar `.env`/secret source ou reiniciar (fonte: `MPG` § What is isolated per profile).
- **Sessões travadas**: turno `unknown` após crash pausa toda a FIFO da sessão até `/discard <admission_id>` ou `/reset` (fonte: `GI` § Shared authority pending-input snapshots). Sessões em loop de restart são suspensas após 3 restarts (fonte: `GSL` § Stuck-Loop Detection).
- **Drain**: turnos que excedem o drain são retomados no boot (`resume_pending`), não perdidos; mas o valor do timeout não está documentado (fonte: `GSL` § Drain-Timeout Marking).
- **Discord**: sem Message Content Intent o Discord recusa a conexão (bot offline); sem allowlist/allow-all o bot conecta mas nega todos; Server Members Intent é exigido para usernames/roles (o primeiro role/username adicionado sem esse intent exige restart); dois gateways no mesmo app → `slash_commands: false` no follower (registros "flapam"); limite de 100 application commands; `max_attachment_bytes: 0` bufferiza arquivos grandes em memória; knob de liveness em `0` (exceto `websocket_event_max_silence_seconds`) ou inválido (`15s`, `nan`, `true`, `-1`) desliga a sonda inteira com warning; REST 200 não prova recepção de eventos (fonte: `DC` § Step 3; § Gateway WebSocket health; § Disabling Slash Command Registration; § Native Slash Commands for Skills; § Receiving Arbitrary File Types; § Security).
- **Slack**: sem `message.channels`/`message.groups` só funciona em DM; sem `files:read` não lê anexos; sem Messages Tab DMs bloqueadas; mudança de escopo/evento exige **reinstalar**; slash nativo não funciona em threads (usar `!cmd`); `allow_bots: all` arrisca loops; apps clássicos (RTM) obsoletos desde março/2025 (fonte: `SL` § Step 2; § Step 4; § Step 5; § Using commands inside threads (the `!cmd` prefix); § Accepting messages from other bots (`allow_bots`)).
- **Matrix**: sala com ≤2 membros é tratada como DM e ignora `MATRIX_ALLOWED_ROOMS`/menção; relógio adiantado descarta tudo; apagar `crypto.db` quebra a identidade E2EE (`device XXXX has stale one-time keys…`); `required` falha fechado sem extra/`libolm`, `optional` cai para texto plano; o bot só decifra mensagens posteriores à entrada; catch-up grava o cursor antes do dispatch (crash perde, não duplica) (fonte: `MX` § How Hermes Behaves; § Deleting the crypto store; § Messages sent while the gateway is offline; § Encryption errors / "could not decrypt event").
- **Proxy mode Matrix (v1)**: progresso de ferramentas e prompts de aprovação não são retransmitidos ao usuário Matrix (fonte: `MX` § Configuration Reference, nota Limitations).

---

## 5. Diagnóstico (sintoma → causa → correção → verificação)

| Sintoma | Causa documentada | Correção | Verificação |
|---|---|---|---|
| `gateway start/install` de perfil nomeado falha "❌ Profile 'coder' does not get a gateway of its own." (exit 78) | multiplexação: só o host default é processo de entrada | `hermes gateway install` no default; ou `hermes gateway migrate --multiplex`; ou `gateway.standalone: true` + esperar rescan ≤30 s / verbo `rescan-profiles`; `--force` só p/ fronteiras | `hermes -p coder gateway status` → "running via the default-profile multiplexer" (fonte: `MPG` § No new per-profile gateways) |
| "The host gateway already serves profile 'coder'." | host já serve o perfil | `hermes -p default gateway restart` | idem (fonte: `MPG` § No new per-profile gateways) |
| Gateway mostra `not running` mas processo vivo (PID velho) | crash deixou PID | `ps -ef \| grep "hermes_cli.*-p <profile>"`; `cat ~/.hermes/profiles/<profile>/gateway.pid`; `kill -TERM <pid>` (depois `-KILL`); `<profile> gateway start` | `gateway status` (fonte: `MPG` § Stale PID after a crash) |
| Gateway sai 78 no boot; supervisor não reinicia | lock de token tomado por processo vivo; nada mais conectou | remover duplicidade de token / parar o outro holder | `gateway_state=startup_failed` some; `hermes gateway status` (fonte: `GI` § Token Locks) |
| Um bot de um perfil mudo, outros OK | adapter estacionado `fatal / duplicate_credential` | remover token do segundo perfil ou usar `profile_routes` | runtime status sem `duplicate_credential` (fonte: `MPG` § 3; § Blockers and fixes) |
| Uma plataforma falha, demais seguem | falha de adapter isolada; peer transiente retry; liveness Discord emite fatal retryable e o watcher recria o adapter | ver log da plataforma; corrigir credencial/intents | `hermes.platform.up`/`hermes.platform.degraded` com `error_code` (fonte: `GI` § Token Locks; `DC` § Gateway WebSocket health; `GM` § What gets exported) |
| Perfil "not served" após criar | `state.db` não abre; ou `auto_multiplex_migration: false`; ou perfil marcado run-elsewhere | consertar store e `hermes profile create`/esperar rescan; `hermes gateway migrate --multiplex`; desligar no plugin | `served_profiles` em `gateway_state.json` (fonte: `MPG` § Which profiles are served; § Opting out…; § Profiles a plugin runs elsewhere) |
| Sessão "ocupada"/não responde após restart | turno `unknown` pausou a FIFO | `/discard <admission_id>`, Desktop **Discard**, ou `/reset` | usuário recebe aviso de pausa uma vez; fila retoma (fonte: `GI` § Shared authority pending-input snapshots) |
| Sessão reinicia "do nada" | `suspended` por `/stop` ou stuck-loop (3+ restarts) | investigar causa do loop de restart | `{HERMES_HOME}/restart_counts.json` (fonte: `GSL` § Stuck-Loop Detection) |
| Crescimento de memória | transcrições quentes no cache de agentes | ajustar `agent.agent_cache.memory_high_mb`, `max_size`, `idle_ttl_secs`; manter `auto` sob cgroup | `hermes.gateway.memory_pressure`, `hermes.gateway.previous_exit` (`oom_kill_cgroup`, `suspected_oom`, `watchdog_memory_starved`) (fonte: `GSL` § Memory-Pressure Eviction; `GM` § What gets exported) |
| Mensagens perdidas no restart | sem `.clean_shutdown` → recuperação; turno sem resposta → `resume_pending`; resposta persistida não entregue → "Recovered reply"; Discord: resume window expirou; Matrix: eventos antigos descartados | Discord `missed_message_backfill.enabled: true`; Matrix `catch_up_window_seconds`; preferir restart gracioso | logs `Matrix: initial sync skipped N message(s)…`; ledger `gateway/discord_message_recovery.db` (fonte: `GSL` § Crash recovery; `DC` § `discord.missed_message_backfill`; `MX` § Messages sent while the gateway is offline) |
| `ensure` exit 4/7 com `profile_mismatch` / `service_account_mismatch` / `service_identity_unverified` | serviço aponta outro perfil/conta/definição não verificável | `systemctl [--user] show <unit> --all`; reparar serviço | exit `0` (fonte: `GI` § `hermes gateway ensure`) |
| Discord bot offline + log de privileged intents | Message Content Intent off | habilitar no Portal + `hermes gateway restart` | log nomeia intents; bot online (fonte: `DC` § "Privileged intents"…) |
| Discord online mas mudo | sem política de acesso (fail closed 0.18) | `DISCORD_ALLOWED_USERS`/`ROLES`/`CHANNELS` ou allow-all | some o warning "No Discord access policy configured…" (fonte: `DC` § Bot is online but not responding) |
| Slack só funciona em DM | eventos `message.channels`/`message.groups` ausentes | adicionar, reinstalar, `/invite` | Quick Checklist (fonte: `SL` § Troubleshooting) |
| Slack `not_authed`/`invalid_auth`/`missing_scope` | token inválido / escopo faltando | regenerar tokens / adicionar escopo e reinstalar | — (fonte: `SL` § Troubleshooting) |
| Matrix conectado mas descarta tudo | relógio adiantado | `sudo timedatectl set-ntp true` + restart | `timedatectl status` "System clock synchronized: yes" (fonte: `MX` § clock skew) |
| Matrix "could not decrypt event" | libolm faltando, device não confiável, identidade mudou | novo access token, apagar `crypto.db`, `MATRIX_RECOVERY_KEY`, `/discardsession` no Element | log `Matrix: cross-signing verified via recovery key` (fonte: `MX` § Upgrading from a previous version with E2EE) |

---

## 6. Segurança
- Default **deny** em todas as plataformas sem allowlist/allow-all; prefira allow-all por plataforma a `GATEWAY_ALLOW_ALL_USERS` (fonte: `GI` § Authorization; `DC` § Environment Variables). Uma plataforma `open` sem `GATEWAY_ALLOW_ALL_USERS` ou opt-in específico aborta a inicialização (fonte: `MPG` § 2).
- Isolamento multi-perfil: chaves, autorização, MCP, terminal, aprovações, logs e egress resolvidos pelo perfil roteado; opt-in de allow-all no default nunca abre bot secundário; envio nunca cai para o bot do default; denylist de `MEDIA:` impede anexar `.env`, `auth.json`, `state.db` etc. de outro perfil (fonte: `MPG` § What does **not** change; § What is isolated per profile). Consolidar frota com `User=` diferentes troca isolamento do kernel por isolamento em processo — decisão do operador (fonte: `MPG` § Boundaries `hermes update` never crosses on its own).
- `profile_routes` com `user_id` não é autorização deny-by-default; parear `user_id` com `guild_id` em gateways multi-workspace (fonte: `MPG` § Routing…).
- Socket de controle: só mesmo usuário (SO_PEERCRED/getpeereid), socket 0600, nunca TCP; tickets 256 bits, 30 s, uso único, não logar nem pôr em URL; ticket HTTP exige peer loopback e **nenhum** header `Origin` (fonte: `GI` § Local control socket; § Private native HTTP authentication).
- Monitoramento OTLP é content-free (sem prompts, mensagens, nomes de job, perfis) (fonte: `GM` § Gateway Monitoring).
- `/login` só em DM pareada; definir `allow_admin_from` em gateways compartilhados (fonte: `GI` § `/login`). Gating de slash por escopo (DM vs grupo) via `allow_admin_from`/`user_allowed_commands` (fonte: `DC` § Slash Command Access Control).
- Discord: bloquear `@everyone`/`@here`/roles (default); `DISCORD_ALLOWED_ROLES` para equipes rotativas; edições de listas em `config.yaml` valem na próxima mensagem (fonte: `DC` § Security; § Mention Control).
- Slack: `.env` com permissão `600`; rotacionar tokens; Socket Mode não expõe endpoint (fonte: `SL` § Security).
- Matrix: definir `MATRIX_ALLOWED_USERS` e `MATRIX_ALLOWED_ROOMS`; não autorizar ghosts de bridge; mídia só `mxc://`; `MATRIX_ALLOW_ROOM_MENTIONS=false`; diagnósticos redigem tokens/chaves; `API_SERVER_KEY` obrigatório em bind não-loopback no proxy mode (fonte: `MX` § Private Deployment Hardening; § Security; § Step 1: Configure the Host).

---

## 7. Lacunas e contradições
1. **Quick start vs multiplex-only**: `MPG` § Quick start manda `coder gateway install`/`start` por perfil ("three independent agents, each on its own process"), mas `MPG` § No new per-profile gateways diz que isso recusa com exit 78 sem `--force`. Seção "Start, stop, or restart all gateways at once", "Service files" e "Stale PID" também descrevem a topologia legada.
2. **`stop` de secundário servido**: `MPG` § Stopping one profile… diz que estaciona (park); `GI` § Process Management diz que "refuses with exit 78 (it has no gateway of its own)".
3. **Diagrama de sessão desatualizado**: `GSL` § State Transition Logic mostra "Policy says reset? (reason="idle"/"daily")", enquanto `GSL` § 6 e § Conversation lifetime dizem que idle/daily não existem mais.
4. **Formato da chave de sessão**: `GSL` § 4 usa `agent:main:…` fixo; `GI`/`MPG` usam `agent:{namespace}:…` com namespace por perfil.
5. **Timeout de drain**: chave e valor não documentados nestes arquivos (só o efeito `resume_pending`). Concorrência máxima de turnos simultâneos/fila global: não documentada.
6. **Porta do listener compartilhado**: exemplos usam `8644` (`POST http://host:8644/webhooks/<route>`) e `8642` (logs/status/migração) para o mesmo listener (`MPG` § 2 vs § Inbound-port platforms…). `api_server` default `8642` confirmado em `MX`.
7. **Precedência `SLACK_ALLOW_BOTS`**: `SL` § Thread & Reply Behavior diz que a env var vence; `SL` § Accepting messages from other bots diz "the config key wins when both are set".
8. **`DISCORD_ALLOW_ANY_ATTACHMENT`**: tabela de env (`DC`) descreve efeito ativo; `DC` § Receiving Arbitrary File Types diz que `discord.allow_any_attachment` é no-op (qualquer tipo sempre aceito).
9. **Matrix allowlist**: `MX` § Private Deployment Hardening/Security dizem que sem `MATRIX_ALLOWED_USERS` qualquer remetente pode disparar, contradizendo o default-deny de `GI` § Authorization e o padrão fail-closed de outras plataformas.
10. **Matrix E2EE flag**: troubleshooting (`MX` § Encryption errors) manda `MATRIX_ENCRYPTION=true`, enquanto o modo atual é `MATRIX_E2EE_MODE` (legado mantido). `MX` § Proxy Mode diz que o extra `matrix` é limitado a Linux; § Requirements diz que o `[matrix]` simples não traz crypto e só `python-olm` é Linux-only.
11. **Health endpoint**: não há endpoint de health/metrics dedicado documentado para o gateway nestes arquivos; `GET /health` aparece só como teste do API server em `MX`; status via `/api/status` (dashboard) e push OTLP.
12. **Token-conflict**: `MPG` § Token-conflict safety lista Telegram, Discord, Slack, WhatsApp, Signal; Matrix não é citado ali, mas aparece em § 3 como plataforma por credencial.
