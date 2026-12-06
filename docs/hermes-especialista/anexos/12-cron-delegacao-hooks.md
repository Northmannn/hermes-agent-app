# 12 — Automação: cron, delegação (subagentes), hooks, goals, loops, heartbeat

Extrato da documentação oficial do Hermes Agent (NousResearch/hermes-agent, commit a58c96e). Todos os caminhos de fonte são relativos a `website/docs/`. Comandos, chaves, variáveis de ambiente, paths, eventos e defaults estão verbatim. Quando algo não está nos arquivos lidos, aparece como "não documentado".

Abreviações de fonte: `cron` = `user-guide/features/cron.md`; `auto` = `guides/automate-with-cron.md`; `ctrb` = `guides/cron-troubleshooting.md`; `cso` = `guides/cron-script-only.md`; `cint` = `developer-guide/cron-internals.md`; `deleg` = `user-guide/features/delegation.md`; `dpat` = `guides/delegation-patterns.md`; `hooks` = `user-guide/features/hooks.md`; `goals` = `user-guide/features/goals.md`; `loops` = `user-guide/features/loops.md`; `hb` = `user-guide/features/heartbeat.md`.

---

## 1. Modelo mental

### 1.1 Cron: quem executa, onde fica, como roda

- **Quem dá o "tick": o gateway.** "Cron execution is handled by the gateway daemon. The gateway ticks the scheduler every 60 seconds, running any due jobs in isolated agent sessions." (fonte: cron § How it works). O ticker é uma thread de background do gateway; "A regular CLI chat session does **not** automatically fire cron jobs." (fonte: ctrb § Check 3: Is the gateway running?).
- **`hermes cron tick`** roda uma passada e sai (para crontab do sistema), mas "**The gateway must be running:** agent jobs execute inside the gateway, and a tick never starts one. With no gateway up, agent jobs are skipped with a logged reason … and fire on the next tick after `hermes gateway start`; their schedule is not advanced or penalised. `no_agent` script jobs still run from a bare tick." (fonte: cron § Lifecycle actions).
- **Trigger plugável**: `cron.provider` vazio (default) = `InProcessCronScheduler` (loop de 60 s). Um provider nomeado (ex.: `chronos`, managed cron para scale-to-zero) é carregado de `plugins/cron_providers/<name>/` ou `$HERMES_HOME/plugins/<name>/`; se falhar, volta ao built-in com warning — "cron is never left without a trigger". O provider controla só o trigger, nunca a execução (fonte: cint § Gateway Integration).
- **Multi-perfil**: "One gateway process per host ticks *every* profile's store — `gateway.multiplex_profiles` gates adapters, not cron"; um perfil que roda seu próprio gateway é pulado pelo host (fonte: cint § Missed-occurrence contract (restart gaps)). Desktop local anexa ao gateway da máquina, que tica todos os perfis locais (fonte: ctrb § Check 3).
- **Armazenamento**: jobs em `~/.hermes/cron/jobs.json` (escrita atômica temp+rename); saída em `~/.hermes/cron/output/{job_id}/{timestamp}.md`; lock de tick em `~/.hermes/cron/.tick.lock`; ledger de execuções em `~/.hermes/cron/executions.db`; fila de entrega em `cron/deliveries.db`; auditoria de uso em `cron/usage_audit.jsonl` (fonte: cron § Job storage; cron § Gateway scheduler behavior; cron § Execution history; cint § Queued delivery lifecycle and write-back; cron § Declaring a failed run). Definições sobrevivem a `hermes update`, restart e reboot (fonte: cron § Job storage).
- **Passos de cada tick**: 1) carrega `jobs.json`; 2) compara `next_run_at` com agora; 3) cria **sessão `AIAgent` nova** para cada job devido; 4) injeta skills anexadas; 5) roda o prompt até o fim; 6) entrega a resposta final; 7) atualiza metadados e próximo horário (fonte: cron § Gateway scheduler behavior).
- **Sessão nova, sem histórico**: sem histórico de conversa nem de execuções anteriores; memória persistente (MEMORY.md/USER.md) carrega; o prompt precisa ser autocontido; não pode fazer perguntas de esclarecimento (fonte: cint § Fresh Session Isolation; auto § Pattern 3).
- **Modelo** resolvido no disparo: pin por job → `cron.model` (+ `cron.model_provider`) → modelo principal de `hermes model` no momento do disparo. O agente não pode apontar um job para outro modelo ("inference pins are user-owned") (fonte: cron § Scheduled Tasks (Cron) — tip). `reasoning_effort` por job via `--reasoning-effort` (`none`…`ultra`), não exposto à ferramenta do agente (fonte: cron § tip "Per-job reasoning effort").
- **Toolsets**: o toolset configurado para a plataforma `cron` em `hermes tools`; `enabled_toolsets` por job tem prioridade; fallback para defaults built-in. Config ilegível → o run falha com erro registrado, em vez de rodar com todas as ferramentas (fonte: cron § Toolsets available to cron jobs). Desabilitados em cron: gerenciamento de cron (guarda de recursão) (fonte: cron § warning; cint § Recursion Guard); segundo ctrb, "`cronjob`, `messaging`, and `clarify` toolsets disabled" (fonte: ctrb § Check 3: Skills that require interactive tools). Opt-in `cron.allow_agent_scheduling: true` libera o `cronjob_manage` para jobs agendados (fonte: cron § Agent-managed scheduling).
- **Diretório de trabalho**: por padrão "detached from any repo" — sem `AGENTS.md`/`CLAUDE.md`/`.cursorrules`, e as ferramentas terminal/arquivo usam "whatever working directory the gateway started in". `--workdir`/`workdir=` (absoluto, existente) injeta os context files e muda o cwd de `terminal`, `read_file`, `write_file`, `patch`, `search_files`, `execute_code` (fonte: cron § Running a job inside a project directory).
- **Entrega**: o agente não envia mensagens; a resposta final vai automaticamente para o `deliver:` (fonte: cron § Delivery options). Runs com agente e alvo passam por uma fila durável (`cron/delivery_queue.py`, `deliveries.db`) drenada pelo gateway; status transitório `delivery_queued` (fonte: cint § Queued delivery lifecycle and write-back).
- **Script pré-run** (`script=`): roda antes de cada turno e o stdout vira contexto; última linha `{"wakeAgent": false}` pula o agente nesse tick (fonte: cron § Skipping the agent entirely: `wakeAgent`; cint § Script-Backed Jobs).
- **Jobs só-script** (`no_agent=True` / `--no-agent`): o script roda no agendamento e o stdout é entregue verbatim; sem LLM, sem tokens (fonte: cron § No-agent mode (script-only jobs); cso § Script-Only Cron Jobs).
- **Workers restart-safe sob systemd**: cada job vai para um processo worker em `systemd-run --user --scope`; sem sessão systemd de usuário (containers, LXC mínimo, sem linger) degrada para processo externo sem isolamento de cgroup (um restart do gateway mata o job) (fonte: cron § Restart-safe workers under systemd).

### 1.2 Delegação (`delegate_task`)

- Gera instâncias filhas de `AIAgent` com contexto isolado, toolsets herdados e sessão de terminal própria; só o resumo final entra no contexto do pai (fonte: deleg § Subagent Delegation).
- **Background vs síncrono**: chamadas de topo rodam em background quando a sessão pode receber mensagem posterior (retorna um handle e o resultado chega como nova mensagem). "One-shot runs, cron jobs, Kanban workers, stateless API requests and inline gateway chats wait for their children inside the call", assim como uma chamada feita com o pool cheio (fonte: deleg § Subagent Delegation).
- **Isolamento de contexto**: o filho só conhece `goal` + `context` (primeira mensagem de usuário, contexto primeiro). Exceção: context files do workspace do pai (`.hermes.md` > AGENTS.md > CLAUDE.md > `.cursorrules`, cada um limitado a `context_file_max_chars` ou 20.000 chars; SOUL.md excluído) (fonte: deleg § How Subagent Context Works).
- **Toolsets**: não há parâmetro `toolsets`; o filho herda os toolsets habilitados do pai. Bloqueados para folhas: `delegate_task`, `clarify`, `memory`, `send_message`, `cronjob_manage`; ambos os papéis mantêm `execute_code` (fonte: deleg § Inherited Tool Access).
- **Profundidade**: `delegation.max_spawn_depth: 1` (default, plano). `2` = filhos viram orquestradores com netos-folha. Não há teto. `delegation.orchestrator_enabled: false` força tudo para folha (fonte: deleg § Depth Limit and Nested Orchestration).
- **Concorrência**: `delegation.max_concurrent_children` (default 10, piso 1, sem teto). Batches acima do limite retornam erro, não são truncados (fonte: deleg § Batch Mode Details).
- **Override de modelo**: `delegation.model`/`provider`/`base_url`/`api_key`/`api_mode`/`request_overrides`. Se omitido, usa o modelo do pai. Pin global: sem modelo por tarefa no backend `default` (fonte: deleg § Model Override).
- **Credenciais**: "Subagents inherit the parent's **API key, provider configuration, and credential pool**" (fonte: deleg § Key Properties).
- **Durabilidade**: não é execução durável; o resultado concluído é guardado em `state.db` e reentregue após restart, mas a execução do filho não retoma (a menos que `delegation.auto_resume: true`) (fonte: deleg § Durable background completions; deleg § Lifetime and Durability).

### 1.3 Sistema de hooks: quatro sistemas

| Sistema | Onde se define | Onde roda | Pode bloquear/modificar |
|---|---|---|---|
| Gateway hooks | `~/.hermes/hooks/<nome>/HOOK.yaml` + `handler.py` | Só no gateway (CLI, TUI, Desktop e cron nunca carregam) | Não bloqueia tool call nem injeta contexto |
| Plugin hooks | `ctx.register_hook()` no `register()` de um plugin | CLI + Gateway | Sim: `pre_tool_call` (block/approve/modify), `pre_llm_call` (context/block), transforms, `pre_verify`, `pre_gateway_dispatch`, `post_gateway_admission` |
| Shell hooks | bloco `hooks:` no `config.yaml` do perfil | CLI + Gateway + Desktop/TUI/dashboard chat | Sim: `pre_tool_call` (block/modify/approve, exit 2), `pre_llm_call` (context/block), `pre_verify` |
| Outbound webhooks | `hooks.outbound:` em `~/.hermes/config.yaml` | CLI + Gateway | Não ("Notify-only") |

(fonte: hooks § Event Hooks; hooks § Comparison at a glance; hooks § Delivery semantics)

- Erros de callback são isolados e logados; mas hooks não são todos passivos: "directive/control hooks can change flow, transforms can replace content, and a shell `pre_tool_call` hook can block or fail closed" (fonte: hooks § Event Hooks).
- Categorias do catálogo de plugins: **observers** (ignoram retorno), **transforms** (primeira string válida substitui), **directive/control** (consomem retornos documentados) (fonte: hooks § Plugin Hooks).
- Validade de nomes de evento: `hermes_cli.plugins.VALID_HOOKS` (fonte: hooks § Plugin Hooks).

### 1.4 Goals, loops e heartbeat

- **`/goal`**: objetivo persistente numa única sessão. Depois de cada turno, um juiz auxiliar (`goal_judge`) decide `done`/`continue`/`blocked`/`wait`; em `continue`, injeta um prompt de continuação. Orçamento default de 20 turnos (`goals.max_turns`). Estado em `state_meta` com chave `goal:<session_id>`. Nunca cria cartões kanban (fonte: goals § Persistent Goals; goals § Goals vs Kanban; goals § Persistence).
- **`/loop`**: re-executa um prompt ou slash command num intervalo fixo ou auto-ritmado **dentro da sessão atual**. Cada wakeup é um turno real. Backstop `loops.max_ticks` (100). Um loop por sessão. Para trabalho desassistido, a doc recomenda cron (fonte: loops § Recurring Loops; loops § When to use it).
- **Heartbeat**: `/heartbeat` (`/hb`) e `/proactive` foram aposentados para `/loop`; `/heartbeat every 10m X` ≡ `/loop 10m X --later --forever`. Heartbeats já salvos continuam disparando sem limite (fonte: hb § Session Heartbeats; loops § Heartbeats are loops now).
- Precedência: um goal ativo é dono da sessão e os wakeups de loop esperam; mensagem real do usuário sempre ganha (fonte: loops § Mixing with `/goal`).

---

## 2. Procedimentos

### 2.1 Criar um job cron

**Chat (`/cron`)**:
```bash
/cron add "in 30m" "Remind me to check the build"
/cron add "every 2h" "Check server status"
/cron add "every 1h" "Summarize new feed items" --skill blogwatcher
```
(fonte: cron § In chat with `/cron`)

**CLI**:
```bash
hermes cron create "every 2h" "Check server status"
hermes cron create "every 1h" "Use both skills and combine the result" --skill blogwatcher --skill maps --name "Skill combo"
hermes cron create "0 9 * * 1-5" --timezone America/Sao_Paulo "Brief"   # sintaxe de --timezone: ver § Per-job timezone
hermes cron create "every 1d at 09:00" "Audit open PRs…" --workdir /home/me/projects/acme
hermes cron create "every 1h" "Post the digest" --paused --paused-reason "Awaiting review"   # canário pausado
```
(fonte: cron § From the standalone CLI; cron § Per-job timezone; cron § Running a job inside a project directory; cron § Creating a job paused (safe canary)). Observação: o exemplo de timezone na doc usa `Asia/Hong_Kong` e `America/New_York`; `America/Sao_Paulo` acima é só ilustração do formato IANA exigido.

**Conversa natural**: "Every morning at 9am, check Hacker News for AI news and send me a summary on Telegram." → o agente usa `cronjob_manage` (fonte: cron § Through natural conversation).

**API da ferramenta** (agente): `cronjob(action="create"|"list"|"update"|"pause"|"resume"|"run"|"remove", job_id=...)`; também `cancel` (fonte: cron § Managing jobs programmatically; cron § Stopping a run in flight).

**Config/arquivo**: editar `~/.hermes/cron/jobs.json` à mão é possível, mas a doc recomenda `cronjob_manage`, `hermes cron edit` ou `/cron`: "Direct edits can fail silently when file write safety blocks the path" (fonte: cron § Job storage). Em profile distributions, `cron/jobs.json` pode ser commitado com `id` estável por job (fonte: cron § Pinned and local-time jobs in a shipped profile).

### 2.2 Listar / editar / pausar / retomar / rodar agora / cancelar / remover

```bash
hermes cron list
hermes cron status          # vivo? heartbeat do ticker, último tick, próximo run
hermes cron edit <job_id_or_name> --schedule "every 4h"
hermes cron edit <job_id> --prompt "Use the revised task"
hermes cron edit <job_id> --add-skill maps | --remove-skill blogwatcher | --clear-skills
hermes cron edit <job_id> --pin | --unpin | --provider <p> --model <m>
hermes cron edit <job_id> --grace-minutes 0|180|""
hermes cron edit <job_id> --catch-up on|off
hermes cron pause <job_id_or_name>
hermes cron resume <job_id_or_name>
hermes cron run <job_id_or_name>
hermes cron cancel <job_id_or_name> --reason "wedged on the staging API"
hermes cron remove <job_id_or_name>
hermes cron runs [job-id] --limit 20     # alias: history
hermes cron incidents [--state alerted] | hermes cron incidents ack <id>
hermes cron doctor
hermes cron tick
```
(fonte: cron § Lifecycle actions; cron § Editing jobs; cron § Moving unpinned jobs to a new global default; cron § Catch-up window; cron § Local missed-run policy; cron § Execution history; cron § Failure incidents; cron § Fleet health check)

- Os verbos mutáveis aceitam o **nome** (case-insensitive); ID exato tem precedência; nome ambíguo é recusado com a lista de IDs (fonte: cron § Lifecycle actions).
- `run` é um disparo extra: o run agendado continua acontecendo e o `repeat` não é consumido (fonte: cron § Lifecycle actions). `cronjob(action="run", job_id=..., prompt="CONTEXT: …")` acrescenta `## Run Context` só a esse disparo (fonte: cron § Manual runs are asynchronous).
- Chat: `/cron list|pause|resume|run|remove <job_id>` e `/cron edit <job_id> --schedule …` (fonte: cron § Lifecycle actions; cron § Editing jobs).
- **Parada global**: `hermes pause [--reason ...]` / `hermes resume`. Runs em andamento não são mortos; runs manuais ainda executam (fonte: cron § Pausing everything: `hermes pause`).

### 2.3 Entrega no Telegram / home channel / WhatsApp

```bash
hermes cron create "0 9 * * 1" "…" --name "Weekly AI digest" --deliver telegram   # home channel (TELEGRAM_HOME_CHANNEL)
--deliver telegram:-1001234567890          # chat específico
--deliver telegram:-1001234567890:17585    # tópico de fórum (chat_id:thread_id)
--deliver telegram:-100123:1               # tópico General
--deliver whatsapp | whatsapp:<jid> | whatsapp:+<E.164>
--deliver origin,all                       # origem + todos os home channels
--failure-deliver local | slack:C_OPS      # para onde vão avisos de falha
```
(fonte: auto § Pattern 2: Weekly Report; cron § Delivery options; cint § Delivery Model; auto § tip "Keeping failure notices out of shared channels")

- Requisitos: `telegram` exige `TELEGRAM_BOT_TOKEN` em `~/.hermes/.env`; `whatsapp` exige o gateway WhatsApp configurado; o bot precisa ser admin no grupo/canal de destino (fonte: ctrb § Check 1: Verify the deliver target is correct; ctrb § Check 3: Platform token permissions).
- **Tópico dedicado a cron no Telegram**: criar um tópico (ex.: `Cron`), copiar o link (o inteiro final é o `message_thread_id`) e definir `TELEGRAM_CRON_THREAD_ID=<id>` no `.env`. Vale só para cron; alvos explícitos `telegram:chat_id:thread_id` têm prioridade (fonte: cron § Telegram cron topic (`TELEGRAM_CRON_THREAD_ID`)).
- Como configurar o home channel em si (além das env vars `TELEGRAM_HOME_CHANNEL`, `DISCORD_HOME_CHANNEL`, `HASS_HOME_CHANNEL`, `QQBOT_HOME_CHANNEL`): não documentado nestes arquivos.
- Push: `cron.delivery.notify: true` (default) força notificação mesmo com o modo `important` do Telegram (fonte: cron § Push notifications (`cron.delivery.notify`)).

### 2.4 Job só-script (watchdog)

```bash
cat > ~/.hermes/scripts/disk-alert.sh <<'EOF'
#!/usr/bin/env bash
THRESHOLD=90
df -h / /home 2>/dev/null | awk -v t="$THRESHOLD" 'NR > 1 && $5+0 >= t { printf "⚠ Disk %s full on %s\n", $5, $6 }'
EOF
chmod +x ~/.hermes/scripts/disk-alert.sh
hermes cron create "*/15 * * * *" --no-agent --script disk-alert.sh --deliver telegram --name "disk-alert"
hermes cron list
hermes cron run <job_id>
```
(fonte: cso § Worked Example: Disk Space Alert; cso § Create One from the CLI)

- Regras: o script fica dentro de `$HERMES_HOME/scripts/` (path traversal/symlink que escapa é rejeitado); `script` é sempre um **arquivo**, nunca linha de comando (`--script "echo hi"` é recusado); `.sh`/`.bash` → `bash` do `PATH` (fallback `/bin/bash`); demais extensões → `sys.executable`; shebangs são ignorados de propósito (fonte: cron § No-agent mode; cso § Script Rules).
- venv próprio: `--interpreter ~/venvs/x/bin/python` (absoluto ou `~`, precisa ser Python, validado no momento do run; o agente não pode definir; limpar com `--interpreter ""`) (fonte: cso § Using your own Python environment).
- Credencial para o script: `terminal.env_passthrough: [MY_SERVICE_TOKEN]` + valor no `.env` do perfil; credenciais gerenciadas pelo Hermes (`OPENAI_API_KEY`, tokens do gateway, `GITHUB_TOKEN`, `GH_TOKEN`) não podem ser repassadas (fonte: cron § Giving a script a credential; cron § Security).
- Alternar modo: `hermes cron edit <id> --agent` / `--no-agent --script …` (fonte: cso § Editing and Lifecycle).

### 2.5 Delegação: limites e modelo mais barato para subagentes

```yaml
# ~/.hermes/config.yaml
model:
  default: "your-frontier-model"
delegation:
  model: "your-inexpensive-model"
  provider: "openrouter"
  max_concurrent_children: 10
  max_spawn_depth: 1
  max_iterations: 60            # opcional; default null = ilimitado
  child_timeout_seconds: 1800   # opcional; default 0 = sem cap (piso 30s)
  worktree_isolation: true      # opcional; só git + backend de terminal local
```
(fonte: deleg § Cost strategy: frontier planner, inexpensive workers; deleg § Max Iterations; deleg § Child Timeout; deleg § Worktree Isolation; deleg § Configuration)

- Endpoint local (ex.: LLM local para os filhos): `delegation.model: "qwen2.5-coder"`, `base_url: "http://localhost:1234/v1"`, `api_key: "local-key"`, `api_mode` opcional (`chat_completions` | `codex_responses` | `anthropic_messages`) (fonte: deleg § Configuration).
- Ordem de resolução: `delegation.base_url` ganha, a menos que `delegation.provider` seja nativo-SDK (`bedrock`, `vertex`, `google`, `google-genai`); depois `delegation.provider`; senão herda do pai. `delegation.request_overrides` vale em todos os ramos (fonte: deleg § Model Override).
- Desktop: **Settings → Model → Subagents** (fonte: deleg § Model Override).
- Modelo por tarefa: backend `model_map` / `profile_routes` (plugin oficial `advanced-delegation`, `hermes delegation config`, `/delegation`); com ele ativo, `delegation.model`/`provider` ficam inativos (fonte: deleg § Delegation strategies (`delegation.backend`)).
- Revisor dedicado para `/review`: `auxiliary.review.provider` / `auxiliary.review.model` (fonte: deleg § Review model).
- Mudanças de `gateway_mode`, `backend` e `independent_completions` valem a partir da próxima sessão (`/new`) (fonte: deleg § Messaging chats without interim messages; deleg § Delegation strategies; deleg § Independent completions (opt-in)).

### 2.6 Gateway hook (exemplo mínimo completo)

```text
~/.hermes/hooks/command-logger/
├── HOOK.yaml
└── handler.py
```
```yaml
# HOOK.yaml
name: command-logger
description: Log slash command usage
events:
  - command:*
```
```python
# handler.py
import json
from datetime import datetime
from pathlib import Path
LOG = Path.home() / ".hermes" / "logs" / "command_usage.jsonl"
def handle(event_type: str, context: dict):
    LOG.parent.mkdir(parents=True, exist_ok=True)
    with open(LOG, "a") as f:
        f.write(json.dumps({"ts": datetime.now().isoformat(), "command": context.get("command"),
                            "args": context.get("args"), "platform": context.get("platform"),
                            "user": context.get("user_id")}) + "\n")
```
Ativar: basta colocar os dois arquivos ("placing the files is the opt-in"); são carregados uma vez no startup do gateway → `hermes gateway restart`; logs: `hermes logs --follow --level INFO` (fonte: hooks § Command Usage Logger; hooks § Trust model; hooks § Step 3: Test it). A função precisa se chamar `handle(event_type, context)`, pode ser sync ou async (fonte: hooks § handler.py). Desativar: remover/renomear `HOOK.yaml` ou o diretório (fonte: hooks § Trust model).

Padrão BOOT.md (checklist no boot): hook em `gateway:startup` que cria um `AIAgent` com `_resolve_gateway_model()` e `_resolve_runtime_agent_kwargs()` numa thread daemon; sem isso, um `AIAgent()` puro "will 401 against any non-default endpoint". Não é built-in (fonte: hooks § Tutorial: BOOT.md).

### 2.7 Shell hook (exemplo mínimo completo)

```yaml
# ~/.hermes/config.yaml
hooks:
  pre_tool_call:
    - matcher: "terminal"
      command: "~/.hermes/agent-hooks/block-rm-rf.sh"
      timeout: 5
```
```bash
#!/usr/bin/env bash
# ~/.hermes/agent-hooks/block-rm-rf.sh
payload="$(cat -)"
cmd=$(echo "$payload" | jq -r '.tool_input.command // empty')
if echo "$cmd" | grep -qE 'rm[[:space:]]+-rf?[[:space:]]+/'; then
  printf '{"decision": "block", "reason": "blocked: rm -rf / is not permitted"}\n'
else
  printf '{}\n'
fi
```
(fonte: hooks § 2. Block destructive `terminal` commands)

Registrar/aprovar (obrigatório para gateway/cron, que **nunca** fazem o prompt):
1. `hermes chat` em primeiro plano pergunta por par `(event, command)` e grava em `~/.hermes/shell-hooks-allowlist.json`; **ou** `--accept-hooks`, `HERMES_ACCEPT_HOOKS=1`, `hooks_auto_accept: true`; **ou** um allowlist manual:
```json
{"approvals": [{"event": "pre_tool_call", "command": "~/.hermes/agent-hooks/block-rm-rf.sh"}]}
```
(a string precisa bater exatamente com `command`; perfil não-default: `profiles/<name>/shell-hooks-allowlist.json`) (fonte: hooks § Consent model; hooks § Manual allowlisting).
2. Verificar: `hermes hooks list`, `hermes hooks test pre_tool_call --for-tool terminal`, `hermes hooks doctor`; revogar: `hermes hooks revoke <command>` (fonte: hooks § The `hermes hooks` CLI).
3. Mudanças no allowlist/`hooks:` valem em ~30 s em todos os perfis que o gateway serve (fonte: hooks § Consent model).

### 2.8 Plugin hook (mínimo)

```python
def audit_tool_call(tool_name, args, task_id, **kwargs):
    logger.info("TOOL_CALL session=%s tool=%s args=%s", task_id, tool_name, json.dumps(args)[:200])
def register(ctx):
    ctx.register_hook("pre_tool_call", audit_tool_call)
```
Plugins exigem consentimento explícito via `plugins.enabled` (fonte: hooks § Example — tool call audit log; hooks § Comparison at a glance). Empacotamento (`plugin.yaml`, `~/.hermes/plugins/<name>/`) está detalhado em `plugins.md`, fora deste extrato.

### 2.9 Outbound webhook

```yaml
hooks:
  outbound:
    - name: ci-notify
      url: https://ci.example.com/hermes-events
      events: [on_session_end, subagent_stop]
      secret_env: HERMES_OUTBOUND_WEBHOOK_SECRET
      timeout: 10
```
Mudanças valem na próxima sessão de CLI / restart do gateway; assinatura `X-Hermes-Signature-256: sha256=<hex>` (fonte: hooks § Outbound Webhooks — Configuration; hooks § Wire format).

### 2.10 Goals e loops

```
/goal Fix every failing test in tests/hermes_cli/ …
/goal draft Migrate the auth service from session cookies to JWT
/goal gate add scripts/run_tests.sh tests/hermes_cli/test_goals.py
/goal pause | resume | clear | status | show | wait <pid> | unwait
/loop 5m check the deploy status and tell me if it's live yet
/loop 2m poll CI --times 30
/loop 5m watch the queue --until queue depth reaches zero
/loop 10m <prompt> --later --forever       # equivalente a heartbeat
/loop status | pause | resume | stop
```
(fonte: goals § Quick start; goals § Commands; goals § Quality gates; loops § Quick start; loops § Stop conditions; hb § Session Heartbeats)

---

## 3. Parâmetros

### 3.1 Chaves de config do cron (`cron.*`) e env vars

| Chave / env | Default | Efeito | Fonte |
|---|---|---|---|
| `cron.model` / `cron.model_provider` | (não definido) | Modelo de todos os jobs não-pinados, independente do chat | cron § tip modelo |
| `cron.preflight` | `true` (implícito) | Validação pré-disparo; falha → `blocked_config`, um alerta, zero LLM | cron § Pre-dispatch configuration validation |
| `cron.allow_agent_scheduling` | `false` | Jobs agendados podem usar `cronjob_manage` | cron § Agent-managed scheduling |
| `cron.max_parallel_jobs` | não documentado | Limita a concorrência total do cron | cron § Running a job inside a project directory (note) |
| `cron.require_restart_safe_scope` | não documentado (comportamento default = degradar) | `true` = pula o job se não houver scope systemd | cron § Restart-safe workers under systemd |
| `cron.failure_nudge_threshold` | `3` | Falhas seguidas antes do "review nudge"; `0` desliga | cron § Repeated-failure review nudge |
| `cron.retry_unreachable` | `true` | Re-run em 5/15/30 min se a rede falhou antes de qualquer chamada ao modelo | cron § Automatic re-runs |
| `cron.failure_repeat_alert_hours` | `6` | Lembrete de incidente; `0` = alerta em toda falha | cron § Failure incidents |
| `cron.wrap_response` | `true` | Header/footer na entrega | cron § Response wrapping |
| `cron.delivery.notify` | `true` | Entrega com notificação push | cron § Push notifications |
| `cron.mirror_delivery` | `false` | Entregas "continuáveis" | cron § Continuable jobs |
| `cron.script_timeout_seconds` / `HERMES_CRON_SCRIPT_TIMEOUT` | `3600` | Timeout do script (env → config → default) | cron § Script timeout |
| `HERMES_CRON_TIMEOUT` | `600` (s de inatividade; `0` = ilimitado) | Timeout de inatividade do job com agente | ctrb § Check 2: Common error patterns; cint § Script-Backed Jobs |
| `cron.cleanup_timeout_seconds` | `10` | Limite da limpeza pós-run; `0` = legado sem limite | cron § Script timeout |
| `cron.media_send_timeout_seconds` / `HERMES_CRON_MEDIA_SEND_TIMEOUT` | `300` | Por anexo (+1,5× o tempo de upload a 128 KB/s, máx. 1 h) | cron § Media send timeout |
| `cron.standalone_send_timeout_seconds` | `60` | Envio standalone quando o adapter vivo não entrega | cron § Standalone send timeout |
| `cron.catch_up_missed` | `true` | `false` = pula ocorrências perdidas fora da graça | cron § Local missed-run policy |
| `cron.misfire_grace_minutes` | `10` | Só managed cron: espera antes do catch-up local; `0` desliga | cron § Misfire catch-up |
| `cron.provider` | vazio (built-in) | Provider de trigger (`chronos`…) | cint § Gateway Integration |
| `cron.chronos.portal_url` / `callback_url` / `expected_audience` / `nas_jwks_url` | — | Config do Chronos (hosted) | cint § Managed cron (Chronos) |
| `TELEGRAM_CRON_THREAD_ID` | — | Tópico Telegram para entregas de cron | cron § Telegram cron topic |
| `slack.cron_continuable_surface` | `thread` | `in_channel` = continuação plana (Slack) | cron § Flat, in-channel continuation (Slack) |
| `platforms.telegram.extra.cron_fresh_thread_per_run` | não documentado | Thread nova por run em job criado dentro de tópico | cron § Continuable jobs |

### 3.2 Campos/flags por job

| Campo (tool) / flag (CLI) | Default | Efeito | Fonte |
|---|---|---|---|
| `schedule` | — | Ver 3.3 | cron § Schedule formats |
| `prompt` | — | Instrução autocontida | cron § Self-contained prompts still matter |
| `skill` / `skills` / `--skill` / `--add-skill` / `--remove-skill` / `--clear-skills` | nenhuma | Skills carregadas em ordem; `skills=[]` no update remove todas | cron § Skill-backed cron jobs; cron § Managing jobs programmatically |
| `deliver` / `--deliver` | `origin` (messaging), `local` (CLI), `inbox` (chat Desktop/Web) | Alvo(s), separados por vírgula | cron § Delivery options; cron § Inbox delivery |
| `--failure-deliver` | segue `--deliver` | Alvo dos avisos de falha | auto § Pattern 1 tip |
| `repeat` | 1 (one-shot) / para sempre | Número de execuções | cron § Repeat behavior |
| `timezone` / `--timezone` | fuso do perfil (`timezone:`) | Relógio de parede IANA do job; sem efeito em `interval` | cron § Per-job timezone |
| `--grace-minutes` | metade do período, entre 2 min e 2 h | 0–1440; `0` = nunca faz catch-up; só para expressões cron | cron § Catch-up window |
| `catch_up` / `--catch-up on\|off` | segue `cron.catch_up_missed` | Política por job de runs perdidos | cron § Local missed-run policy |
| `workdir` / `--workdir` | nenhum | cwd + context files do projeto | cron § Running a job inside a project directory |
| `enabled_toolsets` | config da plataforma `cron` | Restringe ferramentas | cron § Toolsets available to cron jobs |
| `model`/`provider`/`base_url`, `--pin`/`--unpin`, `pinned` | `null` (resolve no disparo) | Pin do modelo; job pinado não usa `fallback_providers` | cron § Provider recovery; cron § Job storage |
| `--reasoning-effort` | config global | `none`…`ultra`; não exposto ao agente | cron § tip reasoning |
| `script` / `--script` | `null` | Pré-script (stdout → contexto; `wakeAgent`) | cron § Skipping the agent entirely |
| `no_agent` / `--no-agent` | `false` | Só script, sem LLM | cron § No-agent mode |
| `--interpreter` | `sys.executable` | Python de venv do usuário | cso § Using your own Python environment |
| `monitor_script` / `monitor_url` | — | Mencionados (jobs monitor; sem re-run automático); semântica não documentada nestes arquivos | cron § Automatic re-runs |
| `context_from` | — | Prepend da saída mais recente de outros jobs (ID ou nome, string ou lista) | cron § Chaining jobs with `context_from` |
| `continuity` / `--continuity` / `--no-continuity` | `false` | Injeta a própria saída anterior (guardada como `self` em `context_from`) | cron § Chaining jobs |
| `wrap_response` / `--wrap-response` / `--no-wrap-response` / `--inherit-wrap-response` | herda | Tri-estado `on`/`off`/`inherit` | cron § Per-job override |
| `attach_to_session` | herda `cron.mirror_delivery` | Torna o alvo explícito continuável | cron § Continuable jobs |
| `paused` / `--paused`, `paused_reason` / `--paused-reason` | `false` | Cria o job pausado | cron § Creating a job paused |

### 3.3 Formatos de agendamento

| Forma | Exemplo | Tipo | Fonte |
|---|---|---|---|
| Atraso relativo | `in 30m`, `in 2h`, `in 1d` | one-shot | cron § Relative delays |
| Duração nua | `30m` | **recorrente** segundo cron.md ("bare durations are recurring") | cron § Intervals |
| Intervalo | `every 30m`, `every 2h`, `every 1d`, `every hour` | recorrente | cron § Intervals |
| Natural | `every monday 9am`, `every day at 9am`, `weekdays at 9am`, `weekends at 10am`, `daily at 7am`, `monday, wednesday at 9am`; horas `9am`, `9:30pm`, `14:00`, `at 7`, `noon`, `midnight` (precisa do `croniter`, instalado por padrão) | recorrente | cron § Natural day/time schedules |
| Expressão cron (5 campos) | `0 9 * * *`, `0 9 * * MON-FRI`, `0 */6 * * *`, `30 8 1 * *` | recorrente | cron § Cron expressions |
| Timestamp ISO | `2026-03-15T09:00:00` | one-shot | cron § ISO timestamps |

Estados: `scheduled`, `paused`, `completed`, `running`; `last_status`: `ok`, `delivery_queued`, `error`, `delivery_failed`, `blocked_config` (fonte: cint § Job Lifecycle States; cint § `last_status` literals).

### 3.4 Chaves de delegação (`delegation.*`)

| Chave | Default | Efeito | Fonte |
|---|---|---|---|
| `model` / `provider` / `base_url` / `api_key` / `api_mode` | herda do pai | Rota dos filhos | deleg § Model Override; deleg § Configuration |
| `request_overrides` | — | kwargs/`extra_body` por chamada do filho | deleg § Configuration |
| `max_concurrent_children` | `10` (piso 1, sem teto) | Paralelismo por chamada | deleg § Batch Mode Details |
| `max_spawn_depth` | `1` | Profundidade da árvore | deleg § Depth Limit |
| `orchestrator_enabled` | `true` | Kill switch dos orquestradores | deleg § Configuration |
| `oneshot_max_children` | `2` (`0` = ilimitado) | Total de filhos em `hermes chat -q`/`--oneshot` | deleg § Depth Limit |
| `max_iterations` | `null` (ilimitado) | Cap de turnos por filho; estourou → `exit_reason: max_iterations`, `truncated: true` | deleg § Max Iterations |
| `child_timeout_seconds` | `0` (sem cap; piso 30 s) | Cap de **inatividade**, aviso em ~80% | deleg § Child Timeout |
| `independent_completions` | `false` | Resultados por unidade/grupo | deleg § Independent completions |
| `gateway_mode` | `auto` | `auto` \| `inline` \| `background` (`async`) | deleg § Messaging chats without interim messages |
| `worktree_isolation` | `false` | Git worktree por filho em `<repo>/.worktrees/subagent-<id>` | deleg § Worktree Isolation |
| `surface_child_process_notifications` | `false` | Mostra no chat do pai as notificações de processos dos filhos | deleg § Child background-process notifications |
| `auto_resume` | `false` | Gateway retoma filhos parados (verifica a cada 15 s; máx. 2 tentativas) | deleg § Automatic resume |
| `auto_resume_deadline_minutes` | `360` | Desiste depois disso | deleg § Configuration |
| `resumable_ttl_hours` / `max_resumable` | `48` / `32` | Quanto tempo/quantos filhos ficam continuáveis | deleg § Resumable after a restart or crash |
| `compression_threshold_tokens` | `0` (off; ≥16000 ativa) | Cap absoluto do gatilho de compactação do filho | deleg § Configuration |
| `backend` / `backends.<nome>` | `default` | `model_map` / `profile_routes` (plugin) | deleg § Delegation strategies |
| `fallback_providers` | — | Fallback das rotas `model_map` sem fallback próprio | deleg § Delegation strategies |

Limiares fixos de estagnação: 450 s ocioso entre turnos, 1200 s dentro de ferramenta; graça de 120 s para filhos em background antes do evento `stalled` (fonte: deleg § Child Timeout; deleg § Stall Detection for Background Subagents).

### 3.5 Eventos de hook

**Gateway hooks** (nenhum pode bloquear):

| Evento | Quando dispara | Contexto |
|---|---|---|
| `gateway:startup` | Processo do gateway inicia | `platforms` |
| `session:start` | Nova sessão de messaging | `platform`, `user_id`, `session_id`, `session_key` |
| `session:end` | Sessão terminou (antes do reset) | `platform`, `user_id`, `session_key` |
| `session:reset` | `/new` ou `/reset` | `platform`, `user_id`, `session_key` |
| `session:compress` | Compressão de contexto concluída | `platform`, `session_id`, `old_session_id`, `in_place`, `compression_count` |
| `agent:start` | Agente começa a processar mensagem | `platform`, `user_id`, `chat_id`, `thread_id`, `chat_type`, `session_id`, `message` (500 chars) |
| `agent:step` | Cada iteração do loop de ferramentas | `platform`, `user_id`, `session_id`, `iteration`, `tool_names` |
| `agent:end` | Agente termina | os de `agent:start` + `response` (500 chars) |
| `reaction:added` / `reaction:removed` | Reação emoji (Slack hoje) | `platform`, `reaction`, `user_id`, `item_user_id`, `item_type`, `channel_id`, `message_ts`, `team_id`, `event_ts`, `raw_event` |
| `command:*` | Qualquer slash command | `platform`, `user_id`, `command`, `args` |

(fonte: hooks § Available Events)

**Plugin/shell hooks** (`VALID_HOOKS`). "Bloqueia?" = pode impedir ou alterar o fluxo.

| Evento | Quando | Payload principal | Bloqueia? |
|---|---|---|---|
| `pre_tool_call` | Antes de cada execução de ferramenta | `tool_name`, `args`, `task_id`, `session_id`, `conversation_id`, `tool_call_id`, `turn_id`, `api_request_id`, `middleware_trace` | **Sim**: `block` > `approve` > nada; `modify` faz shallow-merge dos args; timeout/exceção = **fail closed** |
| `post_tool_call` | Depois do resultado (inclusive erro/bloqueio) | + `result`, `duration_ms`, `status`, `error_type`, `error_message` | Não |
| `transform_tool_result` | Depois de `post_tool_call`, antes de anexar ao histórico | idem | Substitui o resultado (primeira `str`) |
| `transform_terminal_output` | Saída do `terminal`/processos em background | `command`, `output`, `returncode`, `task_id`, `env_type` | Substitui a saída |
| `pre_transcription` | STT antes do backend | `file_path`, `provider`, `model`, `language`, `prompt`, `source` | Altera `prompt`/`language`/`model` |
| `pre_llm_call` | Uma vez por turno, antes do loop | `session_id`, `task_id`, `turn_id`, `user_message`, `conversation_history`, `is_first_turn`, `model`, `platform`, `parent_session_id`, `sender_id` | **Sim**: injeta `context`; `{"action":"block"}` veta o turno; exceção/timeout = fail open |
| `post_llm_call` | Fim de turno bem-sucedido | + `assistant_response`, `side_question_token`, `review_signals` | Não |
| `transform_llm_output` | Antes da entrega da resposta final | `response_text`, `session_id`, `model`, `platform` | Substitui a resposta (`hold_stream=True` opcional) |
| `pre_verify` | Gate de verificação quando houve edição de código | `session_id`, `platform`, `model`, `coding`, `attempt`, `final_response`, `changed_paths` | `continue` mantém o agente rodando (cap `agent.max_verify_nudges`, default 3) |
| Observers de API/aux/streaming: `pre_api_request`, `post_api_request`, `api_request_error`, `pre_auxiliary_call`, `post_auxiliary_call`, `on_stream_start`, `on_stream_delta`, `on_stream_end`, `on_interim_message` | Por tentativa ao provider / streaming | ver catálogo (alguns campos são crus) | Não |
| `transform_api_error_classification` | Erro de provider (só Python) | `provider`, `model`, `status_code`, … | Reclassifica (retry/fallback) |
| `on_session_start` | Primeiro turno de sessão nova | `session_id`, `model`, `platform` | Não |
| `on_session_open` | Cliente local cria/abre sessão (não messaging) | `session_id`, `platform`, `reason` | Não |
| `on_session_end` | Fim de **cada** `run_conversation()` | `session_id`, `completed`, `interrupted`, `model`, `platform`, … | Não |
| `on_session_finalize` | Teardown (`/new`, quit, shutdown) | `session_id`, `platform`, … | Não; pode retornar mensagem ao usuário (não entregue em cron) |
| Outros observers: `on_session_reset`, `on_session_delete`, `post_compaction` (dispara também em cron), `post_curator_run`, `agent_loop_stopped`, `on_skill_lifecycle` | ver catálogo | IDs/contagens | Não |
| `subagent_start` | Filho construído, antes de rodar | `parent_session_id`, `parent_turn_id`, `parent_subagent_id`, `child_session_id`, `child_subagent_id`, `child_role`, `child_goal` | Não (para bloquear delegação use `pre_tool_call` em `delegate_task`) |
| `subagent_stop` | Saída do filho (thread do chamador, sem timeout) | `parent_session_id`, `child_role`, `child_summary`, `child_status`, `tool_call_history`, `duration_ms` | Não |
| `pre_gateway_dispatch` | Cada mensagem de entrada não-interna no ingresso | `event`, `gateway`, `session_store` | **Sim**: `skip`/`rewrite`/`allow`; **sem timeout**; erro → dispatch normal |
| `post_gateway_admission` | Mensagem admitida, antes do turno | `session_key`, `platform`, `source`, `message_id`, `text` | `handled` pula o turno; fail-open |
| Observers de gateway/aprovação/kanban: `gateway_platform_event`, `pre_command`, `pre_approval_request`, `post_approval_response` ("cannot veto or pre-answer"), `on_human_input_request`/`_resolved`, `on_session_prompt`/`_settled`, `on_room_member_activity`, `kanban_task_*`, `on_kanban_*` | ver catálogo | prompts sempre redigidos; nunca a resposta | Não |

(fonte: hooks § Shipped plugin-hook catalog; hooks § `pre_tool_call`; hooks § `pre_llm_call`; hooks § `pre_verify`; hooks § `pre_gateway_dispatch`; hooks § `post_gateway_admission`; hooks § `subagent_start`; hooks § `subagent_stop`; hooks § `on_session_finalize`; hooks § `pre_approval_request`)

**Chaves de shell hook**: `matcher` (regex, só `pre/post_tool_call`), `command` (obrigatório; `shlex.split`, `shell=False`), `timeout` (default 60, cap 300), `fail_closed`/`failClosed` (default `false`, só `pre_tool_call`); `hooks_auto_accept: false` (fonte: hooks § Configuration schema). Plugins: `plugins.hook_callback_timeout` (default 30 s, `0` desliga, máx. 600); `plugins.stream_reasoning_deltas` (fonte: hooks § Plugin Hooks; hooks § Streaming output hooks).

**Outbound**: `name`, `url`, `events`, `secret_env` (ou `secret`), `timeout` (1–60), `matcher` (fonte: hooks § Outbound Webhooks — Configuration).

### 3.6 Goals / loops

| Chave | Default | Efeito | Fonte |
|---|---|---|---|
| `goals.max_turns` | `20` | Turnos de continuação antes de pausar automaticamente | goals § Turn budget |
| `auxiliary.goal_judge.provider` / `.model` | modelo principal | Juiz de `/goal`, `/goal draft` e `/loop --until` | goals § Choosing the judge model; loops § Configuration |
| Gate de qualidade | 3 retries, timeout de 5 min | Por gate; esgotou → goal pausa | goals § Quality gates |
| Wait de pid/sessão | cap de 30 min | Estacionamento máximo | goals § Parking on a background process |
| `loops.min_interval_seconds` | `30` | Piso do intervalo fixo | loops § Configuration |
| `loops.max_ticks` | `100` (`0` = ilimitado) | Orçamento backstop | loops § Configuration |
| `loops.self_paced_floor_seconds` | `60` | Cadência inicial auto-ritmada | loops § Configuration |
| `loops.self_paced_ceiling_seconds` | `900` | Backoff máximo | loops § Configuration |
| Flags do `/loop` | — | `--times N`, `--forever`, `--later`, `--until <cond>`; marcador `LOOP_COMPLETE` | loops § Stop conditions |

---

## 4. Armadilhas e avisos

- **Gateway parado = nada agendado com agente dispara.** Uma sessão de chat CLI não dispara cron; `hermes cron tick` sem gateway pula jobs com agente (fonte: ctrb § Check 3; cron § Lifecycle actions). Para watchdogs que precisam disparar **mesmo com o gateway fora do ar**, a doc recomenda cron do SO + `curl` para um webhook (fonte: cso § Comparison with Other Patterns).
- **Docker/systemd e credenciais**: o preflight mostra o perfil e o `HERMES_HOME` lidos; um gateway iniciado sem o ambiente do shell ("Docker `HOME` vs `HERMES_HOME`, a service unit") lê outro `auth.json`/`.env` (fonte: cron § Pre-dispatch configuration validation). Em containers/LXC sem sessão systemd de usuário, o cron degrada: o restart do gateway mata o job em execução. Correção: `sudo loginctl enable-linger <gateway-user>` (+ `XDG_RUNTIME_DIR`/`DBUS_SESSION_BUS_ADDRESS` na unit) ou `cron.require_restart_safe_scope: true` (fonte: cron § Restart-safe workers under systemd).
- **Fuso horário**: a expressão usa o `timezone:` do perfil ou o `--timezone` do job (wall clock IANA, estável através de DST); `interval` ignora o pin; timestamp sem offset é lido no fuso do job (fonte: cron § Per-job timezone). Implementação: um caminho que esquece o pin leva a "burst re-run or a skipped slot"; jobs pinados pulam `_repair_timezone_shifted_cron` (fonte: cint § Per-job timezone).
- **Runs perdidos / catch-up**: dentro da graça (metade do período, 2 min–2 h) roda atrasado (`late`); fora dela, colapsa o backlog num **único** run (`catch_up`) ou pula se `cron.catch_up_missed: false`. One-shots além de 120 s são aposentados (a menos que `--catch-up on`). Jobs pausados não fazem catch-up, mas `resume` mantém o slot vencido e dispara um catch-up (fonte: cron § Local missed-run policy; cron § Lifecycle actions; cint § Missed-occurrence contract).
- **Sobreposição/duplicação**: o lock `~/.hermes/cron/.tick.lock` evita ticks sobrepostos; um job já em execução recusa run manual com "already running"; ocorrências são "at-most-once" via ledger, mas "This is not an exactly-once side-effect guarantee" (fonte: cron § Gateway scheduler behavior; cron § Manual runs are asynchronous; cron § Execution history). Dois gateways ou CLI + gateway podem atrasar ou pular jobs (fonte: ctrb § Check 3: Lock contention).
- **Execuções interrompidas** são marcadas `unknown` e **nunca** re-executadas automaticamente; entrega interrompida após o claim de envio também não é refeita (fonte: cron § Admission recovery; cron § Execution history).
- **Aprovações em cron**: um tick agendado "has nobody to answer a prompt" (ex.: login de browser precisa existir antes) (fonte: cron § Toolsets available to cron jobs). Um run em que **todas** as tool calls foram recusadas (bloqueio de `pre_tool_call`, guardrail, comando recusado pela política de aprovação) é registrado como falho automaticamente (fonte: cron § Declaring a failed run). Cron nunca exibe o prompt de consentimento de shell hooks, que então ficam sem registro até haver allowlist ou auto-accept (fonte: hooks § Consent model). Filhos em background sem canal de aprovação recebem a recusa "no approval channel" (fonte: deleg § Approvals from background children). Modo de aprovação específico para cron: não documentado.
- **Custo descontrolado com delegação**: `max_spawn_depth: 3` × `max_concurrent_children: 3` = 27 folhas concorrentes (fonte: deleg § Depth Limit). Sem cap de iterações nem de tempo por padrão (fonte: deleg § Max Iterations; deleg § Child Timeout). `auto_resume` gasta tokens sem ninguém olhando (fonte: deleg § Automatic resume). Falhas acordam o pai no máximo 3 vezes seguidas sem espectador (fonte: deleg § Lifetime and Durability). Para cron com delegação, a doc sugere `child_timeout_seconds` (fonte: deleg § Child Timeout).
- **Custo em cron**: toolsets inchados (`browser`, `delegation`) aumentam o prompt de todo job → use `enabled_toolsets` (fonte: cron § Toolsets available to cron jobs). Gate `wakeAgent` = custo zero (fonte: cron § Recipes: cheap pre-run gates). Cada entrega `bot-chat` custa um turno completo (fonte: cron § Bot Chat delivery). Cada tick de `/loop` é um turno completo (fonte: loops § Behavior details).
- **Hooks que bloqueiam o agente**: `pre_tool_call` de plugin com timeout ou exceção **fail closed** (bloqueia a ferramenta); um callback travado é suprimido por 60 s, com até 3 workers abandonados por callback (fonte: hooks § `pre_tool_call`). `pre_gateway_dispatch` **não tem timeout**: um callback que nunca retorna segura aquela mensagem (fonte: hooks § `pre_gateway_dispatch`). Shell hook com `fail_closed: true` bloqueia em comando ausente, timeout, exit≠0 ou stdout não-JSON (fonte: hooks § Fail-open vs fail-closed). `transform_llm_output` com `hold_stream=True` que falha retém a resposta ("reply withheld") (fonte: hooks § Holding the reply until it is rewritten).
- **Timeouts de hook**: plugin `plugins.hook_callback_timeout` 30 s (hooks limitados: `pre_tool_call`, `post_tool_call`, `pre_llm_call`, …); `subagent_stop` nunca vai para worker com timeout; shell `timeout` 60 s (máx. 300); `on_session_open` segura o próximo turno até 5 s ou o timeout configurado. Timeout de gateway hooks: não documentado (fonte: hooks § Plugin Hooks; hooks § Configuration schema; hooks § `on_session_open`).
- **Edição de script de shell hook é confiada silenciosamente** (o allowlist usa a string do comando, não o hash); `hermes hooks doctor` aponta drift de mtime (fonte: hooks § Consent model).
- **`[SILENT]`** só silencia runs bem-sucedidos; falhas sempre entregam. Resposta com outras palavras junto é entregue (fonte: cron § Silent suppression).
- **Delegação não é durável**: `/stop`, `/new`, fechar a sessão ou reiniciar o processo cancela ou deixa órfão o trabalho; processos em background do filho morrem quando ele termina (a menos que `persist_on_release=true` ou `process_manage(action="handoff")`) (fonte: dpat § Constraints; deleg § Handing a process to the parent).
- **Goals**: falha do juiz = `continue` (fail-open), o orçamento de turnos é o backstop; um goal novo durante um run no gateway é rejeitado (precisa de `/stop` antes) (fonte: goals § Fail-open semantics; goals § Mid-run safety (gateway)).
- **Loops** no Desktop/dashboard dependem do backend continuar vivo; loop iniciado na CLI clássica é disparado por aquela CLI (fonte: loops § Commands).

---

## 5. Diagnóstico

| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Job nunca roda | Gateway parado; job `[paused]`/`[completed]`; agendamento errado | `hermes gateway start` / `hermes gateway restart`; `resume`; editar o schedule | `hermes cron status` (heartbeat, último tick, "⚠ Next run … is OVERDUE"); `hermes cron list` (`Overdue:`); `hermes cron doctor` (fonte: cron § How it works; ctrb § Jobs Not Firing) |
| Gateway "vivo" mas nada dispara após update | Código stale: "its cron ticker yields every tick and fires NOTHING" | Reiniciar o gateway | `hermes cron status` (fonte: cint § Stale-code yield) |
| Jobs pulados com o disco cheio/RO | Store não gravável (`ENOSPC`/`EROFS`/`EACCES`) | Liberar espaço/remontar/ajustar permissões (sem restart) | `hermes cron status` "⚠ Cron store is NOT writable"; `hermes doctor` (fonte: cron § Cron store not writable) |
| `last_status: blocked_config` | Preflight: chave do provider, skill não pronta, alvo sem credencial, MCP nunca conectado | Corrigir a config; o próximo run saudável limpa o estado | `hermes cron list` (fonte: cron § Pre-dispatch configuration validation) |
| Funciona com run manual, nunca no automático (hosted) | `last_fire_error`: falha no hand-off para o gateway | `hermes gateway restart` | `hermes cron list` / `doctor` (fonte: cron § Missed scheduled fires) |
| Roda mas nada é entregue | `[SILENT]`; saída vazia; alvo errado/sem token; bot sem permissão; `delivery_failed` | Corrigir o alvo (case-sensitive, ex.: `TELEGRAM_BOT_TOKEN`); o bot precisa ser admin | `hermes cron list` (amarelo `delivery_failed: <reason>`, `last_delivery_error`); `⚠ Delivery UNVERIFIED`; `~/.hermes/cron/output/` (fonte: ctrb § Delivery Failures; cron § Delivery failures are a distinct status; cron § Delivery confirmation) |
| Mostra "finished; delivery is still in progress" | `delivery_queued`, fila ainda não drenada pelo gateway | Manter o gateway rodando | `hermes cron list` (fonte: cint § Queued delivery lifecycle) |
| Roda duas vezes | Run manual extra + agendado (comportamento esperado); catch-up; dois gateways/lock | Matar processos duplicados (`ps aux \| grep hermes`); `--catch-up off` | `hermes cron runs <job>` (linhas `late`, `catch-up`, `missed ×N`) (fonte: cron § Lifecycle actions; ctrb § Check 3: Lock contention; cron § Local missed-run policy) |
| Horário errado | `timezone:` do perfil ou relógio do host; job sem pin | `--timezone <IANA>`; `--timezone ""` para herdar | `date`; `hermes cron list` (mostra a zona pinada) (fonte: ctrb § Check 4; cron § Per-job timezone) |
| Job trava/timeout | Inatividade > `HERMES_CRON_TIMEOUT` (600 s); script > 3600 s | Ajustar as variáveis; `hermes cron cancel` | `hermes cron runs`; `~/.hermes/logs/agent.log`, `errors.log`; `## Error` em `cron/output/<job_id>/` (fonte: ctrb § Job hangs or times out; cron § Run failures (`last_error`)) |
| Falhas repetidas silenciosas | Incidente `alerted` suprime repetições do mesmo erro | `hermes cron incidents`; `failure_repeat_alert_hours: 0` | `hermes cron incidents` (fonte: cron § Failure incidents) |
| "Skill not found" / skill quebrada | Skill não instalada nessa máquina, nome divergente, depende de `clarify`/`messaging` | `hermes skills install <skill-name>` | `hermes skills list` (fonte: ctrb § Skill Loading Failures) |
| Subagente falha | Erro de provider 404/400, auth, schema | Ver o motivo de uma linha; `resume_mode` (`ON_FIX`, …) | Linha `⚠️ Subagent failed — …`; `status` `failed`/`error`/`timeout` (fonte: deleg § Failure Visibility) |
| Subagente "timeout"/"stalled" | Sem progresso por 450 s (1200 s em ferramenta) ou `child_timeout_seconds` | Reduzir a tarefa; checar o provider | `/agents` (`stalling · no progress 450s`); `~/.hermes/logs/subagent-timeout-<subagent_id>-<timestamp>.log` (com zero chamadas de API); `tail -f ~/.hermes/cache/delegation/live/<delegation_id>/task-<n>.log`; campos `timeout_phase`, `last_event_age` (fonte: deleg § Child Timeout; deleg § Stall Detection; deleg § Live Transcripts) |
| Batch recusado | Tamanho > `max_concurrent_children` | Aumentar o limite ou dividir o batch | Erro da ferramenta (fonte: deleg § Batch Mode Details) |
| Gateway hook não dispara | Falta `HOOK.yaml` ou `handler.py`; `events` vazio; esperando no CLI/cron (não carregam); sem restart | Corrigir os arquivos; `hermes gateway restart` | Log `[hooks] Skipping …` (fonte: hooks § Trust model; hooks § How It Works) |
| Shell hook não dispara no gateway/cron | Sem consentimento (gateway/cron nunca perguntam); evento com typo; matcher | Allowlist / `--accept-hooks` / `hooks_auto_accept: true` | Warning com o arquivo de allowlist faltando; `hermes hooks list`, `hermes hooks test <event>`, `hermes hooks doctor` (fonte: hooks § Consent model; hooks § Configuration schema) |
| Plugin hook não age | Assinatura errada (campo inexistente) | Aceitar `**kwargs` | Um WARNING único listando os campos (fonte: hooks § Plugin Hooks) |
| Outbound não chega | Endpoint 3xx (redirect não é seguido), 4xx, fila cheia | Apontar a URL final | `hermes hooks list` (marca `UNSIGNED`); logs (fonte: hooks § Delivery semantics) |

---

## 6. Segurança

- **Scan de prompt injection no cron**: os prompts são escaneados "for prompt-injection and credential-exfiltration patterns at creation and update time". Bloqueia Unicode invisível, tentativas de backdoor SSH e exfiltração óbvia; um `curl` com `Authorization` montado de variável secreta é bloqueado para qualquer host (inclusive `api.github.com`) → usar `gh api ...` ou um script com `terminal.env_passthrough`. Skills anexadas via `--skill` recebem um scan mais frouxo (fonte: cron § Security). O `prompt` de run manual passa pelo mesmo scan (fonte: cron § Manual runs are asynchronous).
- **Saída redigida**: a saída entregue é secret-redacted em todos os canais, mesmo com `security.redact_secrets: false`; parâmetros de URL com nome de credencial não são removidos, e segredos sem formato reconhecível não são detectados; o arquivo em `cron/output/<job_id>/` guarda a resposta original (fonte: cron § Delivery options). `last_error` e incidentes são redigidos (fonte: cron § Run failures; cron § Failure incidents).
- **Scripts de cron**: ambiente sanitizado (`_sanitize_subprocess_env`), sem herdar credenciais de provider; confinados a `$HERMES_HOME/scripts/`; o interpretador é decidido pela extensão (shebang ignorado) (fonte: cron § No-agent mode; cso § Script Rules). Isolamento por perfil das credenciais passthrough (fonte: cron § Giving a script a credential).
- **`base_url` por job**: precisa ter a mesma origem (scheme/host/porta) do endpoint configurado do provider, "so the stored key is only ever sent where you configured it" (fonte: cron § Job storage).
- **Gateway hooks**: importados in-process, com o mesmo acesso do gateway (credenciais, ferramentas); "no sandbox, no first-use prompt, and `HERMES_SAFE_MODE` does not skip this loader". Quem escreve em `~/.hermes/` já executa código (fonte: hooks § Trust model).
- **Shell hooks**: rodam com as credenciais completas do usuário; tratar `hooks:` como config privilegiada; manter os scripts em `~/.hermes/agent-hooks/`; rodar `hermes hooks doctor` depois de puxar config compartilhada (fonte: hooks § Security). O subprocesso roda com o `HERMES_HOME` do perfil; a identidade de worker kanban é removida (fonte: hooks § JSON wire protocol).
- **Plugin hooks**: in-process, sem isolamento; `pre_gateway_dispatch` recebe objetos "Extremely privileged" (`gateway`, `session_store`); vários payloads carregam dados crus (`pre_api_request`) (fonte: hooks § Shipped plugin-hook catalog).
- **Outbound**: sem consentimento; os payloads incluem inputs de ferramentas → usar só endpoints confiáveis e `https://`; usar `secret_env` em vez de `secret:` inline; `HERMES_SAFE_MODE=1` pula o registro (fonte: hooks § Delivery semantics).
- **Delegação e credenciais**: os filhos herdam a API key, a config do provider e o credential pool do pai (fonte: deleg § Key Properties). `profile_routes` compartilha credenciais, credential pool, `SOUL.md` e a política de terminal do perfil listado (fonte: deleg § Profile routes share credentials). O modelo nunca vê os campos de provider/model/key do `model_map` (fonte: deleg § Delegation strategies). Folhas não podem usar `memory`, `send_message` nem `cronjob_manage` (fonte: deleg § Inherited Tool Access). Os transcripts ao vivo redigem credenciais (fonte: deleg § Live Transcripts). Steering pelo gateway só é aceito da sessão dona (fonte: deleg § From the TUI / gateway).
- **Recursão**: cron desabilita o gerenciamento de cron por padrão (fonte: cint § Recursion Guard).

---

## 7. Lacunas e contradições

1. **Linguagem natural no agendamento**: auto diz "Natural language like `daily at 9am` is not supported — use `0 9 * * *` instead" (fonte: auto § Tips), mas cron.md documenta `daily at 7am`, `every day at 9am`, `weekdays at 9am` como suportados (fonte: cron § Natural day/time schedules).
2. **Duração nua (`30m`)**: cron.md: "`30m` → Every 30 minutes (bare durations are recurring)" (fonte: cron § Intervals); ctrb e cso tratam `30m` como one-shot ("If the job fires once and then disappears … (`30m`, `1d` …)"; "`hermes cron create "30m"  # one-shot`") (fonte: ctrb § Check 2; cso § Schedule Syntax); cint lista `30m`, `2h`, `1d` como "Relative delay — One-shot" (fonte: cint § Scheduling Model).
3. **Fuso de timestamps ISO**: ctrb diz que `2025-06-01T09:00:00` é "9:00 AM UTC" e que "Jobs use the local timezone" (fonte: ctrb § Check 2; ctrb § Check 4); cron.md diz que um timestamp sem offset é lido no fuso do job/perfil (fonte: cron § Per-job timezone).
4. **Execução sequencial vs paralela**: ctrb: "The scheduler executes jobs sequentially within each tick" (fonte: ctrb § Too many overlapping jobs); cron.md menciona "the normal parallel pool" e `cron.max_parallel_jobs`; cint diz que scripts vão para um thread pool e não bloqueiam outros jobs (fonte: cron § Running a job inside a project directory; cint § Script-Backed Jobs). O default de `cron.max_parallel_jobs` não está documentado.
5. **`hermes cron run`**: "trigger the job on the next scheduler tick" e "fires on next gateway tick" (fonte: cron § Lifecycle actions; ctrb § Getting More Help) vs "Trigger immediate execution" (fonte: cint § CLI Interface) vs `cronjob(action="run")` "fires the job immediately in the background", com `hermes cron run` caindo para execução síncrona (fonte: cron § Manual runs are asynchronous) vs "exits nonzero for a known synchronous execution failure" (fonte: cron § Admission recovery).
6. **Falha de entrega "silenciosa"**: ctrb diz que um alvo mal configurado "silently drops the response" (fonte: ctrb § Check 1); cron.md diz que é um status distinto (`delivery_failed` + `last_delivery_error`) e que o preflight bloqueia alvos sem credenciais (fonte: cron § Delivery failures are a distinct status).
7. **Toolsets desabilitados em cron**: cron.md/cint citam só o gerenciamento de cron (`cronjob`); ctrb cita `cronjob`, `messaging` e `clarify` (fonte: cron § warning; cint § Recursion Guard; ctrb § Check 3).
8. **CLI dispara cron?** cint: "In CLI mode, cron jobs only fire when `hermes cron` commands are run or during active CLI sessions" (fonte: cint § Gateway Integration); ctrb: "A regular CLI chat session does **not** automatically fire cron jobs" (fonte: ctrb § Check 3).
9. **Espelhamento de entregas**: cint: "Cron deliveries are NOT mirrored into gateway session conversation history" (fonte: cint § Session Isolation); cron.md documenta o opt-in `cron.mirror_delivery` / `attach_to_session` (fonte: cron § Continuable jobs). Compatível só se lido como "por padrão".
10. **`[SILENT]`**: cint fala em "`[SILENT]` prefix"; cron.md diz "contains `[SILENT]`" e, logo depois, que resposta com outras palavras é entregue (fonte: cint § Response Wrapping; cron § Silent suppression).
11. **Default de `deliver`**: auto diz que `origin` é o default (fonte: auto § Delivery Targets); cron.md: `origin` em messaging, `local` na CLI, `inbox` em chats Desktop/Web (fonte: cron § Delivery options; cron § Inbox delivery).
12. **Path de script**: ctrb: "must be an absolute path (or relative to the Hermes config directory)" (fonte: ctrb § Check 2); cron.md/cso: precisa resolver dentro de `$HERMES_HOME/scripts/` (fonte: cron § No-agent mode; cso § Script Rules).
13. **Gateway para scripts**: cso diz que "No running gateway is required at script-run time for bot-token platforms" (fonte: cso § Delivery Targets); cron.md diz que, no worker restart-safe, o envio é feito pelo gateway via fila de entrega (fonte: cron § Restart-safe workers under systemd). Algo ainda precisa dar o tick (gateway ou `hermes cron tick`).
14. **"Runs in" dos shell hooks**: a tabela de topo diz "CLI + Gateway + Desktop/TUI/dashboard chat"; a tabela comparativa diz "CLI + Gateway" (fonte: hooks § Event Hooks; hooks § Comparison at a glance).
15. **`child_role` em `subagent_stop`**: "`None` if the feature isn't enabled" vs `subagent_start` com `"leaf"`/`"orchestrator"` e "`delegate_task` has no `role` parameter" (fonte: hooks § `subagent_stop`; hooks § `subagent_start`; deleg § Depth Limit).
16. **Não documentado**: como configurar o home channel (além das env vars); timeout de gateway hooks; o default de `cron.max_parallel_jobs` e de `require_restart_safe_scope` (implícito `false`); a semântica completa de `monitor_script`/`monitor_url`; a política de aprovação de comandos perigosos dentro de cron (só o efeito de "todas as tool calls recusadas → falha"); limites de custo/tokens específicos de cron; qualquer scan de injeção em prompts de delegação ou de `/loop`.
