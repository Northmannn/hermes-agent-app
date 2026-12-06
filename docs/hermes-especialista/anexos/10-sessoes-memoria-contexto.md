# 10 — Sessões, armazenamento, memória, contexto/compressão, personalidade e context files

Escopo: Hermes Agent (NousResearch/hermes-agent, commit a58c96e). Todas as fontes são relativas a `website/docs/`. Abreviações usadas nas citações:

- `UG/sessions` = `user-guide/sessions.md`
- `UG/ssr` = `user-guide/session-storage-recovery.md`
- `DG/ss` = `developer-guide/session-storage.md`
- `DG/sdr` = `developer-guide/state-db-recovery.md`
- `DG/ccc` = `developer-guide/context-compression-and-caching.md`
- `DG/micro` = `developer-guide/micro-compaction.md`
- `DG/pa` = `developer-guide/prompt-assembly.md`
- `F/memory` = `user-guide/features/memory.md`
- `F/mp` = `user-guide/features/memory-providers.md`
- `F/honcho` = `user-guide/features/honcho.md`
- `F/cf` = `user-guide/features/context-files.md`
- `F/cr` = `user-guide/features/context-references.md`
- `F/pers` = `user-guide/features/personality.md`
- `G/soul` = `guides/use-soul-with-hermes.md`
- `F/curator` = `user-guide/features/curator.md`

---

## 1. Modelo mental

### 1.1 Onde as sessões ficam

- Toda conversa (CLI, Telegram, WhatsApp, etc.) vira uma sessão gravada em SQLite: `~/.hermes/state.db` (metadados + histórico completo + FTS5). Guarda: ID, plataforma de origem, user ID, título único, modelo/config, snapshot do system prompt, mensagens (role, content, tool calls, tool results), tokens, `started_at`/`ended_at`, `parent_session_id`. (fonte: UG/sessions § How Sessions Work)
- O caminho real é `get_hermes_home() / "state.db"`: override de contexto → env `HERMES_HOME` → padrão `~/.hermes` (Linux/macOS) ou `%LOCALAPPDATA%/hermes` (Windows). Perfil nomeado = `~/.hermes/profiles/<name>/state.db`. `HOME` não é forma segura de escolher perfil; subprocessos que perdem `HERMES_HOME` caem no perfil default. (fonte: DG/ss § Hermes home and profile isolation; § Database Location)
- Arquivos ao lado: `state.db-wal` (write-ahead log) e `state.db-shm`; os três formam **uma imagem só**. (fonte: UG/ssr § Session storage recovery; DG/ss § Database Location)
- O **gateway do perfil é o único escritor canônico de sessões**: `hermes chat`, TUI, Desktop local, API server, ACP, cron, Bot Chat e Kanban são clientes que admitem input via `/api/ws`; workers gerenciados escrevem via RPC (`RuntimeSessionStore`), nunca abrindo o `state.db` direto. (fonte: DG/ss § Session Storage)
- Tabelas principais: `sessions`, `messages`, `session_model_usage`, `messages_fts`, `messages_fts_trigram`, `state_meta`, `gateway_routing`, `compression_locks`, `async_delegations`, `delivery_obligations`, `runtime_epoch`, `session_admissions`, `worker_executions`, `worker_receipts`, `schema_version`. Schema atual: versão **31**. (fonte: DG/ss § Architecture Overview; § Schema Version and Migrations)
- `runtime_epoch` é a "cerca" de dono: um bump indevido (outro processo com o flock `gateway.lock`) deixa o gateway rodando atrás da cerca e toda escrita falha com `stale_epoch` até reiniciar; `/reset` não recupera. (fonte: DG/ss § Architecture Overview)
- Roteamento do gateway: tabela `gateway_routing` em `state.db`. `~/.hermes/sessions/sessions.json` é só **espelho legado** (escrito se `gateway.write_sessions_json: true`, default). Snapshots `/save` ficam em `~/.hermes/sessions/saved/*.json`. Arquivos `*.jsonl` antigos em `~/.hermes/sessions/` não são mais lidos nem escritos. (fonte: UG/sessions § Storage Locations)
- Modo de journal: WAL (leitores concorrentes + um escritor). `database.journal_mode: delete` só vale para bancos criados pelo Hermes; um `state.db` já em WAL nunca é rebaixado ao abrir (loga um `ERROR` por processo). (fonte: UG/sessions § Convert the Store Between WAL and DELETE Journal Mode)
- Compaction in-place arquiva linhas antigas com `active=0, compacted=1` e insere o contexto retido com `active=1`; mensagens protegidas podem aparecer nas duas gerações — **não apagar como duplicatas**. Diagnosticar duplicação viva olhando `active=1` e o perfil do banco. (fonte: DG/ss § Desktop profile isolation and compaction generations)

### 1.2 IDs, chaves e linhagem

- ID: `YYYYMMDD_HHMMSS_<hex>`; CLI/TUI com sufixo de 6 hex, gateway com 8 hex. Resume aceita ID completo, prefixo único ou título. (fonte: UG/sessions § Conversation Recap on Resume)
- Chaves de sessão do gateway (determinísticas): `agent:main:telegram:dm:<chat_id>`, `agent:main:whatsapp:dm:<canonical_identifier>` (aliases LID/telefone colapsam quando há mapeamento), grupo `agent:main:<platform>:group:<chat_id>:<user_id>`, thread `agent:main:<platform>:group:<chat_id>:<thread_id>` (compartilhada; por usuário com `thread_sessions_per_user: true`), canal `agent:main:<platform>:channel:<chat_id>:<user_id>`. Sem ID de participante → uma sessão compartilhada da sala. Perfis nomeados usam `agent:<name>:…`. (fonte: UG/sessions § Gateway Sessions; § Repair State Crossed Between Profiles)
- `group_sessions_per_user: true` é o default (cada usuário do grupo tem transcrição própria); `false` = "cérebro da sala" compartilhado. (fonte: UG/sessions § Shared vs Isolated Group Sessions)
- Sources: `cli`, `oneshot`, `telegram`, `whatsapp`, `cron`, `kanban`, `tool`, `api-server`, `webhook`, etc. `oneshot`, `kanban` e `tool` ficam ocultos dos seletores. (fonte: UG/sessions § Session Sources)
- Linhagem: com `compression.in_place: true` (default) a compaction mantém **o mesmo session id** (sem cadeia `parent_session_id`, sem `#N`). Com `in_place: false` (legado) cada compaction cria nova sessão ligada por `parent_session_id` e títulos `"my project" → "my project #2"`. (fonte: DG/ccc § In-place compaction; UG/sessions § Auto-Lineage on Compression)
- Títulos: únicos, máx. 100 caracteres, sanitizados; auto-gerados (3–7 palavras) por modelo auxiliar após a 1ª troca, uma vez. (fonte: UG/sessions § Title Rules; § Auto-Generated Titles)

### 1.3 Continuidade de sessões no gateway

- Conversas do gateway **não resetam** por inatividade nem por dia; só `/new` ou `/reset`. Configurações legadas `session_reset` são ignoradas (startup e `hermes doctor` avisam se `session_reset.mode` for `idle`/`daily`/`both`); para reset por tempo: `hermes plugins install hermes-session-reset-policy`. (fonte: UG/sessions § Session continuity)
- Reiniciar máquina ou gateway **não** é fronteira: a mesma sessão continua. Após restart, o gateway escolhe a sessão com atividade mais recente e respeita fronteiras de `/new`. (fonte: UG/sessions § Session hygiene; § Continuity After Crashes and Restarts)
- `/new` só move a vista que o executou; outros viewers seguem na sessão original. (fonte: UG/sessions § Session continuity)
- Crash do gateway no meio de um turno → turno fica `unknown`, nunca é reexecutado, e bloqueia a sessão até ser descartado. (fonte: UG/sessions § Discard a Turn Lost in a Gateway Crash; DG/ss § Architecture Overview)

### 1.4 Montagem do system prompt (ordem dos slots)

Três camadas concatenadas `stable` → `context` → `volatile` (fonte: DG/pa § Cached system prompt layers):

1. **stable** — identidade (`SOUL.md` ou fallback), guidance de tools/modelo, coding brief; também `platform_hints` (override resolvido no build).
2. **context** — `system_message` do chamador, context files do projeto (`.hermes.md`/`AGENTS.md`/`CLAUDE.md`/`.cursorrules`), depois snapshot do workspace git, instruções de operador e platform hints.
3. **volatile** — skills index, snapshot de `MEMORY.md`, snapshot de `USER.md`, bloco do provider de memória externo, linha timestamp/sessão/modelo/provider, e por fim hints de ambiente (host / home / **cwd**).

- Camadas apenas no momento da chamada (não persistidas no prompt cacheado): `ephemeral_system_prompt`/`HERMES_EPHEMERAL_SYSTEM_PROMPT`, prefill, overlays de sessão do gateway, recall de Honcho/externo em turnos posteriores (injetado na mensagem do usuário), contexto de plugins `pre_llm_call`. (fonte: DG/pa § API-call-time-only layers; § Supported prompt customization surfaces)
- Troca de superfície (desktop ↔ TUI) e mudanças no `<available_skills>` viajam como nota one-shot na mensagem do usuário, preservando o prefixo; o índice converge na próxima reconstrução (compaction). (fonte: DG/pa § Cached system prompt layers)
- `skip_context_files` (ex.: subagentes) → `SOUL.md` não carrega; usa `DEFAULT_AGENT_IDENTITY`. (fonte: DG/pa § Cached system prompt layers)
- Uma sessão em andamento reenvia **os mesmos bytes** do system prompt construído no 1º turno; mudanças em `SOUL.md`, skills ou `AGENTS.md` **não** chegam a sessões já rodando, nem após restart do gateway (que restaura o prompt armazenado). Use `hermes sessions refresh-prompts`. (fonte: UG/sessions § Refresh Prompts After a Profile Update)

### 1.5 Memória embutida (MEMORY.md / USER.md)

| Arquivo | Uso | Limite |
|---|---|---|
| `MEMORY.md` | notas do agente (ambiente, convenções, lições) | 2.200 chars (~800 tokens) |
| `USER.md` | perfil do usuário (preferências, estilo) | 1.375 chars (~500 tokens) |

(fonte: F/memory § How It Works)

- Local: `~/.hermes/memories/` (perfil nomeado: `~/.hermes/profiles/<name>/memories/`). (fonte: F/memory § How It Works; § Troubleshooting)
- **Snapshot congelado**: carregado no início da sessão; escritas durante a sessão vão para disco imediatamente mas só aparecem no prompt na **próxima** sessão (ou numa reconstrução: compaction, `refresh-prompts`). Respostas da tool mostram o estado vivo. (fonte: F/memory § How Memory Appears in the System Prompt; DG/pa § Memory snapshots; UG/sessions § Refresh Prompts After a Profile Update)
- Render: cabeçalho com uso (`[67% — 1,474/2,200 chars]`), entradas separadas por `§`. (fonte: F/memory § How Memory Appears in the System Prompt)
- Tool `memory`: ações `add`, `patch` (substitui só o trecho `old_text` por `content`), `remove` (substring única). Não há `read` nem `replace` (`replace` agora retorna erro apontando para `patch`). Toda chamada exige `target` de topo: `"memory"` ou `"user"`. (fonte: F/memory § Memory Tool Actions; § Substring Matching)
- Sem auto-compactação: estourar o limite retorna erro; o agente deve liberar espaço em **um** batch `operations` (o limite é checado no resultado do batch). Duplicata exata é rejeitada com sucesso "no duplicate added". (fonte: F/memory § What Happens When Memory is Full; § Duplicate Prevention)
- Memória só "paga" nas **fronteiras de sessão**; em sessões de gateway que nunca terminam, o loop forget → recall → `session_search` quase não roda. Antes do reset, o agente salva memórias e skills da sessão que expira. (fonte: F/memory § Memory Needs Session Boundaries; UG/sessions § Session hygiene; § Automatic Cleanup)
- Background review pós-turno pode salvar memória/skills; roda por default no modelo principal. (fonte: F/memory § Background review notifications; § Running the review on a cheaper model)

### 1.6 Providers de memória externos

- Instalados do catálogo de plugins (`hermes plugins install <name>`): Honcho, Hindsight, Supermemory, Mem0, OpenViking, Holographic, ByteRover e RetainDB (Hermes Labs, **sem suporte**), e Memori (integração externa). (fonte: F/mp § Memory Providers; § Memori)
- **Apenas um** provider externo ativo por vez; a memória embutida fica sempre ativa ao lado (aditivo). Seleção: `memory.provider: <nome>` em `config.yaml` — **não** `plugins.enabled` (`hermes plugins enable hindsight` não ativa provider). (fonte: F/mp § Memory Providers; § Hindsight)
- Com provider ativo: injeta contexto no system prompt, faz prefetch antes de cada turno (background), sincroniza turnos após cada resposta, extrai memórias no fim da sessão (se suportado), espelha escritas da memória embutida, adiciona tools próprias. (fonte: F/mp § How It Works)
- Recall externo vem inteiro por default até o teto de 10× `hooks.output_spill.max_chars` (mín. 100.000 chars); `memory.prefetch_spill_enabled: true` troca recall grande por preview + caminho de arquivo. Configurações capturadas no registro do provider: reiniciar após mudar. (fonte: F/memory § External recall size)

### 1.7 Compressão de contexto

- Engine plugável: `context.engine: "compressor"` (default, sumarização com perda) ou nome de plugin (ex. `"lcm"`); plugins nunca se auto-ativam. (fonte: DG/ccc § Pluggable Context Engine)
- Duas camadas independentes: **gateway session hygiene** (pré-agente, fixo em **85%** da janela, só se `len(history) >= 4`) e **ContextCompressor** do agente (default **50%**, tokens reais da API). (fonte: DG/ccc § Dual Compression System)
- Gatilho: prompt tokens ≥ `threshold × context_length` do **modelo principal** (nunca do auxiliar), com piso de 0,75 abaixo de janelas de 512K e teto opcional `threshold_tokens`. Override por modelo via `model_thresholds`. (fonte: DG/ccc § Parameter Details; § Computed Values)
- Contabilidade de tokens via "usage anchor" (último prompt/completion reportado + estimativa só do que foi anexado depois), persistido na linha da sessão. Sem anchor, uma estimativa acima do threshold **espera uma requisição** por evidência do provider. Imagens: custo aprendido por `model@host` em `~/.hermes/cache/image_token_costs.json` (1.500 por default antes do 1º turno com visão). (fonte: DG/ccc § Token accounting)
- Algoritmo (4 fases): (1) poda resultados antigos de tools (>200 chars) fora do tail para `[Old tool output cleared to save context space]`; (2) fronteiras: head protegido (`protect_first_n` = 3, fixo), meio sumarizado, tail por orçamento de tokens (sem partir pares tool_call/tool_result); (3) resumo estruturado (Goal, Constraints & Preferences, Progress, Key Decisions, Relevant Files, Next Steps, Critical Context) via `call_llm(task="compression")`; (4) monta head + resumo + tail. Recompressões atualizam o resumo anterior. (fonte: DG/ccc § Compression Algorithm)
- Orçamento do resumo: `content_tokens × 0.20`, mín. 2.000, máx. `min(context_length × 0.05, 12,000)`. (fonte: DG/ccc § Phase 3)
- `tail_mode: lean` (default): tail = 2,5% da janela (piso 10K, teto 25K, nunca >20% da janela nem >metade do trigger); continuidade vai no resumo (log com identificadores, índice de âncoras por regex, **toda mensagem real do usuário citada verbatim**, ponteiro para `session_search`). Resultados antigos de tools viram stubs; os originais são arquivados byte a byte em `cache/pruned/`. (fonte: DG/ccc § Parameter Details; § Configuration)
- Skills carregadas e podadas recebem `[SKILL_PRUNED: …]`, listadas em `## Pruned Skills`, e o resumo termina com `## Skill Safety Rule`; skills pré-carregadas (`-s`, `skills.auto_load`) ficam no system prompt e nunca são compactadas. (fonte: DG/ccc § Loaded skills across a compaction)
- Micro-compaction (opt-in): após cada turno, absorve **uma** troca antiga num resumo corrente; mensagens do usuário nunca são compactadas. (fonte: DG/micro § What it does; § Your messages are never compacted)
- Codex: autoraise para 85% em gpt-5.4/5.5/5.6 e gpt-6 Astra na rota Codex OAuth (272K); app-server usa compaction nativa (`codex_app_server_auto`); compaction nativa da Responses API opt-in (`codex_responses_native`). (fonte: DG/ccc § Codex gpt-5.x / Astra threshold autoraise; § Codex app-server thread compaction; § Native Responses compaction)

### 1.8 Prompt caching

- Anthropic `cache_control`, estratégia `system_and_3` (system prompt + 3 últimas mensagens não-system), ~75% de economia de input. Ativo automaticamente para modelos Claude em API Anthropic nativa ou OpenRouter. `prompt_caching.cache_ttl: "auto"` (default) = `1h` para sessões no ritmo humano, `5m` para fontes de máquina (subagent, cron, oneshot, webhook, kanban, api, api_server, tool, batch, curator). (fonte: DG/ccc § Prompt Caching (Anthropic); § Enabling Prompt Caching)
- Após compressão, o cache da região comprimida é invalidado mas o do system prompt sobrevive; a janela rolante restabelece cache em 1–2 turnos. Troca de modelo (`/model`, fallback, rotação de credencial para outra conta) = zero cache hits no próximo request. (fonte: DG/ccc § Cache-Aware Design Patterns)
- Um "lifecycle" de cache por agente (sem chave de config) pode, na borda do TTL, **aquecer** (até `WARM_BUDGET`=3 keep-alives por mensagem do usuário), **compactar** (`trigger="cache_expiry"`) ou **descarregar** histórico frio. Status na CLI: `💾 Prompt caching: ENABLED (...)`. (fonte: DG/ccc § Enabling Prompt Caching)

### 1.9 Curator

- Manutenção em background **só de skills** (não de memória): conta views/usos/patches, move skills `active → stale → archived` e, opcionalmente, roda uma revisão LLM de consolidação. Nunca apaga automaticamente: o pior caso é arquivar em `~/.hermes/skills/.archive/`. (fonte: F/curator § Curator)
- Dispara por checagem de inatividade (não cron): no start da CLI, no housekeeping do gateway e no timer de manutenção do `hermes serve`, se `interval_hours` (7 dias) passou **e** o agente está ocioso há `min_idle_hours` (2 h). Primeira execução só semeia `last_run_at` e adia um intervalo inteiro. (fonte: F/curator § How it runs)
- Só gerencia skills marcadas "agent-created" em `~/.hermes/skills/.usage.json` (`created_by: agent`); skills criadas no foreground/`/learn` (`created_by: learn`), escritas à mão, bundled e do hub ficam fora (salvo `hermes curator adopt` ou `prune_builtins`). (fonte: F/curator § What "agent-created" means)

---

## 2. Procedimentos

### 2.1 Listar / buscar / retomar

```bash
hermes sessions                      # seletor interativo
hermes sessions list [--source telegram] [--limit 50] [--all] [--workspace my-project]
hermes -c | hermes --continue        # última sessão cli (ciente do terminal)
hermes -c "my project"               # por título (pega a mais recente da linhagem)
hermes -r <id|prefixo|título>        # ou --resume; --resume latest
hermes --resume latest --in ./my-project   # última sessão do workspace
hermes --resume <id> --no-restore-cwd
hermes sessions stats
```
(fonte: UG/sessions § CLI Session Resume; § List Sessions; § Session Statistics)
- `-c` por terminal usa breadcrumbs em `~/.hermes/terminal-sessions/` (expiram em 30 dias); desligar com `session.terminal_continue: false`. (fonte: UG/sessions § Per-Terminal Continue)
- Dentro do chat: `/title <nome>`, `/new [nome]`, `/reset`, `/resume <nome>`, `/compress`, `/handoff <platform>` (requer `/sethome` no destino; timeout 60 s sem gateway). (fonte: UG/sessions § Setting a Title Manually; § Cross-Platform Handoff)
- Tool do agente `session_search` (FTS5, sem LLM): discovery `query=`, scroll `session_id`+`around_message_id`, read `session_id`, browse sem args. (fonte: UG/sessions § Session Search Tool)

### 2.2 Exportar

```bash
hermes sessions export backup.jsonl [--source telegram] [--session-id <id>] [--redact]
hermes sessions export --format html|md|qmd --session-id <id> [--redact]
hermes sessions export --format md --older-than 90 --dry-run
hermes sessions export --format md --session-id <id> --delete-after-verified --yes
```
- `jsonl` (default) = backup de **todas** as linhas (inclusive arquivadas/rebobinadas); `md`/`qmd` vão para `~/.hermes/session-exports` + `manifest.jsonl` (SHA-256); `trace` é redigido por default. Bulk md/qmd exige filtro. (fonte: UG/sessions § Export Sessions; § Markdown / QMD; § Traces)

### 2.3 Apagar, arquivar, fixar, podar, otimizar

```bash
hermes sessions delete <id> [--yes]
hermes sessions rename <id> "novo título"
hermes sessions pin <id...> | unpin <id> | pinned [--json]
hermes sessions archive --title "dry run" --dry-run   # exige filtro; --include-open p/ sessões abertas
hermes sessions prune                                  # ended, inativas há 90 dias
hermes sessions prune --older-than 30 --yes
hermes sessions prune --source cron --older-than 60 --dry-run [--include-archived]
hermes sessions optimize                               # merge FTS5 + VACUUM, não destrutivo
hermes sessions optimize-storage
hermes sessions discard <id> [--admission <id>] --yes  # turno perdido em crash
```
(fonte: UG/sessions § Delete a Session; § Pin a Session; § Prune Old Sessions; § Bulk-Archive Sessions; § Discard a Turn Lost in a Gateway Crash; UG/ssr § Maintenance commands refuse while someone is writing)
- Auto-prune: responder `/autoprune on|off|later` ou setar `sessions.auto_prune`. (fonte: UG/sessions § Automatic Cleanup)

### 2.4 Atualizar prompts após mudar SOUL/skills/AGENTS.md

```bash
hermes sessions refresh-prompts                 # todas as sessões do perfil ativo (-p <perfil>)
hermes sessions refresh-prompts --session SESSION_ID
```
Grava pedido em `state.db`; no próximo turno de cada sessão o prompt é reconstruído (inclui memória/`USER.md` mais recentes); custa um cache miss; não exige restart; tools não mudam. (fonte: UG/sessions § Refresh Prompts After a Profile Update)

### 2.5 Reparos de sessão/roteamento/perfis

```bash
hermes sessions repair-routing [--apply] [--max-gap-seconds 300]   # gateway parado antes de --apply
hermes sessions repair-prompts [--apply] [--json]; depois: hermes gateway restart
hermes sessions repair-profiles [--apply] [--json] [--legacy-main rekey|move]
hermes sessions set-journal-mode delete|wal [--db <store>] [--force]   # tudo parado
```
(fonte: UG/sessions § Repair Stranded Gateway Sessions; § Repair Degraded Stored Prompts; § Repair State Crossed Between Profiles; § Convert the Store Between WAL and DELETE Journal Mode). Backup antes: ver contradição em §7 item 11.

### 2.6 Recuperar `state.db` (log WAL retido / corrupção)

**Mensagem "another Hermes process still holds an old copy of the session database's write-ahead log…"** (fonte: UG/ssr § The fix in three steps):
1. Parar **todos** os processos do perfil: `hermes gateway stop` (`-p <profile>`), sair do Desktop, `hermes dashboard --stop`, serviços próprios, cron.
2. `hermes doctor` até não listar mais holders (`PID N (command)`).
3. Subir um processo primeiro (gateway ou Desktop) e reenviar a mensagem.

**Se persistir / suspeita de arquivo danificado** (fonte: UG/ssr § When the three steps do not work; DG/sdr § Live behavior when the file itself is corrupt):
```bash
hermes gateway stop
HERMES_HOME="$HOME/.hermes" hermes sessions recover --source "$HOME/.hermes/state.db" --inspect-only
HERMES_HOME="$HOME/.hermes" hermes sessions recover --source "$HOME/.hermes/state.db" --output "$HOME/recovered-state.db"
# ou restaurar o snapshot mais novo de state-snapshots/ (tudo parado)
```
**Reparo explícito (FTS/estrutura)** (fonte: DG/sdr § Explicit repair):
```bash
hermes gateway stop
HERMES_HOME="$HOME/.hermes" hermes sessions repair --check-only
HERMES_HOME="$HOME/.hermes" hermes sessions repair
sqlite3 "$HOME/.hermes/state.db" "SELECT key, value FROM state_meta WHERE key = 'fts_stale';"   # deve voltar vazio
sqlite3 "$HOME/.hermes/state.db" "SELECT type, name FROM sqlite_master WHERE name IN ('messages_fts_insert','messages_fts_update','messages_fts_delete') ORDER BY name;"
sqlite3 "$HOME/.hermes/state.db" "SELECT 'sessions', COUNT(*) FROM sessions UNION ALL SELECT 'messages', COUNT(*) FROM messages;"   # contagens não podem cair
```
`sessions repair` cria backup SQLite por default. `hermes sessions recover` não copia as 4 tabelas de ledger de runtime; `hermes backup` restaura o ledger completo. (fonte: DG/sdr § Explicit repair; DG/ss § Architecture Overview)
- CLI sem sessões em `hermes sessions list` → `hermes sessions repair` e observar `⚠ Session store unavailable` no start. (fonte: UG/sessions § Storage Locations)

### 2.7 Configurar memória embutida

```yaml
memory:
  memory_enabled: true
  user_profile_enabled: true
  memory_char_limit: 2200
  user_char_limit: 1375
  write_approval: false
  prefetch_spill_enabled: false
```
Aprovação: `/memory pending`, `/memory approve <id|all>`, `/memory reject <id|all>`, `/memory approval on|off`. Verificar escrita: `cat ~/.hermes/memories/MEMORY.md` / `USER.md`. Timeline/poda: `hermes journey list|delete <node> [-y]|edit <node>`. (fonte: F/memory § Configuration; § Controlling memory writes; § Troubleshooting; § Learning Journey)

### 2.8 Ativar provider externo

```bash
hermes plugins install <honcho|hindsight|mem0|supermemory|openviking|holographic|byterover|retaindb>
hermes memory setup            # picker; ou: hermes config set memory.provider <nome>
hermes memory status
hermes memory off
hermes plugins list
```
Segredos em `~/.hermes/.env` (ex.: `MEM0_API_KEY`, `HINDSIGHT_API_KEY`, `SUPERMEMORY_API_KEY`, `RETAINDB_API_KEY`, `OPENVIKING_ENDPOINT`); comportamento em arquivos por perfil (`$HERMES_HOME/mem0.json`, `$HERMES_HOME/hindsight/config.json`, `$HERMES_HOME/supermemory.json`, `plugins.hermes-memory-store` no `config.yaml` para Holographic). Hindsight **ignora** `memory.hindsight.*` no `config.yaml`. `MEM0_TELEMETRY=false` desliga telemetria PostHog do SDK mem0. Com `security.allow_lazy_installs: false` nada é instalado no start do agente (é impresso o comando). (fonte: F/mp § Quick Start; § Mem0; § Hindsight; § Supermemory; § Holographic; § OpenViking)

### 2.9 Honcho especificamente

```bash
hermes plugins install honcho
hermes memory setup            # ou: hermes memory setup honcho (funciona antes da ativação)
# manual: memory.provider: honcho  +  echo 'HONCHO_API_KEY=***' >> ~/.hermes/.env
hermes honcho status|strategy|peer|mode|tokens|identity|sync|peers|sessions|map|enable|disable|migrate
hermes profile create coder --clone   # cria host block hermes_coder
hermes honcho sync                    # backfill de perfis existentes
```
Config: `$HERMES_HOME/honcho.json` > `~/.hermes/honcho.json` > `~/.honcho/config.json`. Self-hosted: `baseUrl` + JWT assinado com `AUTH_JWT_SECRET` (guardado em `hosts.<host>.apiKey`), vazio se `AUTH_USE_AUTH=false`. Headless: escolher **device** no método de auth. O subcomando `hermes honcho` só existe com `memory.provider: honcho`. (fonte: F/honcho § Setup; § CLI Commands; § Self-Hosted Honcho with Authentication; F/mp § Honcho)

### 2.10 Ajustar compressão

```yaml
compression:
  enabled: true
  threshold: 0.50
  threshold_tokens: null
  model_thresholds: { "glm-5.2": 0.40, "openai-codex:astra": 0.85 }
  target_ratio: 0.20
  tail_mode: lean
  protect_last_n: 20
  min_tail_user_messages: 1
  in_place: true
  prepare_ahead: false
  micro_compact: false
auxiliary:
  compression: { model: null, provider: auto, base_url: null }
```
`hermes config set compression.codex_gpt55_autoraise false`; `hermes config set compression.codex_gpt55_autoraise_notice false`. Manual: `/compress` (força, limpa cooldown). Relatório de micro-compaction: `python scripts/micro_compaction_report.py [--per-session] [LOGFILE ...]` (default `$HERMES_HOME/logs/agent.log`). (fonte: DG/ccc § Configuration; § Codex gpt-5.x / Astra threshold autoraise; DG/micro § Configuration; § Measuring it)

### 2.11 SOUL.md, personalidade, context files

- Editar `~/.hermes/SOUL.md` (ou `$HERMES_HOME/SOUL.md`); é semeado automaticamente e nunca sobrescrito. Depois: "restart Hermes or start a new session" (G/soul) — para sessões já abertas use `hermes sessions refresh-prompts` (UG/sessions). (fonte: G/soul § How to edit it; F/pers § How SOUL.md works now)
- `/personality [nome]`, `/personality none|default|neutral` (limpa `display.personality`). Custom em `agent.personalities` (ou `personalities:` de topo; `agent.personalities` vence). `agent.system_prompt` só vale sem personalidade selecionada. (fonte: F/pers § Custom personalities in config; § Resetting to the default)
- `platform_hints.<platform>.append|replace` (string pura = append). (fonte: DG/pa § Customizing platform hints)
- Context files: colocar `.hermes.md`/`HERMES.md`, `AGENTS.md` (ou `AGENTS.override.md` pessoal), `CLAUDE.md` ou `.cursorrules` no projeto. Inspecionar com `/context`. Referências inline na CLI: `@file:path[:10-25]`, `@folder:`, `@diff`, `@staged`, `@git:N`, `@url:`. (fonte: F/cf § Supported Context Files; F/cr § Supported References)

### 2.12 Curator

```bash
hermes curator status | run [--dry-run|--consolidate|--background] | pause | resume
hermes curator pin|unpin|lock|unlock|restore|archive <skill> ; hermes curator list-archived
hermes curator backup [--reason ...] | rollback [--list|--id <ts>|-y|<entry-id>] | ledger
hermes curator purge [--days N] [--dry-run] ; hermes curator adopt <name...>|--all-unmanaged
```
Também como `/curator` dentro de sessões. Modelo do review: `hermes model` → "Auxiliary models" → Curator, ou `auxiliary.curator`. (fonte: F/curator § CLI; § Running the review on a cheaper aux model)

---

## 3. Parâmetros

### 3.1 Sessões / armazenamento / retenção

| Chave | Default | Valores | Efeito |
|---|---|---|---|
| `sessions.auto_prune` | `false` | bool | `true` apaga sessões **ended** inativas além de `retention_days` no start de CLI/gateway/cron |
| `sessions.retention_days` | `90` | inteiro ≥0 | Janela de retenção; negativo/ausente → sweep pulado com warning |
| `sessions.vacuum_after_prune` | `true` (exemplo) | bool | VACUUM após prune |
| `sessions.min_vacuum_interval_days` | `30` | dias | VACUUM só se passou esse tempo **e** >25% de páginas livres |
| `sessions.min_interval_hours` | `24` | horas | Frequência máx. do sweep (timestamp em `state.db`, compartilhado no mesmo `HERMES_HOME`) |
| `sessions.orphan_end_grace_s` | `300` | s; `0` nunca | Encerra sessões locais sem viewer (`ws_orphan_reap`) |
| `sessions.max_resume_messages` | `20000` | `0` desliga | Limite de mensagens carregadas no resume (erro `4130`) |
| `sessions.max_export_messages` | `20000` | `0` desliga | Limite por sessão no backup JSON/JSONL e `/save json` (erro `4131`) |
| `sessions.auto_archive` | não documentado | — | Sweep de arquivamento por ociosidade (pinned isento) |
| `session.terminal_continue` | `true` (implícito) | bool | `-c` por terminal |
| `display.resume_display` | `full` | `full`, `minimal` | Recap no resume |
| `group_sessions_per_user` | `true` | bool | Sessão por usuário em grupos |
| `thread_sessions_per_user` | `false` (implícito) | bool | Sessão por usuário em threads |
| `gateway.write_sessions_json` | `true` | bool | Espelho legado `sessions.json` |
| `gateway.session_store_max_age_days` | `90` | `0` desliga | Remove entradas de roteamento ociosas (transcrições ficam) |
| `database.journal_mode` | WAL | `wal`, `delete` | Só para bancos novos; converter com `set-journal-mode` |
| `dashboard.ws_orphan_reap_grace_s` / `dashboard.startup_orphan_sweep` | legado | `0` / `false` | Desligam reaping quando `orphan_end_grace_s` não está setado |

(fonte: UG/sessions § Automatic Cleanup; § Oversized-Transcript Guards; § Per-Terminal Continue; § Conversation Recap on Resume; § Shared vs Isolated Group Sessions; § Gateway Sessions; § Storage Locations; § Convert the Store Between WAL and DELETE Journal Mode)

Constantes de contenção (não configuráveis): timeout SQLite 1 s; retry com jitter (20–150 ms nos primeiros 2 s, depois 250 ms–1 s); paciência 20 s (escritas comuns), 60 s (transcrição), 0,5 s (atividade); `BEGIN IMMEDIATE`; checkpoint WAL PASSIVE a cada 50 escritas; leitura read-only espera 5 s. (fonte: DG/ss § Write Contention Handling)

### 3.2 Memória

| Chave | Default | Valores | Efeito |
|---|---|---|---|
| `memory.memory_enabled` | `true` | bool | `false` só: tool fica só com target `user` |
| `memory.user_profile_enabled` | `true` | bool | ambos `false` → tool `memory` e guidance somem |
| `memory.memory_char_limit` | `2200` | chars | Limite de `MEMORY.md` |
| `memory.user_char_limit` | `1375` | chars | Limite de `USER.md` |
| `memory.write_approval` | `false` | bool | `true`: prompt inline na CLI; staging (`/memory pending`) no resto e no background review |
| `memory.prefetch_spill_enabled` | `false` | bool | Recall externo grande → preview + arquivo |
| `memory.provider` | (nenhum) | `honcho`, `hindsight`, `supermemory`, `mem0`, `openviking`, `holographic`, `byterover`, `retaindb`, `memori` | Seleciona **o** provider externo |
| `memory.nudge_interval` | não documentado | — | Frequência de review (citado) |
| `agent.disabled_toolsets: [memory]` | — | lista | Remove memória embutida **e** tools do provider externo |
| `display.memory_notifications` | `on` | `off`, `on`, `verbose` | Só a notificação no chat do gateway; por plataforma `display.platforms.<platform>.memory_notifications` |
| `auxiliary.background_review.provider/model` | `auto` | — | Modelo do review (diferente → digest, ~3–5× mais barato; `reasoning_effort` só vale nesse caso) |
| `auxiliary.background_review.enabled` | `true` | bool | `false` desliga forks automáticos (`/refine` segue) |
| `auxiliary.background_review.max_input_tokens` | 75% da janela, máx. 600.000 (fallback 120.000) | int; `<= 0` ilimitado | Teto de input do review |
| `auxiliary.background_review.defer` / `defer_max_age_s` | `auto` / `1800` | `auto`, `never` / s | Em llama-server local gerenciado, adia review até ociosidade |
| `auxiliary.background_review.extra_tools` | `[]` | lista | Tools extras liberadas ao review |
| `skills.write_approval` | `false` | bool | Staging de escritas de skills (`/skills pending|diff|approve|reject`) |

(fonte: F/memory § Configuration; § Controlling memory writes; § Background review notifications; § Running the review on a cheaper model; § Same-model review reasoning; § Disabling automatic reviews; § Capping review cost; § Local models; § Controlling skill writes; F/mp § Quick Start)

Honcho (`honcho.json`, por host block):

| Chave | Default | Efeito |
|---|---|---|
| `recallMode` | `hybrid` | `hybrid` (inject + tools), `context`, `tools` |
| `contextTokens` | `null` | Teto de tokens injetados por turno |
| `contextCadence` / `dialecticCadence` / `dialecticDepth` | `1` / `2` / `1` (1–3) | Frequência de `context()`, de `peer.chat()` e passes por invocação |
| `dialecticReasoningLevel` / `reasoningLevelCap` | `low` / `high` | Nível base / teto do heurístico (`reasoningHeuristic: false` fixa) |
| `dialecticMaxChars` / `dialecticMaxInputChars` / `messageMaxChars` | `600` / `10000` / `25000` | Limites de chars |
| `writeFrequency` | `async` | `async`, `turn`, `session`, inteiro N |
| `saveMessages` | `true` | Persistir mensagens na API Honcho |
| `sessionStrategy` | `per-directory` | `per-directory`, `per-repo`, `per-session`, `global` (gateway mantém chave por chat) |
| `observationMode` | `directional` | `directional`, `unified`, ou bloco `observation` |
| `initOnSessionStart` | `false` | Só `tools`: cria sessão síncrona no start |
| `timeout` | `null` | s por chamada SDK (`requestTimeout`, `HONCHO_TIMEOUT`) |
| `pinUserPeer` / `userPeerAliases` / `runtimePeerPrefix` | `false` / `{}` / `""` | Identidade no gateway (ordem: pin → alias → prefixo+id → id → `peerName`) |

(fonte: F/honcho § Full Config Reference; § Query-Adaptive Reasoning Level; F/mp § Honcho)

### 3.3 Compressão / contexto / cache

| Chave | Default | Valores | Efeito |
|---|---|---|---|
| `compression.enabled` | `true` | bool | Liga compressão |
| `compression.threshold` | `0.50` | 0.0–1.0 | Gatilho; piso 0,75 abaixo de 512K |
| `compression.threshold_tokens` | `null` | int | Teto absoluto do gatilho (menor dos dois) |
| `compression.model_thresholds` | `{}` | mapa substring→ratio; `"<provider>:<sub>"` | Override por modelo (maior chave vence) |
| `compression.target_ratio` | `0.20` | 0.10–0.80 | Orçamento do tail (só `legacy`) |
| `compression.tail_mode` | `lean` | `lean`, `legacy` | Política de tail |
| `compression.protect_last_n` | `20` | ≥1 | Mínimo de mensagens recentes (piso efetivo 8) |
| `compression.min_tail_user_messages` | `1` | ≥1 | Mensagens reais do usuário garantidas no tail |
| `compression.idle_compact_after_seconds` | `0` | ≥0 | Compacta ao retomar após ociosidade; por canal `channel_overrides.<id>.idle_compact_after_seconds` |
| `compression.in_place` | `true` | bool | Mesmo session id |
| `compression.prepare_ahead` | `false` | bool | Pré-gera resumo a 12% do gatilho |
| `compression.context_timeout_seconds` | não documentado | s | Piso do cooldown de falha |
| `compression.abort_on_summary_failure` | `false` | bool | `true`: aborta em falha de resumo em vez de fallback determinístico |
| `compression.proactive_prune_min_reclaim_tokens` | `4096` | tokens | Mínimo a recuperar na poda proativa |
| `compression.micro_compact` | `false` | bool | Micro-compaction |
| `compression.micro_compact_every_n_turns` | `1` | ≥1 (clamp) | Cadência |
| `compression.micro_compact_defrag_threshold_tokens` | `2000` | tokens | Defrag do resumo corrente |
| `compression.codex_gpt55_autoraise` / `_notice` | `true` / `true` | bool | 85% na rota Codex OAuth |
| `compression.codex_app_server_auto` / `codex_responses_native` / `codex_responses_compact_threshold` | `native` / `false` / `null` | ver DG/ccc | Compaction nativa Codex/Responses |
| `auxiliary.compression.model/provider/base_url` | `null`/`auto`/`null` | — | Modelo de resumo |
| `context.engine` | `compressor` | nome de plugin | Engine de contexto |
| `prompt_caching.cache_ttl` | `auto` | `auto`, `5m`, `1h` | TTL do cache |
| `context_file_max_chars` | dinâmico (piso 20.000, teto 500.000) | int | Cap por context file / SOUL.md |
| `context_file_read_timeout` | `5` s | s | Arquivo lento é pulado |
| `hooks.output_spill.*` | não detalhado aqui | — | Base do spill de recall |

(fonte: DG/ccc § Configuration; § Parameter Details; § Failure cooldown and provider-proven overflow; § Enabling Prompt Caching; DG/micro § Configuration; § Prompt caching — the cost you are opting into; F/cf § Size Limits)

Constantes: resumo `content_tokens × 0.20` (2.000–`min(ctx×0.05, 12000)`); hygiene 85%; cooldown de falha 60 s → 300 s → 900 s (falhas de JSON/stream/vazio: 30 s fixo); `@file` soft limit 25% / hard limit 50% do contexto; `@folder` 200 entradas; `@git` máx. 10; subdiretórios: 32.000 chars por arquivo, até 5 ancestrais. (fonte: DG/ccc § Phase 3; § Failure cooldown; F/cr § Size Limits; F/cf § During the session)

### 3.4 Curator

| Chave | Default | Efeito |
|---|---|---|
| `curator.enabled` | `true` | Liga o curator |
| `curator.interval_hours` | `168` | Intervalo mínimo entre execuções |
| `curator.min_idle_hours` | `2` | Ociosidade exigida |
| `curator.stale_after_days` | `14` | Sem uso → `stale` |
| `curator.archive_after_days` | `30` | Sem uso → `.archive/` |
| `curator.consolidate` | `false` | Passe LLM (50–100 chamadas) |
| `curator.prune_builtins` | `false` | Arquiva skills bundled não usadas |
| `curator.backup.enabled` / `curator.backup.keep` | `true` / `2` | Snapshots tar.gz antes de consolidação |
| `curator.archive_ttl_days` | `0` (nunca) | TTL para `hermes curator purge` (só explícito) |
| `auxiliary.curator.provider/model/timeout` | `auto` / — / ex. `600` | Modelo do review (legado `curator.auxiliary.*` deprecado) |
| `skills.ledger` | ligado | `false` desliga o ledger |
| `skills.ledger_max_bytes` | `5242880` | `0` = append-only para sempre |

(fonte: F/curator § Configuration; § Backups and rollback; § Archive TTL purge; § Audit ledger and single-edit rollback)

---

## 4. Armadilhas e avisos

**Coisas que fazem o agente "esquecer"**
- Modelo diz "salvei" sem chamar a tool `memory` — comum em modelos locais pequenos (<~30B) ou com tool-calling fraco. (fonte: F/memory § Troubleshooting)
- `write_approval: true` deixa escritas em staging; perfil diferente (`-p work` lê `~/.hermes/profiles/work/memories/`); memória desabilitada; snapshot congelado (fato salvo só aparece na próxima sessão). `.env` não é memória. (fonte: F/memory § Troubleshooting)
- Sessão de gateway eterna: memória nunca é relida; use `/new` em fronteiras naturais. (fonte: F/memory § Memory Needs Session Boundaries)
- Resumo com modelo auxiliar de janela **menor** que a do principal → erro de contexto, `_generate_summary()` retorna `None` e o meio é descartado **sem resumo** ("causa mais comum de compaction degradada"). (fonte: DG/ccc § Phase 3 — warning)
- `@file` grande é resumido (não preservado verbatim) na compressão. Micro-compaction torna detalhes "de segunda mão" mais cedo. (fonte: F/cr § Interaction with Context Compression; DG/micro § Micro-compaction)
- Duas instâncias apontando para o mesmo `HERMES_HOME` compõem entradas de memória uma da outra; use perfis separados ou provider externo para memória compartilhada. (fonte: F/memory § How It Works — caution)
- Un-pin no Honcho (`pinUserPeer` true→false) órfã a memória acumulada sob `peerName`. (fonte: F/honcho § Gateway Identity Mapping)

**Quebra de cache**
- Qualquer diferença de config ao retomar sessão ociosa (toolsets, MCP, `terminal`, `max_turns`, etc.) inicia novo prefixo; mudar `terminal.*` também reseta `cd`. (fonte: UG/sessions § Resume Restores the Working Directory)
- `/model`, fallback, rotação de credencial para outra conta → zero cache hits. (fonte: DG/ccc § Cache-Aware Design Patterns)
- `refresh-prompts` custa um miss por sessão; compressão invalida região comprimida (system sobrevive). (fonte: UG/sessions § Refresh Prompts; DG/ccc § Cache-Aware Design Patterns)
- Micro-compaction quebra o prefixo **a cada passe** (mitigar com `micro_compact_every_n_turns`); primeira passada costuma **custar** ~400 tokens de scaffolding. (fonte: DG/micro § Prompt caching; § Reading the numbers honestly)
- No Nous Portal, requisição 1h sobre entrada 5m quente reescreve todo o prompt a 2×. (fonte: DG/ccc § Enabling Prompt Caching)

**Compressão com modelos locais de contexto pequeno**
- Piso de 0,75 do threshold abaixo de 512K; tail lean limitado a 20% da janela (o piso de 10K seria 61% de 16K). (fonte: DG/ccc § Parameter Details; § Auxiliary feasibility and tail retention)
- Micro-compaction: modelo de compressão de raciocínio é má escolha; ~31 s por passe num 7B local; preferir instruct pequeno e rápido. (fonte: DG/micro § Choosing a compression model)
- `max_input_tokens` do review deriva da janela (65.536 → 49.152). (fonte: F/memory § Capping review cost)
- `prepare_ahead` não ajuda cadeias `-q --resume` nem cron/one-shot. (fonte: DG/ccc § Prepared compaction)

**Memória cheia / múltiplos providers**
- Sem auto-compactação; `patch` que aumenta a entrada também estoura. Consolidar acima de 80%. (fonte: F/memory § How It Works — info; § What Happens When Memory is Full)
- Só **um** provider externo; `plugins.enabled` não ativa provider; Hindsight ignora `memory.hindsight.*`; Mem0: não combinar `mode: oss` com `host`. (fonte: F/mp § Memory Providers; § Hindsight; § Mem0)
- Honcho `initOnSessionStart: true` com servidor fora do ar trava o start (Desktop: `request timed out: session.resume`). (fonte: F/honcho § Configuration Options)
- OpenViking autostart herda todo o ambiente do Hermes (tokens de bot/gateway). (fonte: F/mp § OpenViking)

**Locking / corrupção**
- Nunca apagar `state.db-wal`/`-shm`; nunca copiar `state.db` sozinho; não rodar `hermes doctor --fix` com processos de pé; não pedir ao agente para consertar. (fonte: UG/ssr § Do not)
- `optimize`, `optimize-storage`, `prune` recusam com outro processo segurando o banco (`--force` só se os listados estiverem ociosos). Com gateway rodando, `prune` delega ao gateway. (fonte: UG/ssr § Maintenance commands refuse while someone is writing)
- Varredura de holders é local: não enxerga processo em outro container/VM no mesmo volume; WAL é recusado em virtiofs/9p (corrompe silenciosamente). (fonte: UG/sessions § Convert the Store Between WAL and DELETE Journal Mode)
- Em Python 3.11, o SQLite pode fazer checkpoint no close de um handle em quarentena: copiar os três arquivos juntos antes de reiniciar. (fonte: DG/sdr § Live behavior when the file itself is corrupt)
- `state.db.corrupt.<timestamp>.bak` e `*.malformed-backup` **não** devem ser restaurados. (fonte: UG/ssr § Files you may find beside state.db)

**Retenção que apaga dados**
- `sessions.auto_prune: true` apaga ended sessions além de `retention_days`; qualquer filtro em `hermes sessions prune` remove o default de 90 dias (ex.: `--source cron` pega **todas** as idades). Apagar sessão pai remove subagentes. Pinned não é podada. (fonte: UG/sessions § Prune Old Sessions; § Markdown / QMD)
- Sweep fecha sessões abertas de `cli`, `cron`, `kanban`, `acp`, `api_server`, `subagent`, `tool`, `recovered` (`startup_orphan_reap`) e apaga linhas vazias/sem título de fontes fire-driven ociosas ≥24 h. (fonte: UG/sessions § Automatic Cleanup)
- Sem poda, `state.db` cresce sem limite (multi-GB em semanas relatado; 384 MB/~1000 sessões já deixam FTS5 e `/resume` lentos). (fonte: UG/sessions § Automatic Cleanup; § Manual Cleanup)
- Deletar sessão aberta num chat: o próximo save a recria. (fonte: UG/sessions § Delete a Session)
- `hermes curator purge` apaga arquivos de skills arquivadas (com ledger antes). (fonte: F/curator § Archive TTL purge)

---

## 5. Diagnóstico

| Sintoma | Causa provável | Correção | Verificação |
|---|---|---|---|
| Agente esquece fato "salvo" | Tool não chamada; staging; perfil errado; memória desativada; snapshot congelado | Pedir explicitamente uso da tool `memory`; `/memory approve all`; conferir `-p`; habilitar; `/new` | `cat ~/.hermes/memories/MEMORY.md`; `hermes profile list` (fonte: F/memory § Troubleshooting) |
| Edição de SOUL/AGENTS/skill não tem efeito | Prompt armazenado reusado byte a byte | `hermes sessions refresh-prompts` | Turno seguinte reconstrói (fonte: UG/sessions § Refresh Prompts) |
| Memória rejeita escrita | Limite de chars; substring ambígua; target ausente; conteúdo bloqueado por scan | Batch `operations` removendo/encurtando; `old_text` mais específico; `target` de topo | Campo `usage` / `closest_entries` no erro (fonte: F/memory § What Happens When Memory is Full; § Security Scanning) |
| Erro de overflow de contexto | Provider rejeita por tamanho | Recuperação ignora cooldown uma vez (`max_compression_attempts`); `/compress`; baixar `threshold`/`threshold_tokens` | Log `context compression attempt telemetry` com `trigger_source: overflow` (fonte: DG/ccc § Failure cooldown; § Attempt telemetry) |
| Compressão "não faz nada" / loop | Cooldown armado (`blocked:cooldown`), `blocked:ineffective`, overload do provider do resumo, tail ≥ trigger | `/compress` (force); trocar `auxiliary.compression`; revisar `threshold_tokens` vs tail | `commit_status`/`failure_class` na telemetria; após 3 overloads → `summary_overload_degraded` (fonte: DG/ccc § Failure cooldown; § Attempt telemetry; § Auxiliary feasibility) |
| Resumos ruins/perda de contexto | Modelo de resumo com janela menor | Usar aux com janela ≥ principal | Warning de context-length no log (fonte: DG/ccc § Phase 3) |
| `database is locked` / turno termina `session_persistence_failed:locked` | Outro processo segurando lock de escrita | Identificar e parar | `~/.hermes/logs/errors.log`: `PID … holds WAL write lock on state.db-shm` (Linux, `/proc/locks`) (fonte: DG/ss § Write Contention Handling) |
| "another Hermes process still holds an old copy… write-ahead log" | Store reescrito sob escritor vivo | 3 passos (parar tudo → `hermes doctor` → subir um) | `hermes doctor` sem holders (fonte: UG/ssr § The fix in three steps) |
| `database disk image is malformed` / `file is not a database` | Corrupção estrutural → handle em quarentena (`StoreQuarantined`) | Parar gateway; `sessions recover --inspect-only` → `--output`; ou snapshot | Pendências vão para `sessions/<id>.jsonl` e `pending_messages/` (fonte: DG/sdr § Live behavior when the file itself is corrupt) |
| Busca lenta/estranha, `fts_stale` | FTS corrompido (escritas seguem, busca via `LIKE`) | `hermes sessions repair` | Queries de verificação do §2.6 (fonte: DG/sdr § Live behavior when FTS is corrupt; § Explicit repair) |
| Sessão não retoma | Turno `unknown` pós-crash; limite `max_resume_messages` (erro `4130`); título "latest" | `/discard <admission_id>` ou `hermes sessions discard <id> --yes` (script `-q` sai com código 3); subir limite; `-c latest` | (fonte: UG/sessions § Discard a Turn Lost; § Oversized-Transcript Guards; § Resume Specific Session) |
| Chat "volta no tempo" após restart | Linha sem identidade de roteamento | `hermes sessions repair-routing` → `--apply` com gateway parado | Relatório de evidência (lineage/contiguity) (fonte: UG/sessions § Repair Stranded Gateway Sessions) |
| CLI sessions não aparecem | `sessions.json` não é a lista; ou `state.db` não recebeu | `hermes sessions list --all`; `hermes sessions repair` | `⚠ Session store unavailable` no start (fonte: UG/sessions § Storage Locations) |
| Prompt degradado (falta guidance `skill_manage`) | Bug #122822 | `hermes sessions repair-prompts --apply` + `hermes gateway restart` | Warning esperado `Stored system prompt ... is null; rebuilding from scratch` (fonte: UG/sessions § Repair Degraded Stored Prompts) |
| Escritas falham `stale_epoch` | Bump de `runtime_epoch` | Reiniciar o gateway | — (fonte: DG/ss § Architecture Overview) |
| `journal_mode: delete` não aplica | Banco já em WAL | `hermes sessions set-journal-mode delete` com tudo parado | `ERROR` some; cabeçalho verificado (fonte: UG/sessions § Convert the Store…) |
| Curator "Model: (not resolved)" | Nenhuma skill agent-created | Normal; `hermes curator adopt` se desejar | `hermes curator status` (fonte: F/curator § Per-run reports) |

---

## 6. Segurança

- **Em disco, em texto claro:** `state.db` guarda transcrições completas, tool calls/resultados, raciocínio (`reasoning`, `reasoning_content`, `reasoning_details` sempre mantidos), snapshot do system prompt; compaction **não é delete de privacidade** (linhas antigas ficam com `active=0`). Backups JSONL e `/save json` contêm tudo que a sessão já teve, inclusive rebobinado/arquivado. Para compartilhar, use `--format md|html --redact`. Não documentado: criptografia em repouso. (fonte: DG/ss § Messages Table; UG/sessions § What Counts Toward Context — tip; § JSONL)
- Outros arquivos sensíveis em disco: `~/.hermes/memories/*.md`, originais de tool results em `cache/pruned/`, `~/.hermes/pending/skills/<id>.json`, `honcho.json` (pode conter `apiKey`), `.env` com chaves de providers. (fonte: DG/ccc § Configuration; F/memory § Controlling skill writes; F/mp § Honcho)
- **Isolamento:** `session_search` lê todo o store do perfil — qualquer usuário permitido num bot compartilhado pode pedir conversas de outros. Perfis no mesmo host não são isolados (default lê todos; tools de terminal leem qualquer arquivo). Para histórico privado: instância separada sob outro usuário do SO ou container. Em processos multi-perfil, só o perfil default pode usar `profile=` para ler outro perfil. (fonte: UG/sessions § Who can search what)
- Operadores verificados do mesmo perfil do gateway podem anexar a sessões locais criadas por outro método de autenticação; não concede permissão a credenciais restritas de worker/mensageria. (fonte: UG/sessions § Authenticated gateway session access and attribution)
- **Para providers externos vai:** turnos, transcrição incluindo saída de tools, queries de recall, transcrições de fim de sessão e pré-compressão, escritas espelhadas da memória, resultados de delegação e argumentos das tools do provider. Tudo passa pelo scrub de segredos (mesmo com `security.redact_secrets: false`); mascara também parâmetros de URL com nome de credencial e userinfo (exceto nos argumentos das tools do provider); senhas/tokens sem formato reconhecível **não** são detectados; imagens remotas em turnos sincronizados são armazenadas (URL assinada mascarada), `data:` passa inalterado. (fonte: F/mp § How It Works)
- Honcho: `saveMessages: true` persiste mensagens na API; dados em Honcho Cloud ou self-hosted. Mem0 SDK envia telemetria PostHog salvo `MEM0_TELEMETRY=false`. OpenViking envia `User-Agent: openviking-memory-hermes/<version>`. (fonte: F/honcho § Full Config Reference; F/mp § Mem0; § OpenViking)
- Micro-compaction instrui o resumidor a trocar credenciais por `[REDACTED]`. (fonte: DG/micro § The rolling summary)
- **Scan de injeção em context files:** detecta "ignore previous instructions", "do not tell the user", "system prompt override", comentários HTML ocultos, `<div style="display:none">`, `curl ... $API_KEY`, `cat .env`, caracteres invisíveis/bidi. Hit em arquivo de projeto → `[BLOCKED: AGENTS.md contained potential prompt injection (prompt_injection). Content not loaded.]`. `SOUL.md` do `HERMES_HOME` só gera warning e carrega (`/context` mostra `⚠ SOUL.md … loaded — matched prompt-injection pattern(s); review the file`), **exceto** se veio de distribuição de perfil (`hermes profile install <git-url>`, `distribution.yaml`) — aí bloqueia. Subdiretórios passam pelo mesmo scan. O scanner não substitui revisão manual. (fonte: F/cf § Security: Prompt Injection Protection; § Progressive Subdirectory Discovery)
- Context files com symlink/alvo fora do projeto (git root ou cwd) ou na deny-list são pulados; fora de repo git só o cwd é lido (um `AGENTS.md` em `/tmp` ou `$HOME` não vaza). (fonte: F/cf § Directory Chain; § At startup)
- Entradas de memória escaneadas contra injeção/exfiltração/backdoor SSH/Unicode invisível; bloqueadas se casarem. (fonte: F/memory § Security Scanning)
- `@file` bloqueia `~/.ssh/*`, perfis de shell, `~/.netrc`, `~/.pgpass`, `~/.npmrc`, `~/.pypirc`, `$HERMES_HOME/.env`, diretórios `~/.ssh/`, `~/.aws/`, `~/.gnupg/`, `~/.kube/`, `$HERMES_HOME/skills/.hub/`; rejeita path traversal e binários. (fonte: F/cr § Security)
- `write_approval` não é lock de arquivo: `write_file`/`patch`/terminal no foreground ainda editam `MEMORY.md`. Lock de skill é checagem de política, não sandbox (scripts/`execute_code` não inspecionados). (fonte: F/memory § Controlling memory writes; F/curator § Locking a skill)
- `HERMES_STATE_DB_GUARD_BYPASS=1` é só para testes; nunca exportar em shell/config. (fonte: DG/ss § Test isolation guard)

---

## 7. Lacunas e contradições

1. **Local de MEMORY.md/USER.md:** F/memory diz `~/.hermes/memories/`; DG/pa (§ Supported prompt customization surfaces) cita `~/.hermes/MEMORY.md` e `~/.hermes/USER.md`. Seguir F/memory (inclui comando `cat`).
2. **Ordem do prompt:** DG/pa § Cached system prompt layers põe skills index no tier **volatile**, mas logo depois diz "skills are part of the **stable** tier"; o exemplo "Concrete example" (Honcho → system message → MEMORY → USER → skills → context files → timestamp → platform hint) e F/pers § How personality interacts (SOUL → tools → memória → skills → context files → timestamp → platform hints → `/personality`) divergem da ordem de tiers (context files antes de memória). Tratar o exemplo como "simplificado".
3. **Piso do threshold:** DG/ccc diz que abaixo de 512K o threshold é elevado a 0,75, mas o exemplo "Computed Values" (200K) e o texto "Context Pressure Warnings" usam 50%; e a nota de 262.144 tokens calcula 131.072 (0,50). Não está claro se o piso vale para o default. Verificar empiricamente (telemetria `tokens_before`).
4. **Prioridade de context files:** DG/pa lista 4 níveis (sem `AGENTS.override.md`) e diz `AGENTS.md`/`CLAUDE.md` "CWD only"; F/cf inclui `AGENTS.override.md` e cadeia git-root→cwd de `AGENTS.md`. F/cf § .cursorrules omite o override na lista de prioridade maior.
5. **SOUL.md e injeção:** F/pers § Security scanning diz que é escaneado "como outros context files" (implica bloqueio); F/cf, DG/pa e G/soul dizem que só avisa e carrega. Prevalece "avisa e carrega" (3 fontes).
6. **SOUL.md vazio:** F/pers diz que vazio → fallback identity built-in; F/cf/G/soul dizem "nada é adicionado ao prompt". Não está claro se o fallback é usado.
7. **Aplicar mudanças de SOUL.md:** G/soul manda "restart Hermes or start a new session"; UG/sessions afirma que restart do gateway **não** muda sessões existentes — é preciso `/new` ou `hermes sessions refresh-prompts`.
8. **Curator:** padrões `stale_after_days: 14` / `archive_after_days: 30` vs § What "agent-created" means: "`active` → (30d unused) `stale` → (90d unused) `archived`" e "fresh 90-day window". Caminho dos blobs do ledger: `~/.hermes/.curator_backups/blobs/` vs snapshots em `~/.hermes/skills/.curator_backups/`. "Para uma execução só: `hermes curator pause`" mas a pausa persiste.
9. **Honcho config:** F/honcho cita apenas `~/.honcho/config.json` e `$HERMES_HOME/honcho.json`; F/mp inclui `~/.hermes/honcho.json` na ordem. Setup manual usa `HONCHO_API_KEY` em `.env`, mas a referência usa `apiKey` em `honcho.json` — precedência entre os dois não documentada. `reasoningLevelCap`, `reasoningHeuristic`, `initOnSessionStart`, `timeout`, `a2aSessions` aparecem só em F/honcho.
10. **Contagem de providers/tools:** F/memory § External Memory Providers não cita Memori; tabela de comparação diz RetainDB com 10 tools sem listá-las; "Profile Isolation" não cobre Memori.
11. **Recover vs backup manual:** UG/ssr proíbe `cp state.db`; UG/sessions § Repair Stranded Gateway Sessions sugere `cp ~/.hermes/state.db ~/.hermes/state.db.bak`. Preferir `hermes backup` / snapshot com tudo parado.
12. **`hermes sessions prune` default:** UG/sessions diz "Delete ended sessions inactive for 90 days (default)"; não documenta se respeita `sessions.retention_days`.
13. **Não documentado nestes arquivos:** valor default de `sessions.auto_archive`; `memory.nudge_interval` / `skills.creation_nudge_interval` (defaults); `compression.context_timeout_seconds` (default); `max_compression_attempts` (chave/valor); comportamento de `hermes backup` (só referenciado); criptografia do `state.db`; como montar `state.db` em Docker com segurança além do aviso sobre virtiofs/9p e holders em outro container; limites de `session_search` por usuário (não há separação dentro de um perfil).
14. **`sessions.vacuum_after_prune`:** aparece só no exemplo YAML (`true`); não está claro se é default.
15. **Tabela de "Session Sources"** usa `api-server`, enquanto as listas de fontes machine-paced/state-owned usam `api_server` — grafia inconsistente.
16. **`/compress` e cooldown:** DG/ccc diz que `/compress` limpa o cooldown; para overload, diz que `/compress` "retries once capacity recovers" — sem garantia de sucesso imediato.
