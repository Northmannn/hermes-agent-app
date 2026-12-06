# 06 — Segurança: modelo de confiança, aprovações, segredos/credenciais, checkpoints

Extrato do repositório oficial `NousResearch/hermes-agent` (commit a58c96e, 2026-12-03). Caminhos de fonte relativos à raiz do repo. Comandos, chaves, variáveis, caminhos e defaults mantidos literalmente.

Arquivos-fonte lidos integralmente: `website/docs/user-guide/security.md`, `SECURITY.md`, `website/docs/user-guide/secrets/{index,bitwarden,onepassword,command}.md`, `website/docs/guides/secure-hermes-on-a-work-machine.md`, `website/docs/user-guide/features/credential-vault.md`, `website/docs/user-guide/features/credential-pools.md`, `website/docs/user-guide/checkpoints-and-rollback.md`, `website/docs/getting-started/official-domains.md`; `website/docs/developer-guide/egress-internals.md` (lido inteiro, extraídos só modos de falha).

---

## 1. Modelo mental

### 1.1 Modelo de confiança (o que é e o que NÃO é fronteira)

- Hermes é um **agente pessoal single-tenant**. As camadas não têm o mesmo peso. (fonte: `SECURITY.md` § 2. Trust Model)
- **A única fronteira de segurança contra um LLM adversarial é o sistema operacional.** Nada dentro do processo do agente é contenção — nem o gate de aprovação, nem a redação de saída, nem scanners de padrão, nem allowlists de ferramentas. Todo componente in-process que filtra saída do LLM é heurística sobre string influenciada pelo atacante. (fonte: `SECURITY.md` § 2.2 The Boundary: OS-Level Isolation)
- Definições: *Trust envelope* = tudo que o operador concedeu implicitamente ao rodar o Hermes, tipicamente tudo o que a conta do usuário alcança no host. *Input surface* = qualquer canal de conteúdo: input do operador, web, e-mail, mensagens do gateway, leitura de arquivos, respostas MCP, resultados de ferramentas. (fonte: `SECURITY.md` § 2.1 Definitions)
- Duas posturas de isolamento a nível de SO:
  - **Isolamento do terminal backend**: backend não-default roda comandos shell em container/host remoto/sandbox cloud; as file tools (`read_file`, `write_file`, `patch`) também passam por ele. **NÃO confina** o que roda no processo Python do agente: ferramenta de code-execution (subprocesso no host), subprocessos MCP, carregamento de plugins, dispatch de hooks, carregamento de skills. (fonte: `SECURITY.md` § Terminal-backend isolation)
  - **Wrapping do processo inteiro**: toda a árvore de processos dentro de sandbox — via imagem Docker/Compose oficial do Hermes, ou NVIDIA OpenShell. É a postura suportada quando o agente ingere conteúdo de superfícies não controladas (web aberta, e-mail de entrada, canais multiusuário, MCP não confiável) e para deploys de produção/compartilhados. (fonte: `SECURITY.md` § Whole-process wrapping)
  - Rodar backend `local` com superfícies de input não confiáveis, ou esperar que sandbox de terminal contenha caminhos que não passam pelo shell, = **fora da postura suportada**. (fonte: `SECURITY.md` § Whole-process wrapping)
- **Escopo de credenciais**: o ambiente passado a shell, MCP, scripts de cron e filho de code-execution é filtrado (chaves de provider e tokens de gateway removidos). Isso **reduz exfiltração casual; não é contenção** — skills, plugins e hooks rodam no processo e leem tudo, inclusive credenciais em memória. (fonte: `SECURITY.md` § 2.3 Credential Scoping)
- **Heurísticas in-process** (úteis, não fronteiras): approval gate (shell é Turing-completo; denylist é estruturalmente incompleta; pega erros em modo cooperativo, não saída adversarial), redação de saída ("um produtor motivado a derrota"), Skills Guard (ajuda de revisão; skills executam Python arbitrário no import — revisar o código, não só o `SKILL.md`). (fonte: `SECURITY.md` § 2.4 In-Process Heuristics)
- **Plugins** rodam com privilégio total do agente; a fronteira é revisão do operador antes de instalar. (fonte: `SECURITY.md` § 2.5 Plugin Trust Model)
- **Superfícies externas** (adapters de gateway em `plugins/platforms/<name>/` e `gateway/platforms/`, API server, dashboard, endpoints HTTP do kanban, ACP, TUI gateway). Regras: (1) autorização obrigatória em toda superfície que cruza fronteira; (2) **allowlist obrigatória para todo adapter exposto à rede** — adapter que "fail open" sem allowlist é bug em escopo; (3) IDs de sessão são roteamento, não autorização; (4) **dentro do conjunto autorizado todos são igualmente confiáveis** — não há capacidades por chamador; **profiles não são tenants** (`serve`/`dashboard --isolated` é conveniência, não fronteira); (5) bind de superfície local em interface não-loopback (`--host 0.0.0.0`) é decisão break-glass do operador. (fonte: `SECURITY.md` § 2.6 External Surfaces)
- **Fora de escopo como vulnerabilidade**: bypass de heurísticas, prompt injection per se, consequências da postura escolhida (ex.: shell alcançando o host no backend `local`), alcance de profile irmão, settings break-glass (`--insecure`, aprovações desligadas, backend local em produção), skills/plugins da comunidade, **exposição pública sem controles externos** (sem auth/VPN/firewall). (fonte: `SECURITY.md` § 3.2 Out of Scope)
- Reporte: GitHub Security Advisories ou `security@nousresearch.com`; sem bug bounty; janela de 90 dias. (fonte: `SECURITY.md` § 1. Reporting a Vulnerability; § 5. Disclosure)

### 1.2 Camadas de defesa (docs de usuário)

`security.md` enumera **oito camadas**: (1) autorização de usuários (allowlists, DM pairing); (2) aprovação de comandos perigosos; (3) segurança de escrita de arquivos (denylist + sandbox opcional para `write_file`/`patch`); (4) isolamento por container (Docker/Modal, plugin Singularity); (5) filtragem de credenciais para MCP; (6) varredura de context files contra prompt injection; (7) isolamento entre sessões (+ paths do cron endurecidos contra path traversal); (8) sanitização de input (diretórios de trabalho validados contra allowlist). (fonte: `website/docs/user-guide/security.md` § Overview)

Camadas adicionais documentadas em outros pontos:
- **Hardline blocklist** (piso sempre ativo, abaixo do `--yolo`). (fonte: `security.md` § Hardline Blocklist (Always-On Floor))
- **`approvals.deny`** — regras de negação do usuário, avaliadas antes de YOLO/`mode: off`. (fonte: `security.md` § User-Defined Deny Rules)
- **Guarda de ciclo de vida do gateway supervisionado** (não-sobrescrevível). (fonte: `security.md` § Supervised-gateway lifecycle restriction)
- **Redação de segredos**: `security.redact_secrets` ligado por padrão — padrões tipo chave/token/senha em saída de ferramentas são redigidos antes de entrar no contexto e nos logs. (fonte: `website/docs/guides/secure-hermes-on-a-work-machine.md` § What the Defaults Already Protect). Erros de ferramentas MCP também são sanitizados (`ghp_...`, `sk-...`, Bearer, `token=`, `key=`, `API_KEY=`, `password=`, `secret=` → `[REDACTED]`). (fonte: `security.md` § Credential Redaction)
- **SSRF**, **website blocklist**, checagens de conteúdo (curl com segredo no body, Unicode invisível/bidi). (fonte: `security.md` § SSRF Protection; § Website Access Policy; § Content-Level Command Checks)
- **Advisory scanner de supply-chain** (`hermes doctor`). (fonte: `security.md` § Supply-chain advisory checking)
- **Credential vault** (logins de sites, o modelo nunca vê a senha). (fonte: `website/docs/user-guide/features/credential-vault.md`)
- **Checkpoints/`/rollback`** — camada de "desfazer", opt-in. (fonte: `secure-hermes-on-a-work-machine.md` § The Undo Layer)
- Sem telemetria; chamadas só ao provider LLM configurado; dados em `~/.hermes/`. (fonte: `secure-hermes-on-a-work-machine.md` § What the Defaults Already Protect)

### 1.3 Ordem de avaliação de um comando de terminal (inferida apenas do texto)

hardline blocklist ("trips before the approval layer") → `approvals.deny` ("before `--yolo`, `/yolo`, and `approvals.mode: off` are consulted"; "apply to all terminal backends, including isolated containers, before any backend-specific approval shortcut") → bypass de container (docker/modal/daytona/vercel_sandbox/plugins pulam a checagem de perigo) → YOLO/`mode: off` → `command_allowlist` → `approvals.mode`/`cron_mode`/`single_query_mode`/`unattended_mode`. (fonte: `security.md` § Hardline Blocklist; § User-Defined Deny Rules; § What Triggers Approval (info Container bypass); § Permanent Allowlist). Ordem exata entre allowlist e modos: não documentada explicitamente.

---

## 2. Procedimentos

### 2.1 Travar quem fala com o gateway

1. Ordem de checagem de `_is_user_authorized()`: (1) allow-all por plataforma (ex.: `DISCORD_ALLOW_ALL_USERS=true`); (2) lista aprovada por DM pairing; (3) allowlists por plataforma (`TELEGRAM_ALLOWED_USERS=...`); (4) allowlist global `GATEWAY_ALLOWED_USERS`; (5) allow-all global `GATEWAY_ALLOW_ALL_USERS=true`; (6) **default: negar**. (fonte: `security.md` § Authorization Check Order)
2. Definir IDs, separados por vírgula, em `~/.hermes/.env`:
   ```bash
   TELEGRAM_ALLOWED_USERS=123456789,987654321
   DISCORD_ALLOWED_USERS=111222333444555666
   WHATSAPP_ALLOWED_USERS=15551234567
   SLACK_ALLOWED_USERS=U01ABC123
   GATEWAY_ALLOWED_USERS=123456789
   ```
   (fonte: `security.md` § Platform Allowlists)
3. Sem nenhuma allowlist e sem `GATEWAY_ALLOW_ALL_USERS`, **todos são negados** e o gateway loga no startup: `No user allowlists configured. All unauthorized users will be denied.` (fonte: `security.md` § Platform Allowlists (warning))
4. **DM pairing** (alternativa a IDs fixos): usuário desconhecido manda DM → bot responde com código de 8 caracteres → dono roda `hermes pairing approve <platform> <code>` → usuário aprovado permanentemente naquela plataforma. Comandos:
   ```bash
   hermes pairing list
   hermes pairing approve telegram ABC12DEF
   hermes pairing revoke telegram 123456789
   hermes pairing clear-pending
   ```
   (fonte: `security.md` § DM Pairing System)
5. Comportamento para DMs não autorizadas em `~/.hermes/config.yaml`:
   ```yaml
   unauthorized_dm_behavior: pair
   whatsapp:
     unauthorized_dm_behavior: ignore
   ```
   `pair` (default em plataformas de chat), `ignore` (descarta em silêncio), `decline` (uma recusa educada, depois ignora o remetente por 24 h; texto em `unauthorized_dm_decline_message`). E-mail default `ignore` salvo `platforms.email.unauthorized_dm_behavior: pair`. Seções de plataforma sobrescrevem o global. (fonte: `security.md` § DM Pairing System)
6. **Docker**: rodar pairing como usuário `hermes` (uid 10000):
   ```bash
   docker exec -u hermes hermes-agent hermes pairing approve telegram ABC12DEF
   ```
   (fonte: `security.md` § DM Pairing System (tip Docker users))
7. Admins de slash commands: `allow_admin_from` (DM) / `group_allow_admin_from` (grupo); permissões por usuário: `user_allowed_commands` / `group_user_allowed_commands`. Sem admins configurados, todo usuário permitido conta como admin (para `/yolo`). (fonte: `security.md` § YOLO Mode; § Who can answer an approval in a shared chat)
8. Restringir quem responde aprovações em chats compartilhados:
   ```yaml
   approvals:
     approvers: []            # requester + ids listados + admins do escopo
     # approvers: ["U024BE7LH", "123456789"]
   ```
   Para sala Matrix com outro bot: `approvers: ["@operator:example.org"]` + `approvers_only: true`. (fonte: `security.md` § Who can answer an approval in a shared chat (`approvals.approvers`))

### 2.2 Configurar modo de aprovação

1. Em `~/.hermes/config.yaml`:
   ```yaml
   approvals:
     mode: smart                     # smart | manual | off
     timeout: 300
     cron_mode: deny                 # deny | approve
     single_query_mode: deny         # deny | approve
     unattended_mode: deny           # deny | approve
     mcp_reload_confirm: true
     destructive_slash_confirm: true
   ```
   (fonte: `security.md` § Approval Modes)
2. Para máquina compartilhada/de trabalho: `mode: manual`. (fonte: `secure-hermes-on-a-work-machine.md` § Switch approvals to manual)
3. Regras "nunca rodar" (sobrevivem a `/yolo`): sempre com aspas.
   ```yaml
   approvals:
     deny:
       - "git push --force*"
       - "*curl*|*sh*"
       - "dd if=* of=/dev/*"
   ```
   Efeito imediato (cache de config por mtime), sem restart. (fonte: `security.md` § User-Defined Deny Rules (`approvals.deny`))
4. Revisar/limpar allowlist permanente: `hermes config edit`. **Reiniciar** depois de remover padrão por segurança. (fonte: `security.md` § Permanent Allowlist)
5. Minerar histórico para propor allowlist (nunca aplica sozinho):
   ```bash
   hermes approvals suggest
   hermes approvals suggest --apply 1,3
   hermes approvals suggest --json
   ```
   Flags: `--days N` (default 90), `--min-count N` (default 2), `--limit N`, `--db PATH`. Lê `~/.hermes/state.db`. (fonte: `security.md` § Mining Approval History)
6. Liberar a um job não assistido uma escrita remota (merge/push em main etc.): adicionar a *rule key* mostrada na recusa (ex.: `git push to main/master (default branch)`) a `command_allowlist`, ou pôr o modo do contexto em `approve`. (fonte: `security.md` § Remote repository writes with nobody present)

### 2.3 Fonte de segredos

**Bitwarden Secrets Manager**
1. No web app: Secrets Manager → Project → secrets cujo **Name** = nome da env var (`OPENROUTER_API_KEY`, …) → Machine account com Read no projeto → Access token (começa com `0.`, não recuperável depois). (fonte: `website/docs/user-guide/secrets/bitwarden.md` § 1. Create a machine account and access token)
2. `hermes secrets bitwarden setup` (instala `bws` via PM se faltar, pede token → `.env` como `BWS_ACCESS_TOKEN`, região → `secrets.bitwarden.server_url`, projeto → `secrets.bitwarden.project_id`, test-fetch, `enabled: true`). Não interativo:
   ```bash
   hermes secrets bitwarden setup --access-token "$BWS_ACCESS_TOKEN" --server-url https://vault.bitwarden.eu --project-id <project-uuid>
   ```
3. Confirmar: `hermes secrets bitwarden status`; dry-run: `hermes secrets bitwarden sync`. (fonte: `bitwarden.md` § 2. Run the wizard; § 3. Confirm; § CLI)
4. Rotação de token: `hermes secrets bitwarden token` (valida antes de gravar; token rejeitado deixa `.env` intacto). (fonte: `bitwarden.md` § Rotating an expired or revoked token)

**1Password**
1. Instalar/autenticar `op`; verificar `op whoami`. (fonte: `secrets/onepassword.md` § 1. Install and sign in to `op`)
2. `hermes secrets onepassword setup` (ou `--account my.1password.com --token-env OP_SERVICE_ACCOUNT_TOKEN --token "$OP_SERVICE_ACCOUNT_TOKEN"`). (fonte: `onepassword.md` § 2. Enable the integration)
3. Mapear: `hermes secrets onepassword set OPENAI_API_KEY "op://Private/OpenAI/api key"`. (fonte: `onepassword.md` § 3. Map your credentials)
4. `hermes secrets onepassword sync` / `status`. (fonte: `onepassword.md` § 4. Preview and confirm)
5. Token de service account para processos não interativos (cron, subprocessos, Docker, launchd): (a) em `~/.hermes/.env` (recomendado), (b) em `~/.hermes/.op.env` (`chmod 600`; carregado depois de `.env`, nunca sobrescreve), (c) systemd `EnvironmentFile=-/home/youruser/.hermes/.op.env`. Sessão só em shell interativo (`op signin`, `OP_SESSION_*` no `.bashrc`) **não** é herdada por cron/subprocessos. (fonte: `onepassword.md` § Bootstrap token)

**Command helper**
```yaml
secrets:
  command:
    enabled: true
    command: "cat /run/user/1000/hermes-secrets.env"
```
Roda uma vez via `/bin/sh -c` após `.env`; stdout deve ser linhas `KEY=VALUE`; configurar no `config.yaml`, nunca no `.env`; deve ser rápido e não interativo (timeout 3 s). POSIX-only. (fonte: `secrets/command.md` § How it works; § Config; § Security model)

**Múltiplas fontes**: precedência — (1) `.env`/shell vence salvo `override_existing: true` (Bitwarden default true); (2) fontes mapeadas (`env:` map) vencem fontes bulk; (3) primeira fonte vence (ordem de `secrets.sources`), com warning no startup. Ninguém sobrescreve o bootstrap token de outra fonte. `secrets.preserve_existing: [FEISHU_APP_SECRET, TELEGRAM_BOT_TOKEN]` protege valores por profile; alias de profile (`FOO_<PROFILE>` → `FOO`, sufixos `*_API_KEY`, `*_TOKEN`, `*_SECRET`, `*_KEY`, `*_PASSWORD`), desligável com `secrets.profile_alias: false`. (fonte: `secrets/index.md` § Multiple sources at once; § Profiles and shared vaults)

**Passar segredo a filhos**: declarar em `terminal.env_passthrough` (ou `required_environment_variables` de skill); credenciais de provider não podem ser declaradas. Arquivos: `terminal.credential_files` (relativos a `~/.hermes/`, montados em `/root/.hermes/` read-only no Docker). MCP: declarar no `env` do servidor, ex. `OPENAI_API_KEY: "${OPENAI_API_KEY}"`. (fonte: `secrets/index.md` § Secrets in child processes; `security.md` § Environment Variable Passthrough; § Credential File Passthrough; § MCP Credential Handling)

### 2.4 Credential pools

1. Chave já no `.env` = pool de 1 chave auto-descoberto. Adicionar:
   ```bash
   hermes auth add openrouter --api-key sk-or-v1-your-second-key
   hermes auth add openrouter --type oauth
   hermes auth add anthropic --type api-key --api-key sk-ant-api03-your-second-key
   hermes auth add anthropic --type oauth
   ```
2. Ver: `hermes auth list` (`←` = credencial atual; `id=`; `priority=`). Wizard: `hermes auth`. (fonte: `credential-pools.md` § Quick Start; § Interactive Management)
3. Alternativa sem `auth.json`: variáveis numeradas `NVIDIA_API_KEY_2`, `_3`… (descoberta para no primeiro número faltante). (fonte: `credential-pools.md` § Several keys from the environment)
4. Estratégia: `credential_pool_strategies: {openrouter: round_robin, anthropic: least_used}` no `config.yaml`. (fonte: `credential-pools.md` § Rotation Strategies)
5. Rebaixar credencial saudável: `hermes auth priority openai-codex 1 99`. (fonte: `credential-pools.md` § Demoting a healthy credential)
6. Para Claude Code/Codex CLI rodando ao lado: `auth.adopt_external_logins: false` e logins próprios via `hermes auth add anthropic` / `hermes auth add openai-codex`. (fonte: `security.md` § Borrowed CLI logins)

### 2.5 Credential vault (logins de sites)

"Nada a configurar": na primeira página de login sem credencial, prompt mascarado; depois preenchimento automático. CLI: `hermes vault list`, `hermes vault add`, `hermes vault rm <handle>`, `hermes vault sources`, `hermes vault key`. Itens em `~/.hermes/vault/` (por profile). Desabilitar gerenciador detectado: `hermes vault sources --disable bitwarden`. Chave para keychain do SO: `hermes vault key migrate --to keychain` (volta: `--to file`); config `vault.key_storage: file|keychain`. (fonte: `credential-vault.md` § Managing what's saved; § Where the vault key is kept; § Already using 1Password or Bitwarden?)

### 2.6 Checkpoints e rollback

1. Ativar: `hermes chat --checkpoints` (sessão) ou `checkpoints: {enabled: true}` (global). (fonte: `checkpoints-and-rollback.md` § intro)
2. Na sessão: `/rollback` (listar) → `/rollback diff <N>` (preview) → `/rollback <N>` (restaura arquivos do agente, preserva edições manuais, desfaz último turno) / `/rollback <N> --all` (sobrescreve edições manuais) / `/rollback <N> <file>`. (fonte: `checkpoints-and-rollback.md` § Quick Reference)
3. Fora da sessão: `hermes checkpoints` / `status` / `list`, `hermes checkpoints prune [--retention-days 3 --max-size-mb 200]`, `hermes checkpoints clear`, `hermes checkpoints clear-legacy`. (fonte: `checkpoints-and-rollback.md` § Quick Reference; § Inspecting the Store from the Shell)
4. Boas práticas: usar `/rollback diff` antes; `/rollback` em vez de `git reset` para desfazer só mudanças do agente; combinar com git worktrees. (fonte: `checkpoints-and-rollback.md` § Best Practices)

### 2.7 Endurecer deploy homelab

Checklist oficial do gateway: (1) allowlists explícitas, nunca `GATEWAY_ALLOW_ALL_USERS=true` em produção; (2) `terminal.backend: docker`; (3) limites de CPU/memória/disco; (4) chaves em `~/.hermes/.env` com permissões corretas (`chmod 600 ~/.hermes/.env`); (5) DM pairing; (6) auditar `command_allowlist`; (7) definir `terminal.cwd`; (8) **nunca rodar o gateway como root**; (9) monitorar `~/.hermes/logs/`; (10) `hermes update` regularmente. (fonte: `security.md` § Gateway Deployment Checklist; § Securing API Keys)

Config cautelosa sugerida:
```yaml
approvals:
  mode: manual
  timeout: 300
  deny:
    - "git push --force*"
    - "*curl*|*sh*"
    - "dd if=* of=/dev/*"
security:
  redact_secrets: true
checkpoints:
  enabled: true
terminal:
  backend: docker
  docker_forward_env: []
```
+ opcional em `~/.hermes/.env`: `HERMES_WRITE_SAFE_ROOT=/path/to/project:/home/you/.hermes`. (fonte: `secure-hermes-on-a-work-machine.md` § A Cautious Starting Config). **Atenção**: com backend `docker` os checkpoints não são tirados (ver §4).

Isolamento de rede: gateway em máquina/VM separada com `terminal.backend: ssh` e `TERMINAL_SSH_HOST`, `TERMINAL_SSH_USER`, `TERMINAL_SSH_KEY` no `.env` (não no `config.yaml`, para não vazar em exports de profile). (fonte: `security.md` § Network Isolation)

Hardening de `SECURITY.md`: casar isolamento com confiança do conteúdo ingerido; usuário não-root (imagem oficial já faz); credenciais no arquivo de credenciais com permissões restritas, nunca no config principal nem em VCS; **não expor gateway/API à internet sem VPN, Tailscale ou firewall**; allowlist para todo adapter de rede; revisar skills/plugins (ler o Python). (fonte: `SECURITY.md` § 4. Deployment Hardening)

LAN do homelab (Ollama local, `home.arpa`): exige `security.allow_private_urls: true` — fronteira deliberada; gateways públicos devem deixar off. Proxy TUN fake-ip: `security.fake_ip_ranges: [198.18.0.0/15]`. (fonte: `security.md` § Intentionally allowing private URLs; § Local proxy fake-ip ranges)

Desligar instalações sob demanda: `hermes config set security.allow_lazy_installs false` (imagem Docker oficial já desliga via política interna). (fonte: `security.md` § Lazy install of optional dependencies)

Instalar só de fontes oficiais: `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash`; imagem Docker só `nousresearch/hermes-agent`; GitHub só `NousResearch/hermes-agent`. (fonte: `website/docs/getting-started/official-domains.md` § Official sources; § Installing from an official source)

---

## 3. Parâmetros

### 3.1 `approvals.*` (`~/.hermes/config.yaml`)

| Chave | Default | Valores | Efeito |
|---|---|---|---|
| `approvals.mode` | `smart` | `smart` \| `manual` \| `off` | `smart`: LLM auxiliar avalia; baixo risco auto-aprovado (só aquele comando), perigoso auto-negado, incerto → prompt. `osascript` destrutivo sempre prompt. `manual`: sempre pergunta. `off`: = `--yolo` |
| `approvals.timeout` | `300` | segundos | Espera por resposta; expirado = negado (fail-closed) |
| `approvals.discord_prompt_timeout` | `300` | segundos, mínimo 30 | Tempo em que botões do Discord ficam clicáveis |
| `approvals.cron_mode` | `deny` | `deny` \| `approve` | Cron headless ao cair em comando perigoso |
| `approvals.single_query_mode` | `deny` | `deny` \| `approve` | `hermes chat -q` |
| `approvals.unattended_mode` | `deny` | `deny` \| `approve` | webhook, msgraph_webhook, api_server; turnos iniciados pelo próprio Hermes (wake de Kanban, notificação de processo em background, resultado de delegação async) |
| `approvals.approvers` | `["*"]` | `["*"]`, `[]`, lista de ids | Quem responde aprovação em chat de mensageria |
| `approvals.approvers_only` | `false` | bool | Requester não é confiável automaticamente; só ids listados/admins aprovam; negar continua aberto a membros |
| `approvals.mcp_reload_confirm` | `true` | bool | `/reload mcp` pergunta (Always Approve vira `false`) |
| `approvals.destructive_slash_confirm` | `true` | bool | `/clear`, `/new`, `/reset`, `/undo` pedem confirmação |
| `approvals.deny` | lista vazia | globs fnmatch (case-insensitive) | Bloqueio incondicional, antes de YOLO/`off`, em todos os backends |
| `command_allowlist` | — | lista de strings: texto exato, glob, ou rule key | Auto-aprovação silenciosa permanente; rule keys valem até em contextos `deny` |

(fonte: `security.md` § Approval Modes; § User-Defined Deny Rules; § Permanent Allowlist)

### 3.2 Variáveis de ambiente de segurança

| Var | Default | Efeito |
|---|---|---|
| `HERMES_YOLO_MODE` | não setada | `=1` ativa YOLO para as sessões do processo (fonte: `security.md` § YOLO Mode) |
| `HERMES_EXEC_ASK` | — | "automatically set when running the gateway" =1; semântica não documentada (fonte: `security.md` § Approval Flow (Gateway/Messaging)) |
| `HERMES_TUI_NO_CONFIRM` | — | `=1` pula o modal de `/clear`/`/new`/`/reset` na TUI (fonte: `security.md` § Approval Modes) |
| `HERMES_SUPERVISED_CHILD` | exportado pelos launchers | Ativa a guarda de ciclo de vida do gateway (fonte: `security.md` § Supervised-gateway lifecycle restriction) |
| `HERMES_WRITE_SAFE_ROOT` | não setada (imagem Docker: `/opt/data`) | Restringe `write_file`/`patch` a prefixos (`:` Unix, `;` Windows) (fonte: `security.md` § HERMES_WRITE_SAFE_ROOT) |
| `<PLATAFORMA>_ALLOWED_USERS` (`TELEGRAM_`, `DISCORD_`, `WHATSAPP_`, `SLACK_`) | vazio | Allowlist por plataforma |
| `GATEWAY_ALLOWED_USERS` | vazio | Allowlist global |
| `<PLATAFORMA>_ALLOW_ALL_USERS` (ex. `DISCORD_ALLOW_ALL_USERS`) | não setada | **Abre** a plataforma a todos |
| `GATEWAY_ALLOW_ALL_USERS` | não setada | **Abre** todas as plataformas; também via `gateway.allow_all_users: true` / `allow_all_users: true` no config (env explícita vence) |
| `MATRIX_APPROVAL_REQUIRE_SENDER` | ligado | Matrix: só o remetente aprova (exceto exec com aprovação independente) |
| `HERMES_ALLOW_PRIVATE_URLS` | — | Equivalente env de `allow_private_urls` (lido só se managed scope não fixa) |
| `TERMINAL_SSH_HOST` / `_USER` / `_KEY` | — | Backend ssh |
| `BWS_ACCESS_TOKEN` | — | Bootstrap Bitwarden (removido de todos os filhos do agente) |
| `OP_SERVICE_ACCOUNT_TOKEN` | — | Bootstrap 1Password (removido dos filhos) |
| `HERMES_CA_BUNDLE` | — | Só fluxo de login Nous Portal; `HERMES_SKIP_SSL_GUARD` sem efeito |

(fontes: `security.md` § Platform Allowlists; § Who can answer…; § Intentionally allowing private URLs; § Network Isolation; § TLS certificate trust; `bitwarden.md` § Security notes; `onepassword.md` § Security notes)

### 3.3 Gateway / pairing

| Chave | Default | Valores | Efeito |
|---|---|---|---|
| `unauthorized_dm_behavior` (global e por plataforma) | `pair` (chat); e-mail `ignore` | `pair` \| `ignore` \| `decline` | Tratamento de DM não autorizada |
| `unauthorized_dm_decline_message` | texto "I can only chat with my owner" | string | Texto do `decline` |
| `allow_admin_from` / `group_allow_admin_from` | — | ids | Admins DM / grupo |
| `user_allowed_commands` / `group_user_allowed_commands` | — | comandos | Comandos por usuário (`approve`, `deny`, `yolo`…) |
| `group_sessions_per_user` | — | bool | `false` = sessão de grupo compartilhada (YOLO recusado) |

Pairing: código 8 chars (alfabeto de 32 sem 0/O/1/I), `secrets.choice()`, TTL 1 h, 1 pedido/usuário/10 min, máx. 3 pendentes/plataforma, 5 falhas → lockout 1 h, arquivos `chmod 0600`, códigos nunca logados. Armazenamento: `~/.hermes/pairing/{platform}-pending.json`, `{platform}-approved.json`, `_rate_limits.json`. (fonte: `security.md` § DM Pairing System; § YOLO Mode)

### 3.4 `security.*`, `terminal.*`, `auth.*`

| Chave | Default | Efeito |
|---|---|---|
| `security.redact_secrets` | `true` | Redação de saída de ferramentas (fonte: `secure-hermes-on-a-work-machine.md` § What the Defaults Already Protect) |
| `security.website_blocklist.enabled` / `.domains` / `.shared_files` | — | Bloqueio de domínios em `web_extract`, browser, `vision_analyze`, `video_analyze`, downloads do skills hub; **não** em `web_search` |
| `security.allow_private_urls` | `false` | Libera RFC1918/loopback/link-local/CGNAT (metadata cloud continua bloqueado) |
| `browser.allow_private_urls` | — | Switch próprio dos browsers cloud/CDP |
| `browser.auto_local_for_private_urls` | `true` | URL privada abre em Chromium sidecar local no host |
| `security.fake_ip_ranges` | vazio | Isenta blocos fake-ip do proxy local |
| `security.allow_lazy_installs` | (true implícito; imagem Docker desliga) | Instalações sob demanda de extras |
| `security.acked_advisories` | — | Advisories reconhecidos via `hermes doctor --ack <id>` |
| `terminal.backend` | (`local` é o default implícito em `SECURITY.md`) | `local`, `ssh`, `docker`, `modal`, `daytona`, `vercel_sandbox`, plugins `singularity`/`sprites` |
| `terminal.docker_image` | exemplo `nousresearch/hermes-sandbox:desktop` | Imagem sandbox |
| `terminal.docker_forward_env` | `[]` | Vars injetadas no container (legíveis/exfiltráveis) |
| `terminal.container_cpu` / `container_memory` / `container_disk` / `container_persistent` | `1` / `5120` MB / `51200` MB / `true` | Limites e persistência (`~/.hermes/sandboxes/docker/<task_id>/`) |
| `terminal.env_passthrough` | — | Vars repassadas a `terminal`, `execute_code`, cron `no_agent` |
| `terminal.credential_files` | — | Arquivos montados ro |
| `terminal.cwd` | — | Diretório de trabalho (não usar dir sensível) |
| `auth.adopt_external_logins` | `true` | Adotar `~/.codex/auth.json` / `~/.claude/.credentials.json` |
| `auth.codex_login_flow` | — | `browser` torna PKCE em `localhost:1455` o default |
| `display.file_mutation_verifier` | on | Rodapé verificador de mutação de arquivo |
| `plugins.isolation: host` / `plugins.host.launcher` | — | Plugins fora do processo / em sandbox |

(fonte: `security.md` § Website Access Policy; § SSRF Protection; § What `allow_private_urls` covers; § Resource Limits; § Filesystem Persistence; § Environment Variable Passthrough; § Borrowed CLI logins; § File Write Safety; `credential-pools.md` § CLI Commands; `credential-vault.md` § Who can get at the vault)

Flags de hardening do Docker (`_BASE_SECURITY_ARGS`): `--cap-drop ALL`, `--cap-add DAC_OVERRIDE/CHOWN/FOWNER`, `--security-opt no-new-privileges`, `--pids-limit 256`, `--tmpfs /tmp:rw,nosuid,size=512m`, `--tmpfs /var/tmp:rw,noexec,nosuid,size=256m`; `SETUID`/`SETGID` só condicionalmente. (fonte: `security.md` § Docker Security Flags)

### 3.5 Segredos

| Chave | Default | Efeito |
|---|---|---|
| `secrets.sources` | — | Ordem explícita das fontes |
| `secrets.preserve_existing` | — | Vars cujo valor `.env`/shell sempre vence |
| `secrets.profile_alias` | `true` | Alias `FOO_<PROFILE>` → `FOO` |
| `secrets.bitwarden.enabled` | `false` | Master switch |
| `secrets.bitwarden.access_token_env` | `BWS_ACCESS_TOKEN` | Nome da var do bootstrap |
| `secrets.bitwarden.project_id` | `""` | UUID (rejeitado se não for UUID) |
| `secrets.bitwarden.server_url` | `""` (US Cloud) | Deve ser `https://` (exceto localhost) |
| `secrets.bitwarden.cache_ttl_seconds` | `300` | `0` desliga reuso |
| `secrets.bitwarden.encrypted_cache.enabled` | `false` | Cache AES-GCM em `~/.hermes/bws_cache.enc.json` |
| `secrets.bitwarden.encrypted_cache.max_stale_seconds` | `0` | Idade máxima do cache stale após falha de rede/timeout/429/5xx (nunca após falha de auth) |
| `secrets.bitwarden.override_existing` | `true` | Bitwarden sobrescreve env |
| `secrets.bitwarden.auto_install` | `true` | Instala `bws` via PM |
| `secrets.onepassword.enabled` | `false` | Master switch |
| `secrets.onepassword.env` | `{}` | Mapa var → `op://vault/item/field` |
| `secrets.onepassword.account` | `""` | `op read --account` |
| `secrets.onepassword.service_account_token_env` | `OP_SERVICE_ACCOUNT_TOKEN` | Var do token |
| `secrets.onepassword.binary_path` | `""` | Caminho absoluto; não consulta `PATH` |
| `secrets.onepassword.cache_ttl_seconds` | `300` | `0` desliga cache em memória e em disco (`op_cache.json`, `0600`) |
| `secrets.onepassword.override_existing` | `true` | 1Password sobrescreve env |
| `secrets.command.enabled` | `false` | Master switch |
| `secrets.command.command` | `""` | Rodado via `/bin/sh -c` |
| `secrets.command.helper_timeout_seconds` | `3` | Timeout duro |
| `secrets.command.override_existing` | `false` | Helper sobrescreve env |
| `vault.key_storage` | `file` | `file` \| `keychain` |
| `vault.onepassword.enabled` / `vault.bitwarden.enabled` | ligado quando instalado | Opt-out de gerenciador detectado no vault de logins |
| `credential_pool_strategies.<provider>` | `fill_first` | `fill_first` \| `round_robin` \| `least_used` \| `random` |

(fonte: `secrets/index.md`; `secrets/bitwarden.md` § Configuration; `secrets/onepassword.md` § Configuration; `secrets/command.md` § Config; `credential-vault.md` § Where the vault key is kept; § Headless sessions; `credential-pools.md` § Rotation Strategies)

### 3.6 Checkpoints

| Chave | Default | Efeito |
|---|---|---|
| `checkpoints.enabled` | `false` | Master switch (opt-in desde v2) |
| `checkpoints.max_snapshots` | `20` | Por projeto |
| `checkpoints.max_total_size_mb` | `500` | Teto do store; descarta commits mais antigos |
| `checkpoints.max_file_size_mb` | `10` | Pula arquivos maiores |
| `checkpoints.auto_prune` | `true` | Varredura em background no tick do **gateway** (CLI nunca roda) |
| `checkpoints.retention_days` | `7` | Apaga entradas de projeto com `last_touch` mais antigo |
| `checkpoints.min_interval_hours` | `24` | Frequência máxima do auto-prune (marcador `.last_prune`) |

(fonte: `checkpoints-and-rollback.md` § Configuration)

### 3.7 Pool — cooldowns

| Erro | Comportamento | Cooldown |
|---|---|---|
| 429 | Retry 1x na mesma chave; 2º 429 rotaciona; usage-limit/plan-window `rejected` rotaciona já | reset informado / 1 h (allowance) / throttle 30 s→2 min→5 min |
| 402 | Rotaciona imediatamente | 1 h |
| 401 | Tenta refresh OAuth; rotaciona se falhar | 5 min |
| 400 entitlement Codex | Bench só daquele modelo | até `hermes auth reset` ou re-login |
| Todas esgotadas | `fallback_model` se configurado | — |

Única chave do pool nunca fica fora por throttle > 60 s; cooldown por modelo ≤ 8 dias (429) / ≤ 32 dias (allowance). (fonte: `credential-pools.md` § Error Recovery; § How long a rate-limited key sits out)

---

## 4. Armadilhas e avisos

### 4.1 Settings que abrem acesso silenciosamente
- `GATEWAY_ALLOW_ALL_USERS=true` ("use with extreme caution") e `<PLAT>_ALLOW_ALL_USERS=true` ("use with caution") — são checados **antes/ao lado** das allowlists (allow-all por plataforma é o passo 1). (fonte: `security.md` § Authorization Check Order; § Platform Allowlists)
- `gateway.allow_all_users: true` ou `allow_all_users: true` no `config.yaml` é **ponte** para `GATEWAY_ALLOW_ALL_USERS` no startup (o gateway loga warning citando `config.yaml`). Em gateway multi-profile, profile secundário usa o próprio `.env`. (fonte: `security.md` § Platform Allowlists)
- `command_allowlist`: padrões "silently approved in all future sessions"; rule keys liberam até em cron/`-q`/webhook com `deny`. Remover padrão não vale para sessão já rodando até reiniciar. (fonte: `security.md` § Permanent Allowlist (caution))
- `approvals.approvers: ["*"]` (default): qualquer membro admitido aprova comando de outro. (fonte: `security.md` § Who can answer an approval…)
- `security.allow_private_urls: true`: agente roda URLs prompt-injetadas contra a LAN. (fonte: `security.md` § Intentionally allowing private URLs)
- `browser.auto_local_for_private_urls: true` (default): com provider de browser cloud, URLs privadas **abrem** num Chromium local no host — em instalações hospedadas (Docker, VPS) o sidecar vê os serviços loopback e a LAN do host. (fonte: `security.md` § What `allow_private_urls` covers, and what it doesn't)
- `terminal`: `curl http://localhost` **não tem guarda de URL**. (fonte: idem)
- `terminal.docker_forward_env`: vars injetadas podem ser lidas e exfiltradas. (fonte: `security.md` § Filesystem Persistence (warning))
- Gateway event hooks em `<profile home>/hooks/<name>/` carregam **só por existirem** (sem `plugins.enabled`, sem prompt; `HERMES_SAFE_MODE` não pula), in-process com privilégios do gateway; `hooks/` não está na denylist de escrita. (fonte: `security.md` § Trusted-by-placement extension points)
- `hermes profile install <git-url>` / `hermes profile update` copiam `SOUL.md` de terceiros sem scan nem aprovação (mas se `distribution.yaml` é dono do arquivo, hit do scanner bloqueia). (fonte: `security.md` § Context File Injection Protection)
- `ssl_verify: false` em custom provider desliga verificação de certificado — inseguro em redes não confiáveis. (fonte: `security.md` § TLS certificate trust)

### 4.2 YOLO / auto-approve
- Ativação: `hermes --yolo`, `hermes chat --yolo`, `/yolo` (toggle), `HERMES_YOLO_MODE=1`, ou `approvals.mode: off`. Desliga **todas** as checagens exceto hardline (e `approvals.deny`). (fonte: `security.md` § YOLO Mode (danger))
- `/yolo` **persiste com a sessão** — sobrevive a restart do gateway; em mensageria `/new` e `/resume` voltam aprovações. (fonte: `security.md` § YOLO Mode)
- Em mensageria, ligar YOLO exige admin e chat só seu; recusado em chats compartilhados. **Sem admins configurados, todo usuário permitido conta como admin.** Desligar não tem checagem de admin. (fonte: idem)
- Escopo: `/yolo` → só aquele chat; `--yolo`/`HERMES_YOLO_MODE` → sessões do processo; `approvals.mode: off` → todo chat e cron do profile. (fonte: idem)
- YOLO e `mode: off` também pulam o prompt de MCP `trust: untrusted` (escrita sem perguntar). **Não** pulam: `spend_limit` de MCP, elicitação MCP, prompts de preenchimento de cartão do vault, assinaturas de eventos MCP. (fonte: idem)
- `cron_mode`/`single_query_mode`/`unattended_mode: approve` auto-aprovam **tudo** naquele contexto. (fonte: `security.md` § Approval Modes)
- `smart` auto-aprova comandos de baixo risco sem você ver. (fonte: `secure-hermes-on-a-work-machine.md` § Switch approvals to manual)

### 4.3 O que aprovações NÃO protegem
- **Backends container (`docker`, `modal`, `daytona`, `vercel_sandbox`, `singularity`, `sprites`) pulam a checagem de comandos perigosos** — o container é a fronteira. `approvals.deny` e hardline ainda valem. (fonte: `security.md` § What Triggers Approval (info); § User-Defined Deny Rules)
- `execute_code`: scripts chamam `subprocess`/`os`/`shutil` diretamente, fora dos padrões. Gateway pede aprovação do script inteiro; **sessões locais (CLI/TUI/Desktop/ACP) em `manual`/`smart` NÃO pedem aprovação do script inteiro** para turnos digitados pelo usuário com viewer presente — só as chamadas `terminal()` internas perguntam. (fonte: `security.md` § `execute_code` Scripts)
- Deny rules não resolvem variáveis arbitrárias (inclusive `${NAME}` em `env -S`), aliases, funções, binários renomeados, scripts, programas de interpretador; regra por basename não garante que a capacidade seja inalcançável. (fonte: `security.md` § User-Defined Deny Rules (note Threat model))
- Guardas de escrita valem só para `write_file`/`patch`; `terminal` roda como o mesmo usuário e pode `cat`/sobrescrever paths negados. "Does not sandbox a hostile or compromised agent." (fonte: `security.md` § Cron and other Hermes state (note))
- Escrita bloqueada não tem prompt; o modelo pode **afirmar** que editou — confiar no rodapé do file-mutation verifier. (fonte: `security.md` § File Write Safety)
- Remoção de stamp: um comando que remove deliberadamente o stamp de `-q` lançado pelo Hermes não é pego. (fonte: `security.md` § Remote repository writes with nobody present)
- Detecção de `osascript` é "command-line heuristic, not a boundary". (fonte: `security.md` § What Triggers Approval)
- `SECURITY.md`: bypass do approval gate, da redação ou do Skills Guard não é vulnerabilidade. (fonte: `SECURITY.md` § 3.2)

### 4.4 Aprovações em contextos headless/gateway/cron
- Cron, `-q`, webhook/API não têm humano: default `deny` bloqueia **instantaneamente** (o agente deve achar outro caminho). Exceção: api_server com cliente que responde (`/v1/runs`, streaming chat completions via `POST /v1/runs/{id}/approval`). (fonte: `security.md` § Approval Modes)
- Turnos iniciados pelo próprio Hermes (wake de Kanban `notify+wake`/`wake`, notificação de background process, resultado de delegação async) **nunca postam card de aprovação**; um "steer" de pessoa torna o turno assistido de novo. (fonte: idem)
- Sob `deny`, turnos não assistidos recusam `gh pr merge`, `gh release create/delete/edit`, escritas `gh api`, `git push` para `main`/`master`, `--all`, `--mirror`. `hermes chat -q` lançado por um turno Hermes (terminal, background, `execute_code`, delegate) e todo worker Kanban contam como não seus. Push para outros branches continua. (fonte: `security.md` § Remote repository writes with nobody present)
- Timeout: prompt expirado não pode ser reaberto; o agente é instruído a não tentar de novo no turno; peça de novo em nova mensagem. Timeout não conta como negação. (fonte: `security.md` § Approval Timeout)
- Comando longo demais para o card: Hermes manda o comando inteiro antes; se não conseguir mostrar (falha de envio, ou comando contém cerca de três crases), o card oferece **só Deny**. Em ntfy, DingTalk, Photon, LINE pode oferecer só `/deny`. (fonte: `security.md` § Approval Flow (Gateway/Messaging))
- Com `allow_admin_from`/`group_allow_admin_from` setado e `approvers: ["*"]`, nem o requester aprova se não tiver permissão: recebe `⛔ /approve is admin-only here`; prompt fica pendente até admin ou timeout. (fonte: `security.md` § Who can answer an approval in a shared chat)
- Discord via relay: membro só responde depois que o relay entregou uma mensagem dele desde o último start do gateway; após restart, application commands de membro não fazem nada até ele mandar mensagem. (fonte: idem)
- `~/.ssh/config` via file tools: chamadores não interativos (ACP file bridge, jobs em background) falham fechado. (fonte: `security.md` § Protected paths (always blocked))
- Vault: cartões sempre pedem aprovação; headless (cron, webhooks, API server) é **recusado**. Gerenciador bloqueado → `unavailable_in_this_session`; login ausente → `prompt_unavailable`. Keychain: cron com usuário deslogado não lê a chave. (fonte: `credential-vault.md` § Paying and filling addresses; § Headless sessions; § Where the vault key is kept)
- `spend_limit` MCP onde ninguém responde (cron, `-q`) é recusado. (fonte: `security.md` § YOLO Mode)

### 4.5 Guarda do gateway supervisionado
Terminal não pode parar/reiniciar o gateway de dentro do próprio processo supervisionado; aprovação, YOLO e `force=True` não contornam. Também recusa killers por nome de imagem (`pkill -9 python3`, `killall python`, `pkill -f python`, `pgrep python | xargs kill`…). Kill por PID explícito ou `proc_*` passa. Para manutenção, usar shell separado fora do gateway. (fonte: `security.md` § Supervised-gateway lifecycle restriction)

### 4.6 Limites de redação, scanning e SSRF
- Redação de saída: "A motivated output producer will defeat it." (fonte: `SECURITY.md` § 2.4)
- Scanner de context files (AGENTS.md, .cursorrules, SOUL.md): padrões são "heuristics, not semantic intent detection". `SOUL.md` do próprio `HERMES_HOME` **não é bloqueado** por hit — só warning e `/context` mostra `⚠ SOUL.md … loaded`. (fonte: `security.md` § Context File Injection Protection)
- O scanner externo tirith foi removido; `security.tirith_*` é descartado no upgrade e **nada** o substitui. (fonte: `security.md` § Content-Level Command Checks)
- Website blocklist: redirect de `web_extract` para host bloqueado é pego **depois** do fetch (host viu o request); `web_search` não é filtrado; anexos de Kanban, monitores de URL do cron e mídia do gateway só têm a checagem SSRF de IP privado. (fonte: `security.md` § Website Access Policy)
- Checagem de metadata cloud lê literais de URL; não pega URL montada em runtime nem redirect de página pública para metadata — bloquear metadata também na rede (IMDSv2 hop limit 1, firewall). (fonte: `security.md` § What `allow_private_urls` covers)
- Credenciais mascaradas por `hermes approvals suggest` — mas `state.db` continua guardando o comando como executado. (fonte: `security.md` § Mining Approval History)
- Pairing via `docker exec` como root grava `0600 root:root`; aprovação **silenciosamente ignorada**. (fonte: `security.md` § DM Pairing System (tip))

### 4.7 Segredos e credenciais
- Bitwarden/1Password **nunca bloqueiam o startup**: em falha, warning de uma linha e Hermes segue com o que o `.env` tinha (pode rodar com credenciais velhas). (fonte: `bitwarden.md` § Failure modes; `onepassword.md` § Failure modes)
- Token de machine account Bitwarden lê **todos** os segredos que a conta acessa; sem 2FA. Idem service account 1Password. Guardar no `.env`, nunca no `config.yaml`. (fonte: `bitwarden.md` § Why machine accounts; § Security notes; `onepassword.md` § Security notes)
- Cache plaintext `bws_cache.json` é usado como fallback em 429 quando `cache_ttl_seconds > 0`. (fonte: `secrets/index.md` § Profiles and shared vaults)
- Várias profiles numa mesma machine account Bitwarden → `429 Too Many Requests` no start simultâneo; sem cache, profile sobe **sem** os segredos. (fonte: idem)
- Checksum falho no `bws`: "Do not bypass the hash check." (fonte: `bitwarden.md` § Failure modes)
- Rotação de chave no pool **reseta o prompt cache** do provider (cada rotação = uma passagem cheia de input). Agent-CLI providers: manter `fill_first`. (fonte: `credential-pools.md` § warning; § Agent-CLI providers)
- Duas logins do mesmo account OpenAI no pool compartilham família de token; a mais antiga é revogada. Rodar Codex CLI/Claude Code ao lado com adoção ligada → refresh tokens single-use se invalidam mutuamente. (fonte: `credential-pools.md` § Interactive Management; `security.md` § Borrowed CLI logins)
- Endpoints custom no mesmo host diferindo só por path são a **mesma origem** — chaves do pool se servem mutuamente. (fonte: `credential-pools.md` § Custom Endpoint Pools)
- Vault em modo `file`: backup/sync/imagem de `~/.hermes` decifra o vault (chave e vault viajam juntos); disco sem criptografia completa idem. Plugin dentro do Hermes pode preencher logins. Keychain perdido = itens perdidos. (fonte: `credential-vault.md` § Who can get at the vault; § Where the vault key is kept)
- Vault não protege contra a página: o site recebe a senha; browser cloud vê a página. (fonte: `credential-vault.md` § What this does and does not guarantee)
- Hermes infra secrets nunca em `env_passthrough` (recusado). (fonte: `security.md` § Security Considerations)

### 4.8 Checkpoints
- **Opt-in** (default `false`). (fonte: `checkpoints-and-rollback.md` § intro)
- **Backends container não tiram checkpoints**; `/rollback` lista mas recusa diff/restore. Combinado com a recomendação de `terminal.backend: docker`, um deploy homelab "endurecido" fica **sem rollback**. (fonte: `checkpoints-and-rollback.md` § Container Backends)
- Repos git aninhados viram gitlinks; rollback completo com gitlinks é recusado. (fonte: § Nested Git repositories)
- Pula `/`, `$HOME`, diretórios que contêm o home, >50.000 arquivos, arquivos > `max_file_size_mb`; git ausente desabilita silenciosamente; falhas de snapshot não bloqueiam ferramentas. (fonte: § Safety and Performance Guards)
- `/undo` não toca arquivos. (fonte: § `/undo` lists the files…)
- Não remover `.checkpoints.lock` com Hermes rodando. (fonte: § Where Checkpoints Live)

### 4.9 Egress proxy (iron-proxy) — modos de falha
- Modo `credential_source: bitwarden` com `proxy.allow_env_fallback: false` (default): `hermes egress start` **recusa** sem token ou `project_id`; ausência de valor para um provider mapeado levanta erro. (fonte: `website/docs/developer-guide/egress-internals.md` § Bitwarden mode fail-loud)
- `enforce_on_docker: true` + `docker_env` sobrescrevendo `HTTPS_PROXY`, `SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS` etc. ou um `real_env_name` mapeado → `RuntimeError` antes de subir o container; mappings vazios + enforce → recusa montar. (fonte: § docker_env collision detection; § Wiring iron-proxy into a non-Docker backend)
- Bind padrão: no Linux, IP do bridge docker0; sem bridge detectável cai para loopback com warning (inalcançável do container). Nunca `0.0.0.0`. (fonte: § Bind policy)
- Métricas do iron-proxy v0.39 default `:9090` = mesmo `tunnel_port` default; Hermes fixa `metrics.listen: 127.0.0.1:0`. (fonte: § Metrics port collision)
- `audit.log` não é escrito na v0.39 — registros por request vão para `~/.hermes/proxy/iron-proxy.log`. (fonte: § Audit log fail-loud)
- Provedores com SigV4/OAuth assinado não são cobertos pela troca de header (só warning). (fonte: § Adding a new signature-auth provider)
- Re-setup preserva tokens; `--rotate-tokens` explícito; `setup` sem flag não rebaixa bitwarden→env. (fonte: § Token preservation; § `credential_source` preservation)

---

## 5. Diagnóstico

| Sintoma | Causa provável (documentada) | Correção | Verificação |
|---|---|---|---|
| Bot ignora todo mundo | Nenhuma allowlist e sem allow-all → default deny | Definir `TELEGRAM_ALLOWED_USERS`/`GATEWAY_ALLOWED_USERS` ou usar pairing | Log de startup sem `No user allowlists configured…`; `hermes pairing list` |
| Bot ignora DM de desconhecido sem mandar código | `unauthorized_dm_behavior: ignore` (ou e-mail, default `ignore`), ou `decline` (24 h de silêncio após recusa), ou rate limit 1/10 min, máx. 3 pendentes, lockout 1 h após 5 falhas | Ajustar `unauthorized_dm_behavior: pair`; `hermes pairing clear-pending` | Nova DM recebe código de 8 chars |
| Aprovei o pairing mas continua não autorizado (Docker) | `docker exec` como root gravou `0600 root:root` | `docker exec -u hermes hermes-agent hermes pairing approve …`; se já rodou como root, reiniciar o container (entrypoint corrige ownership) | Usuário consegue conversar; `hermes pairing list` |
| Usuário não autorizado consegue falar | `*_ALLOW_ALL_USERS=true`, `gateway.allow_all_users: true` no config, ou aprovado por pairing | Remover flag (config re-derivado a cada load/restart); `hermes pairing revoke <platform> <id>` | Warning do gateway citando `config.yaml` some; `hermes pairing list`. Checar `~/.hermes/logs/` |
| Prompts de aprovação nunca chegam | Backend container (checagem pulada); `smart` auto-decidiu; YOLO persistido na sessão; padrão em `command_allowlist`; contexto cron/`-q`/webhook/wake (`deny` instantâneo, sem card) | `/yolo` (toggle) ou `/new`; revisar `command_allowlist`; `mode: manual`; ajustar `*_mode` | Banner `⚠ YOLO` ausente; status bar; comando de teste perigoso gera prompt |
| Card só oferece Deny | Comando longo demais e não pôde ser mostrado inteiro (ou contém três crases) | Revisar no CLI ou app desktop | — |
| Clico aprovar e recebo "Only <name> can answer" / `⛔ /approve is admin-only here` | `approvers` estreitado, ou gating de admin com `approvers: ["*"]` | Responder como requester/admin; adicionar `approve` em `user_allowed_commands`; ajustar `approvers` | Prompt resolve |
| Botão de aprovação no Discord via relay não faz nada | Relay ainda não entregou mensagem desse membro desde o start | Mandar uma mensagem primeiro | — |
| Aprovação expirou | `approvals.timeout` (300 s) → negado; não reabre | Pedir de novo em nova mensagem | Novo card |
| Comando bloqueado mesmo com YOLO | Hardline blocklist ou `approvals.deny` (erro BLOCKED), ou `malformed executable payload` (aspas não parseáveis), ou guarda do gateway supervisionado | Rodar fora do agente / shell separado; revisar `approvals.deny` | Mensagem de erro do tool |
| `Write denied: '…' is outside HERMES_WRITE_SAFE_ROOT` | Safe root sem incluir `~/.hermes` | `HERMES_WRITE_SAFE_ROOT=/proj:/home/you/.hermes`; usar `hermes cron`/`cronjob_manage` em vez de `patch` no `jobs.json` | Rodapé do file-mutation verifier |
| `Write denied: … protected system/credential file` | Denylist fixa | Editar fora do agente | — |
| Segredo não resolve (Bitwarden) | `BWS_ACCESS_TOKEN is not set`; `invalid_client` (revogado/expirado/região errada); `bws timed out`; `bws binary not available`; 429 com profiles compartilhando conta | `hermes secrets bitwarden token`; re-setup com região EU/self-hosted ou `server_url`; checar `api.bitwarden.com`; `hermes secrets bitwarden install`; escalonar restarts (`hermes -p <profile> gateway restart`) ou uma machine account por profile | `hermes secrets bitwarden status`; `hermes secrets bitwarden sync`; linha `(from Bitwarden)` em `hermes model` |
| Segredo não resolve (1Password) | `op` fora do PATH; `op read failed` (sessão bloqueada/token expirado/sem acesso ao vault); valor vazio; referência não `op://`; timeout; cron sem token (sessão só interativa) | `binary_path`; `op signin`; `hermes secrets onepassword token`; colocar token em `.env`/`.op.env`/`EnvironmentFile` | `hermes secrets onepassword status` / `sync`; `op whoami` |
| Segredo não resolve (command) | `secrets.command.command is empty`; `helper command failed` (stderr descartado); saída não `KEY=VALUE`; helper interativo estoura 3 s; Windows | Rodar o helper manualmente no shell; emitir linhas dotenv | Reiniciar e ver warning `→` sumir |
| Valor do `.env` "não pega" | Fonte com `override_existing: true` (Bitwarden/1Password default) sobrescreve | `override_existing: false` ou `secrets.preserve_existing` | `hermes secrets … sync` (dry-run) |
| Ferramenta/skill no terminal não vê a var | Env sanitizado | `terminal.env_passthrough` / `required_environment_variables`; MCP: `env` do servidor (`BWS_ACCESS_TOKEN`/`OP_SERVICE_ACCOUNT_TOKEN` nunca repassáveis) | — |
| Pool esgotado / provider parado | Todas as chaves em cooldown (429/402/401), credencial `dead` (`invalid_grant`, `invalid_token`, `refresh_token_reused`), entitlement Codex | `hermes auth reset <provider> [target]`; `hermes auth refresh <provider>`; `hermes auth add <provider>` (no HERMES_HOME certo: `hermes -p <profile> auth add openai-codex`); configurar `fallback_model` | `hermes auth list` (cooldowns por modelo, `signed out`); WARNING único no log |
| Codex/Claude "loguei no terminal e o Hermes falha" | Refresh tokens single-use compartilhados com CLI externa | `auth.adopt_external_logins: false` + logins próprios | `hermes auth list` imprime linha informando adoção desligada |
| Custo subiu após rotação | Prompt cache resetado pela troca de chave | `fill_first`; rebaixar com `hermes auth priority` | — |
| `/rollback` não restaurou | Checkpoints desligados (default); backend container; edições manuais preservadas (usar `--all`); gitlinks de repo aninhado; arquivo > 10 MB; dir >50k arquivos ou `$HOME`; git ausente; snapshot sem mudança; auto-prune (7 dias) removeu a entrada; `/undo` não mexe em arquivos | Ativar `checkpoints.enabled`; `/rollback <N> --all`; restaurar arquivos não relacionados individualmente; backups próprios do repo aninhado | `/rollback` (lista), `/rollback diff <N>`, `hermes checkpoints status` (STATE `live`/`orphan`) |
| Vault não preenche | `supervisor_required` / `engine_unsupported` (sem CDP, Lightpanda); origem não bate; headless | Browser local, `/browser connect`, `browser.engine: auto`; salvar/destravar em sessão interativa | `hermes vault list` |
| Fetches web falham com `URL targets a private or internal network address` atrás de proxy TUN | fake-ip `198.18.0.0/15` | `security.fake_ip_ranges` | — |
| `hermes egress start` recusa | Modo bitwarden sem token/`project_id` | Configurar BWS; ou `allow_env_fallback` (reintroduz staleness) | `hermes egress status` |

(fontes: `security.md` §§ Authorization Check Order, Platform Allowlists, DM Pairing System, YOLO Mode, Approval Timeout, Approval Flow (Gateway/Messaging), Who can answer…, Hardline Blocklist, File Write Safety; `secrets/bitwarden.md` § Failure modes; `secrets/onepassword.md` § Failure modes, § Bootstrap token; `secrets/command.md` § Failure modes; `secrets/index.md`; `credential-pools.md` § CLI Commands, § Error Recovery; `checkpoints-and-rollback.md`; `credential-vault.md`; `egress-internals.md` § Bitwarden mode fail-loud)

---

## 6. Checklist de auditoria (instalação rodando)

**Autorização do gateway**
- [ ] `grep -E 'ALLOW_ALL_USERS' ~/.hermes/.env` (e `.env` de cada profile) vazio; `config.yaml` sem `gateway.allow_all_users: true` / `allow_all_users: true`; log sem warning citando `config.yaml` como grant source. (`security.md` § Platform Allowlists)
- [ ] Há allowlist explícita por plataforma ativa (`TELEGRAM_ALLOWED_USERS`, `WHATSAPP_ALLOWED_USERS`…) ou pairing; IDs conferidos.
- [ ] `hermes pairing list` — só pessoas esperadas aprovadas; `~/.hermes/pairing/` com arquivos `0600` e dono = usuário do gateway (Docker: `hermes`, uid 10000). (`security.md` § DM Pairing System)
- [ ] `unauthorized_dm_behavior` coerente (WhatsApp/e-mail: considerar `ignore`).
- [ ] Grupos: `allow_admin_from`/`group_allow_admin_from` definidos (sem admins, todo usuário permitido pode ligar `/yolo`); `approvers` estreitado em chats compartilhados.
- [ ] Nenhuma superfície (API server, dashboard, webhook) exposta à internet sem VPN/Tailscale/firewall; dashboards em loopback. (`SECURITY.md` § 4; § 2.6)

**Aprovações**
- [ ] `approvals.mode` ≠ `off`; `HERMES_YOLO_MODE` não setada no ambiente do serviço (systemd unit / compose); nenhuma sessão com banner/status `⚠ YOLO`.
- [ ] `cron_mode`, `single_query_mode`, `unattended_mode` = `deny` (ou `approve` justificado).
- [ ] `command_allowlist` revisada (`hermes config edit`) — sem `rm`, `systemctl`, globs amplos; reiniciado após remoções.
- [ ] `approvals.deny` com regras do homelab, todas entre aspas.
- [ ] `approvals.timeout` razoável.

**Execução / isolamento**
- [ ] `terminal.backend` — `docker`/`ssh` para gateway de produção; se `local` com input não confiável (web, e-mail, grupos), está fora da postura suportada. (`SECURITY.md` § 2.2)
- [ ] Ciente de que backend de terminal não confina `execute_code`, MCP, plugins, hooks, skills; para isso, Hermes inteiro em Docker/Compose ou OpenShell.
- [ ] `terminal.docker_forward_env` vazio ou mínimo; `terminal.env_passthrough` sem segredos de infra; `terminal.credential_files` revisado.
- [ ] Limites `container_cpu`/`container_memory`/`container_disk` definidos; `terminal.cwd` não sensível.
- [ ] Gateway não roda como root (`ps -o user` do processo; imagem oficial usa `gosu`→`hermes`).
- [ ] `HERMES_WRITE_SAFE_ROOT` (imagem Docker: `/opt/data`) inclui o Hermes home se definido.

**Segredos**
- [ ] `stat -c %a ~/.hermes/.env` = `600`; `.op.env` `600`; nada de chave no `config.yaml` nem em VCS.
- [ ] Fontes de segredo: `hermes secrets bitwarden status` / `hermes secrets onepassword status` sem warnings; `server_url` `https://`; `binary_path` do `op` fixado; `cache_ttl_seconds`/`encrypted_cache` conforme política (cache plaintext `bws_cache.json`?).
- [ ] Tokens bootstrap acessíveis a cron/systemd (não só shell interativo).
- [ ] `security.redact_secrets` não desligado.
- [ ] MCP: segredos só via `env` por servidor; servidores não confiáveis marcados `trust: untrusted`.

**Rede**
- [ ] `security.allow_private_urls` — se `true` (LAN/Ollama), consciente do risco; `browser.auto_local_for_private_urls` avaliado em host hospedado.
- [ ] `security.website_blocklist` cobre painéis internos (roteador, NAS, Proxmox etc.).
- [ ] Em VM cloud, metadata bloqueado na rede.
- [ ] `ssl_verify: false` ausente nos providers.

**Extensões / supply chain**
- [ ] `ls ~/.hermes/hooks/` (e de cada profile) — cada `handler.py` revisado. (`security.md` § Trusted-by-placement)
- [ ] `plugins.enabled` revisado; plugins não revisados com `plugins.isolation: host`.
- [ ] Skills de terceiros: Python lido, não só `SKILL.md`.
- [ ] `hermes doctor` sem advisories ativos não reconhecidos; `security.allow_lazy_installs` conforme política.
- [ ] Origem da instalação: `hermes-agent.nousresearch.com`, `NousResearch/hermes-agent`, imagem `nousresearch/hermes-agent`. (`official-domains.md`)
- [ ] `SOUL.md`: `/context` sem `⚠ SOUL.md … matched prompt-injection` inesperado.

**Credenciais / pools / vault**
- [ ] `hermes auth list` — sem `dead`/`signed out` inesperados; estratégia adequada; `auth.adopt_external_logins` coerente se Codex/Claude Code rodam no host.
- [ ] `~/.hermes/auth.json` com permissões restritas (permissão exata: não documentada nestes arquivos).
- [ ] `hermes vault key` — modo `file` implica que backups de `~/.hermes` decifram o vault.

**Recuperação**
- [ ] `checkpoints.enabled` conforme desejado — e ciente de que com backend container não há checkpoints; `hermes checkpoints status` mostra projetos `live`.
- [ ] `~/.hermes/logs/` monitorado para tentativas não autorizadas; `hermes update` em dia.

---

## 7. Lacunas e contradições

1. **Escrita em `auth.json` e `.env` de projeto**: o guia de máquina de trabalho diz que `write_file`/`patch` não tocam `auth.json`, pairing data nem `.env`/`.env.local`/`.envrc` "anywhere on disk". `security.md` diz que `auth.json`, `config.yaml` e `webhook_subscriptions.json` são **read-denied mas graváveis**, e que `.env`, `.env.local`, `.env.production`, `.envrc` de projeto são read-denied mas **graváveis**. (fonte: `secure-hermes-on-a-work-machine.md` § What the Defaults Already Protect vs `security.md` § Protected paths (always blocked))
2. **Citação inexistente**: o guia de máquina de trabalho cita `security.md` ("Deny rules are a guardrail against an honest-but-wrong agent… use an isolated backend (Docker, Modal) or an egress-restricted environment"), mas a nota de threat model atual em `security.md` tem outro texto ("Deny rules are a shell-command policy, not a complete shell interpreter or an OS capability sandbox…"). (fonte: `secure-hermes-on-a-work-machine.md` § What This Threat Model Is — and Isn't; `security.md` § User-Defined Deny Rules)
3. **"Container elimina a necessidade de aprovação"** (`security.md` tip) vs `SECURITY.md`: isolamento de terminal não confina `execute_code`, MCP, plugins, hooks, skills. A dica é otimista. (fonte: `security.md` § Filesystem Persistence (tip); `SECURITY.md` § Terminal-backend isolation)
4. **Docker + checkpoints**: a "Cautious Starting Config" recomenda `checkpoints.enabled: true` junto com `terminal.backend: docker`, mas checkpoints não são tirados em backends container. (fonte: `secure-hermes-on-a-work-machine.md` § A Cautious Starting Config vs `checkpoints-and-rollback.md` § Container Backends)
5. **`/rollback` no gateway**: um trecho diz que, com container, `/rollback` recusa diff/restore "on the CLI and in messaging-gateway chats alike" (sugere que existe no gateway); outro diz que "the editor (ACP) and the gateway chat client do not run `/rollback`". Se `/rollback` funciona em chats do gateway com backend local: não documentado com clareza. (fonte: `checkpoints-and-rollback.md` § Container Backends; § `/undo` lists the files…)
6. **Camadas**: `security.md` lista "oito camadas" mas omite redação de saída (`security.redact_secrets`), hardline, deny rules, SSRF, vault. Detalhes de `security.redact_secrets` (padrões cobertos, onde aplica) não documentados nestes arquivos — só a frase do guia e o bloco de redação de erros MCP. (fonte: `security.md` § Overview; `secure-hermes-on-a-work-machine.md`)
7. **`HERMES_EXEC_ASK=1`**: dito "automatically set when running the gateway", sem explicar efeito. Não documentado.
8. **Default de `terminal.backend`** não declarado em `security.md`; `SECURITY.md` diz que o default roda no host. (fonte: `SECURITY.md` § 2.1)
9. **Ordem de avaliação** entre `command_allowlist`, modo `smart` e `*_mode`: não documentada explicitamente (só "rule keys honored on every surface").
10. **Limites para Telegram/WhatsApp** de tamanho do card de aprovação e respostas por botão: só Telegram/Discord/Slack citados para botões nativos de confirmação; WhatsApp posta notas no chat. Detalhes por plataforma não documentados aqui.
11. **Permissões de `auth.json`, `vault/`, `state.db`**: não documentadas nestes arquivos (exceto `vault.key`/vault `0600`, pairing `0600`, `op_cache.json` `0600`).
12. **Google Workspace**: só aparece como arquivos de token protegidos (`auth/google_oauth.json`, `google_token.json`, `google_client_secret.json`, `google_oauth_pending.json`) e como exceção montável via `required_credential_files`. Escopos OAuth e procedimento: não documentados nestes arquivos.
13. **Allowlist de cwd (camada 8)** e **isolamento entre sessões (camada 7)**: citados no overview sem chaves de config nem detalhes. Não documentado.
14. **Profiles não são tenants**: `SECURITY.md` diz que profiles sob o mesmo usuário compartilham o envelope de confiança; docs de segredos falam de valores por profile "never reach another profile's children" — isso é escopo de env, não isolamento. Para separar pessoas: usuários de SO/containers distintos. (fonte: `SECURITY.md` § 2.6 rule 4; `secrets/index.md` § Secrets in child processes)
15. **Bitwarden `bws` binário externo**: "External binaries remain outside these PM checks" — um `bws` no `PATH` tem precedência sobre o gerenciado por PM e não é verificado por hash. (fonte: `bitwarden.md` § How it works; § Security notes)
16. **Egress proxy (iron-proxy)**: setup de usuário está em `website/docs/user-guide/egress/iron-proxy.md` (fora deste recorte); aqui só internals.
