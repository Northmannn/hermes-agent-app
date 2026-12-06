# 11 — Tools, toolsets, MCP, skills, code execution e Google Workspace

Extrato técnico (pt-BR) do repositório `NousResearch/hermes-agent` @ `a58c96e` (2026-12-03). Tudo abaixo vem dos arquivos lidos; o que não está neles aparece como "não documentado". Comandos, nomes de tools/toolsets, chaves de config, variáveis de ambiente, caminhos e defaults estão literais, em inglês.

Abreviações de fonte usadas nas citações (caminhos relativos à raiz do repo):
- `mcp.md` = `website/docs/user-guide/features/mcp.md`
- `mcp-ref.md` = `website/docs/reference/mcp-config-reference.md`
- `use-mcp.md` = `website/docs/guides/use-mcp-with-hermes.md`
- `tools.md` = `website/docs/user-guide/features/tools.md`
- `tools-ref.md` = `website/docs/reference/tools-reference.md`
- `toolsets-ref.md` = `website/docs/reference/toolsets-reference.md`
- `tool-search.md` = `website/docs/user-guide/features/tool-search.md`
- `tool-gateway.md` = `website/docs/user-guide/features/tool-gateway.md`
- `code-exec.md` = `website/docs/user-guide/features/code-execution.md`
- `skills.md` = `website/docs/user-guide/features/skills.md`
- `work-skills.md` = `website/docs/guides/work-with-skills.md`
- `skills-cat.md` = `website/docs/reference/skills-catalog.md`
- `opt-skills-cat.md` = `website/docs/reference/optional-skills-catalog.md`
- `gws-doc.md` = `website/docs/user-guide/skills/google-workspace.md`
- `gws-SKILL.md` = `skills/productivity/google-workspace/SKILL.md`
- `setup.py` = `skills/productivity/google-workspace/scripts/setup.py`
- `_secure_storage.py` / `_hermes_home.py` / `gws_bridge.py` = scripts irmãos em `skills/productivity/google-workspace/scripts/` (lidos só para confirmar permissões e caminhos)

---

## 1. Modelo mental

### 1.1 Tools e toolsets

- Tools são funções que estendem o agente, organizadas em **toolsets** que podem ser ativados/desativados **por plataforma**. (fonte: tools.md § Tools & Toolsets)
- Cada tool pertence a **exatamente um** toolset. Há três tipos: **Core** (grupo lógico, ex.: `file` = `read_file`, `write_file`, `patch`, `search_files`), **Composite** (combina core toolsets, ex.: `debugging` = file + terminal + web) e **Platform** (configuração completa para um contexto, ex.: `hermes-cli`). (fonte: toolsets-ref.md § How Toolsets Work)
- Há também toolsets **dinâmicos**: `mcp-<server>` (um por servidor MCP que registra ao menos uma tool), toolsets de plugin (registrados via `ctx.register_tool()`) e `custom_toolsets` definidos em `config.yaml`. (fonte: toolsets-ref.md § Dynamic Toolsets)
- Wildcards `all` / `*` expandem para todos os toolsets registrados, **mas** tools gated por capacidade (browser, `computer_use`, `code_execution`, cronjob) só aparecem com o pré-requisito configurado, e `kanban` **não** é ativado por `all`/`*`. O toolset `catalog` também fica fora de `all`. (fonte: toolsets-ref.md § Wildcards; § Core Toolsets)
- `hermes tools` opera no nível de **tool individual** (mais fino que toolset), persiste em `config.yaml`; tools desativadas são filtradas mesmo com o toolset ativo. (fonte: toolsets-ref.md § Relationship to `hermes tools`)

### 1.2 Toolsets por plataforma (CLI vs. mensageria)

- `hermes-cli` é o conjunto completo padrão do CLI interativo: file, terminal, web, browser, memory, skills, vision, image_gen, todo, tts, delegation, code_execution, cronjob, session_search, clarify, computer_use e kanban (todos com `check_fn` em runtime). (fonte: toolsets-ref.md § Platform Toolsets)
- `hermes-telegram`, `hermes-whatsapp`, `hermes-slack`, `hermes-signal`, `hermes-matrix`, `hermes-mattermost`, `hermes-email`, `hermes-sms`, `hermes-bluebubbles`, `hermes-cron`: **iguais a `hermes-cli`**. `hermes-discord` adiciona `discord` e `discord_admin`. `hermes-acp` remove `clarify`, `cronjob`, `image_generate`, `text_to_speech`, `computer_use` e kanban. `hermes-api-server` remove `clarify`, `text_to_speech`, `computer_use` e kanban. `hermes-webhook` = só `web_search`, `web_extract`, `vision_analyze`, `clarify` (sem terminal/file/browser). `hermes-gateway` = união de todos os `hermes-<platform>`. (fonte: toolsets-ref.md § Platform Toolsets)
- Em `platform_toolsets.<platform>`: lista que não nomeia servidor MCP recebe **todos** os servidores habilitados; lista que nomeia servidores recebe só esses; `no_mcp` remove todos; lista explicitamente vazia (`email: []`) não recebe MCP. (fonte: toolsets-ref.md § MCP server toolsets)

### 1.3 Terminal backends (um parágrafo)

O tool `terminal` executa em `local` (default), `docker` (um container persistente único por processo, `docker run -d ... sleep infinity` + `docker exec` para terminal/file/`execute_code`; removido no shutdown), `ssh` (recomendado por segurança — o agente não modifica o próprio código; credenciais `TERMINAL_SSH_HOST`, `TERMINAL_SSH_USER`, `TERMINAL_SSH_KEY` em `~/.hermes/.env`), `modal`, `daytona`, `vercel_sandbox`, e via plugin `singularity` e `sprites`. Config em `terminal.backend`, `terminal.cwd`, `terminal.timeout` (exemplo `180`). Recursos de container: `container_cpu` (1), `container_memory` (5120 MB), `container_disk` (51200 MB), `container_persistent` (true). Hardening: root FS read-only (Docker), capabilities dropadas, sem escalonamento, limite de 256 PIDs. `terminal.docker_forward_env` encaminha variáveis explicitamente (ficam expostas à sessão). Shell roda **não-interativo**: rc files lentos/interativos travam comandos — use o guard `case $- in *i*) ;; *) return;; esac` no topo do `.bashrc`. (fonte: tools.md § Terminal Backends; § Docker Backend; § SSH Backend; § Container Resources; § Container Security; § Shell startup files and non-interactive commands)

### 1.4 MCP — como servidores são anexados

- Suporte MCP já vem na instalação padrão. Config em `~/.hermes/config.yaml` sob `mcp_servers`. (fonte: mcp.md § Quick start; § Basic configuration reference)
- **stdio**: subprocesso local (`command`, `args`, `env`, `cwd`). **HTTP**: endpoint remoto (`url`, `headers`), Streamable HTTP por padrão, `transport: sse` para SSE. HTTP/SSE respeitam `HTTPS_PROXY`/`HTTP_PROXY`/`ALL_PROXY`, proxy do SO e `NO_PROXY`. (fonte: mcp.md § Two kinds of MCP servers; mcp-ref.md § Server keys)
- **OAuth 2.1** (`auth: oauth`): discovery, identificação do cliente (CIMD, com fallback para DCR), PKCE, troca e refresh de token via MCP Python SDK. Tokens em `~/.hermes/mcp-tokens/<server>.json` (perm `0o600`); perfil nomeado usa `~/.hermes/profiles/<name>/mcp-tokens/`. (fonte: mcp.md § OAuth-authenticated HTTP servers; mcp-ref.md § OAuth 2.1 authentication)
- **Descoberta**: no startup, até **4 servidores por vez** (`mcp.discovery_concurrency`), em ondas de 120 s cada, passe total limitado a 300 s. (fonte: mcp.md § Discovery time)
- **Nomes/prefixo** — a documentação é contraditória (ver §7): `mcp.md` diz `mcp_<server_name>_<tool_name>` (ex.: `mcp_filesystem_read_file`); `mcp-ref.md`, `tools-ref.md` e `toolsets-ref.md` dizem `mcp__<server>__<tool>` (ex.: `mcp__github__create_issue`), com caracteres não alfanuméricos/underscore trocados por `_` (`my-api` + `list-items.v2` → `mcp__my_api__list_items_v2`). Filtros `include`/`exclude` usam o **nome original** da tool. (fonte: mcp.md § How Hermes registers MCP tools; mcp-ref.md § Tool naming; § Name sanitization)
- **Utility wrappers** por servidor, só se o servidor suporta a capacidade: `list_resources`, `read_resource`, `list_prompts`, `get_prompt`; com `events: true`, `list_event_types`, `subscribe_event`, `unsubscribe_event`. (fonte: mcp.md § MCP utility tools; mcp-ref.md § Utility-tool policy)
- **Filtragem** por servidor: `tools.include` / `tools.exclude` (nomes exatos ou globs fnmatch, case-sensitive), `tools.resources`, `tools.prompts`. `include` vence `exclude`. Se tudo for filtrado, não é criado toolset vazio. (fonte: mcp.md § Per-server filtering; § What happens if everything is filtered out?)
- **Sampling** (`sampling/createMessage`): o servidor pode pedir inferência ao Hermes; **habilitado por default**. **Elicitation** (`elicitation/create`, form-mode) também habilitada por default; URL-mode é recusado. (fonte: mcp.md § MCP Sampling Support; § MCP Elicitation Support)
- **Reload**: `/reload mcp` recarrega do config. Gateway em execução (`hermes gateway run`) observa o `config.yaml` e aplica remoções/adições em ~1 minuto. Servidores podem notificar `notifications/tools/list_changed` e o Hermes re-busca a lista sozinho. (fonte: mcp.md § Reloading; § Dynamic Tool Discovery)

### 1.5 Hermes como servidor MCP

Hermes pode **ser** um servidor MCP (Claude Code/Desktop, Cursor, Codex etc. listam/leem conversas de mensageria, esperam/enviam mensagens e opcionalmente chamam tools web/browser/vision/imagem/skills/TTS). Vem como plugin oficial **mcp-serve**: `hermes plugins install mcp-serve`; cliente usa `"command": "hermes", "args": ["mcp-serve"]`. O antigo `hermes mcp serve` / `["mcp","serve"]` agora só imprime a nova grafia. Tools, modo `--tools` e limites de segurança estão no README do plugin (externo; não lido). (fonte: mcp.md § Running Hermes as an MCP server)

### 1.6 Skills

- Skills são documentos de conhecimento sob demanda, compatíveis com o padrão agentskills.io, com **progressive disclosure**: `skills_list()` (~3k tokens, nome+descrição+categoria) → `skill_view(name)` (conteúdo completo) → `skill_view(name, path)` (arquivo de referência). (fonte: skills.md § Skills System; § Progressive Disclosure)
- Diretório primário: **`~/.hermes/skills/`** (fonte da verdade). Bundled são copiados do repo na instalação e a cada `hermes update`; hub-installed e agent-created também ficam ali. (fonte: skills.md § Skills System)
- Estrutura: `<categoria>/<skill>/SKILL.md` + `references/`, `templates/`, `scripts/`, `examples/`, `assets/`; estado do hub em `~/.hermes/skills/.hub/` (`lock.json`, `quarantine/`, `audit.log`, `taps.json`); manifesto `~/.hermes/skills/.bundled_manifest`. (fonte: skills.md § Skill Directory Structure; § Tap management)
- Outras fontes de skills e precedência: `project → local (~/.hermes/skills/) → skills.create_dir → external_dirs`. Project skills: `<project-root>/.hermes/skills/` e `<project-root>/.agents/skills/`, só após `hermes skills trust`. (fonte: skills.md § External Skill Directories; § Project-Local Skills)
- Plugin skills usam nomes `plugin:skill`, não aparecem no system prompt nem em `skills_list`; carregadas explicitamente. (fonte: work-skills.md § Plugin-Provided Skills)
- Toda skill instalada vira slash command (`/nome`); até 5 `/skill` encadeados no início da mensagem são carregados. (fonte: skills.md § Using Skills; § Stacking multiple skills in one command)
- **Agent-created skills**: o agente cria/edita/apaga via `skill_manage` (procedural memory); gate opcional `skills.write_approval`. (fonte: skills.md § Agent-Managed Skills (skill_manage tool))
- **Skills Hub**: fontes `official`, `skills-sh`, `well-known`, `url`, `github` (taps), `clawhub`, `lobehub`, `browse-sh`; tudo passa por scanner de segurança e níveis de confiança. (fonte: skills.md § Skills Hub; § Supported hub sources)

### 1.7 Code execution

`execute_code` roda um script Python num processo filho no host do agente; o script importa `from hermes_tools import ...` e as chamadas viajam por RPC (Unix domain socket; TCP loopback no Windows; RPC baseado em arquivo em backends remotos). Só o `print()` volta ao modelo. Tools disponíveis no script: `web_search`, `web_extract`, `read_file`, `write_file`, `search_files`, `patch`, `terminal` (só foreground). Kernel Python persistente por sessão. (fonte: code-exec.md § How It Works; § Persistent session kernel; § Platform Support)

---

## 2. Procedimentos

### 2.1 Habilitar/desabilitar toolsets e tools

```bash
hermes tools                               # curses UI, por plataforma (nível de tool)
hermes chat --toolsets "web,terminal"      # por sessão
hermes chat --toolsets debugging           # composite
hermes chat --toolsets all
hermes tools enable kanban --platform <p>  # kanban precisa ser explícito
```
In-session: `/tools list`, `/tools disable browser`, `/tools enable discord`. (fonte: tools.md § Using Toolsets; toolsets-ref.md § Configuring Toolsets; § Core Toolsets)

Config:
```yaml
toolsets:
  - hermes-cli
custom_toolsets:
  data-science: [file, terminal, code_execution, web, vision]
agent:
  disabled_toolsets: [catalog]   # exemplo documentado para remover o toolset catalog
```
(fonte: toolsets-ref.md § Per-platform (config.yaml); § Custom toolsets; § Core Toolsets)

Tool Gateway (Nous) por categoria: `hermes tools` → escolher **Nous Subscription**; ou `hermes setup --portal` / `hermes model`. Verificar: `hermes portal info`, `hermes portal tools`, `hermes status --full`. (fonte: tool-gateway.md § Get started)

### 2.2 Adicionar servidor MCP via CLI

```bash
hermes mcp add deepwiki --url https://mcp.deepwiki.com/mcp                # remoto, sem auth
hermes mcp add linear --url https://mcp.linear.app/mcp --auth oauth       # remoto, OAuth no browser
hermes mcp add filesystem --command npx --args -y @modelcontextprotocol/server-filesystem /home/user/projects
hermes mcp add codex --preset codex                                       # preset: command "codex", args ["mcp-server"]
```
- Após conectar, pergunta `Enable all N tools? [Y/n/select]`; `select` abre checklist e grava em `mcp_servers.<name>.tools.include` (mesmo com tudo marcado); `Y` deixa o filtro vazio. (fonte: mcp.md § Tool selection)
- HTTP sem `--auth oauth`: pergunta se precisa autenticação; "sim" pede bearer token salvo em `~/.hermes/.env` como `MCP_<NAME>_API_KEY` e só uma referência `${VAR}` no `config.yaml`. `--env KEY=VALUE` passa env a stdio; **`--args` deve vir por último**. (fonte: mcp.md § Adding a server from the command line)
- Se inalcançável, oferece salvar desabilitado; depois `hermes mcp test <name>`. Para carregar numa sessão já aberta: nova sessão ou `/reload mcp`. (fonte: mcp.md § Adding a server from the command line)
- Reabrir seleção: `hermes mcp configure <name>`. (fonte: mcp.md § Updating tool selection later)
- `hermes mcp install`, `hermes mcp catalog`, `hermes mcp picker` foram removidos (só imprimem o `hermes mcp add` equivalente); entradas antigas continuam válidas. (fonte: mcp.md § The MCP catalog was removed)
- Em chat, o agente pode `enable`/`authorize` servidores **já configurados** via `manage_connections` com alvo `mcp: true`; servidor novo só com `hermes mcp add`. (fonte: mcp.md § Adding a server from the command line; tools-ref.md § `connections` toolset)

### 2.3 Adicionar servidor MCP via `config.yaml` (exemplos completos)

stdio com env, filtro e recycling:
```yaml
mcp_servers:
  github:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "${env:GITHUB_TOKEN}"   # = "${GITHUB_TOKEN}", resolvido do .env do perfil
    tools:
      include: [list_issues, create_issue, update_issue, search_code]
      resources: false
      prompts: false
  playwright:
    command: "npx"
    args: ["-y", "@playwright/mcp@latest", "--headless"]
    idle_timeout_seconds: 900
    max_lifetime_seconds: 86400
```
(fonte: mcp-ref.md § Environment variable references; § Safe GitHub allowlist; mcp.md § Recycling memory-heavy stdio servers)

HTTP com header estático e blacklist:
```yaml
mcp_servers:
  stripe:
    url: "https://mcp.stripe.com"
    headers:
      Authorization: "Bearer ***"   # docs usam "***"; ${VAR} do .env é resolvido em headers
    tools:
      exclude: [delete_customer, refund_payment]
```
(fonte: mcp.md § Stripe server with dangerous actions removed; § Runtime `${ENV_VAR}` substitution)

HTTP OAuth (DCR/CIMD automático):
```yaml
mcp_servers:
  linear:
    url: "https://mcp.linear.app/mcp"
    auth: oauth
```
HTTP OAuth com cliente próprio (sem DCR — ex.: Asana V2, Google Drive MCP):
```yaml
mcp_servers:
  asana:
    url: https://mcp.asana.com/v2/mcp
    auth: oauth
    oauth:
      client_id: "${ASANA_CLIENT_ID}"
      client_secret: "${ASANA_CLIENT_SECRET}"
      redirect_host: localhost
      redirect_port: 27890     # registrar http://localhost:27890/callback no app
```
Depois: `hermes mcp login <name>` e restart ou `/reload mcp`. (fonte: mcp.md § Servers that need your own OAuth app (no DCR); § OAuth-authenticated HTTP servers; § Pitfall — providers that don't support automatic registration)

Desabilitar sem apagar: `enabled: false` (sem conexão, sem discovery, sem registro). (fonte: mcp-ref.md § `enabled: false`)

### 2.4 OAuth MCP em servidor headless (homelab)

Opções documentadas: (a) **Desktop** hospeda o callback e relaya ao gateway; (b) **paste-back**: no terminal interativo o Hermes imprime "Or paste the redirect URL here…" — abrir a URL, aprovar, colar a URL final (erro de conexão é esperado) ou só `?code=…&state=…`; (c) **device code**: `hermes mcp login <server> --flow device` (ou `oauth.flow: device`) se o authorization server anuncia `device_authorization_endpoint`; (d) **SSH port forward**: `ssh -N -L <port>:127.0.0.1:<port> user@host`; (e) **`oauth.redirect_uri`** público (Tailscale Funnel/reverse proxy) com `oauth.redirect_port` fixo; (f) gateway sem terminal: skill opcional `mcp-oauth-remote-gateway`. Não editar o config dentro da sessão para OAuth (auto-reload com timeout de 30 s); rode `hermes mcp login <server>` num terminal novo (espera 5 min, ou `oauth.timeout` + 15 s). (fonte: mcp.md § OAuth-authenticated HTTP servers; § Pitfall — config auto-reload race; mcp-ref.md § Device-code login (RFC 8628))

Re-auth: `hermes mcp login <server>`; `hermes mcp reauth` (inclui `reauth --all`). (fonte: mcp-ref.md § Device-code login (RFC 8628))

### 2.5 Filtrar e recarregar MCP

1. Editar `mcp_servers.<name>.tools.include`/`exclude` (globs como `"*_radar_*"`) ou `hermes mcp configure <name>`.
2. `/reload mcp` (ou nova sessão; o gateway aplica sozinho em ~1 min).
3. Verificar: `hermes mcp test <name>` — exit `0` conectou, `1` falhou, `3` não está no config, `2` erro de uso do argparse.
(fonte: mcp.md § Glob patterns; § Reloading; use-mcp.md § Step 3: verify MCP loaded)

Para servidores de plugin: `plugins.mcp_tools.<server>.include/exclude` (`include: []` desliga todas). (fonte: mcp.md § Discovery time)

### 2.6 Instalar / atualizar / remover skills

```bash
hermes skills browse [--source official]
hermes skills search kubernetes [--source skills-sh|well-known|github|browse-sh]
hermes skills inspect openai/skills/k8s
hermes skills install official/<category>/<skill>          # optional skills
hermes skills install openai/skills/k8s                     # GitHub
hermes skills install https://example.com/SKILL.md --name my-skill
hermes skills install <id> --force                          # só sobrepõe achados não-"dangerous"
hermes skills list [--source hub]
hermes skills check                                         # upstream mudou?
hermes skills update [name] [--force]                       # --force sobrescreve edição local
hermes skills audit                                         # re-scan de segurança
hermes skills uninstall <name>
hermes skills reset <name> [--restore [--yes]]              # bundled "user-modified"
hermes skills tap add|list|remove <owner/repo>
hermes skills opt-out [--remove] | opt-in --sync            # bundled seeding
hermes skills trust [path] | untrust                        # project skills
hermes skills                                               # TUI por plataforma (habilitar/desabilitar skills)
```
Os mesmos comandos funcionam como `/skills ...` em chat. (fonte: skills.md § Common commands; § Update lifecycle; § Bundled skill updates (`hermes skills reset`); § Starting with a blank slate; § Trusting a project; § Slash commands (inside chat); work-skills.md § Per-Platform Skill Management)

Bundles: `hermes bundles create <name> --skill a --skill b -d "..."`, `list`, `show`, `delete`, `reload`; arquivos em `~/.hermes/skill-bundles/<slug>.yaml`. (fonte: skills.md § Skill Bundles)

Criar skill manualmente: `mkdir -p ~/.hermes/skills/<cat>/<skill>` + `SKILL.md`; testar com `hermes chat -q "/my-skill ..."`. Ou `/learn <fonte>`. (fonte: work-skills.md § Creating Your Own Skill; skills.md § Learning a skill from sources (`/learn`))

### 2.7 Configurar settings/segredos de skills

- Segredos: frontmatter `required_environment_variables` (`name`, `prompt`, `help`, `required_for`). Hermes pede o valor de forma segura **só no CLI local** ao carregar a skill; mensageria nunca pede segredo no chat — manda usar `hermes setup` ou `~/.hermes/.env`. Valores declarados passam automaticamente para `execute_code` e `terminal`. (fonte: skills.md § Secure Setup on Load)
- Settings não secretos: `metadata.hermes.config` (`key`, `description`, `default`, `prompt`), gravados em `skills.config.*`. `hermes config migrate` pergunta os pendentes; `hermes config show` exibe; `hermes skills config <skill>` interativo; `hermes config get skills.config --json`. (fonte: skills.md § Skill Config Settings; work-skills.md § Configuring Skill Settings)
- Variáveis não-skill para sandboxes: `terminal.env_passthrough`. (fonte: code-exec.md § Skill Environment Variable Passthrough)

### 2.8 Google Workspace de ponta a ponta (servidor headless)

O fluxo é conduzido pelo agente via terminal e funciona em CLI, Telegram, Discord etc. (fonte: gws-SKILL.md § First-Time Setup; setup.py docstring)

0. Rodar com o Python do ambiente Hermes (não um Python de sistema). Atalho:
   `GSETUP="python ${HERMES_HOME:-$HOME/.hermes}/skills/productivity/google-workspace/scripts/setup.py"`
   Checar: `$GSETUP --check` → `AUTHENTICATED` = pronto (exit 0; senão exit 1). (fonte: gws-SKILL.md § Step 0; setup.py `main`)
1. Triagem: só e-mail → usar skill `himalaya` (Gmail App Password, sem projeto GCP). Conta com **Advanced Protection** → admin do Workspace precisa liberar o client ID. (fonte: gws-SKILL.md § Step 1)
2. Google Cloud Console: criar/selecionar projeto; habilitar **Gmail API, Google Calendar API, Google Drive API, Google Sheets API, Google Docs API, People API**; Credentials → Create Credentials → **OAuth 2.0 Client ID**, tipo **"Desktop app"**; se o app está em **Testing**, adicionar a conta em `https://console.cloud.google.com/auth/audience` → Audience → Test users; baixar o JSON. No CLI, não enviar um caminho começando com `/` sozinho (vira slash command). (fonte: gws-SKILL.md § Step 2)
3. `$GSETUP --client-secret /path/to/client_secret.json` → valida JSON (aceita chave `installed` **ou** `web`) e copia para `~/.hermes/google_client_secret.json` (0600). Se o usuário colar client ID/secret crus, o agente escreve um JSON Desktop e aponta `--client-secret` para ele. (fonte: setup.py `store_client_secret`; gws-SKILL.md § Step 2)
4. `$GSETUP --auth-url` → imprime a URL de autorização (`access_type=offline`, `prompt=consent`, PKCE com code verifier) e grava `state`/`code_verifier`/`redirect_uri` em `~/.hermes/google_oauth_pending.json`. Redirect URI fixa **`http://localhost:1`** (OOB foi descontinuado pelo Google): o navegador vai falhar após aprovar — é esperado; copiar a URL **inteira** da barra de endereço. (fonte: setup.py `get_auth_url`, `REDIRECT_URI`; gws-SKILL.md § Step 3)
5. `$GSETUP --auth-code "URL_OU_CODIGO"` → aceita a URL completa (checa `state`; mismatch = erro) ou só o código; aceita escopos parciais (`OAUTHLIB_RELAX_TOKEN_SCOPE=1`), grava só os escopos realmente concedidos, salva `~/.hermes/google_token.json` (0600) e apaga o pending. (fonte: setup.py `exchange_auth_code`)
6. `$GSETUP --check` (ou `--check-live`, que faz uma chamada real `calendarList().list` e detecta `disabled_client`/`invalid_client`). (fonte: setup.py `check_auth_live`; gws-SKILL.md § Step 5)
7. Uso: `GAPI="python ${HERMES_HOME:-$HOME/.hermes}/skills/productivity/google-workspace/scripts/google_api.py"`; ex.: `$GAPI gmail search "is:unread" --max 10`, `$GAPI calendar list`, `$GAPI drive search ...`, `$GAPI sheets get SHEET_ID "Sheet1!A1:D10"`, `$GAPI docs get DOC_ID`, `$GAPI contacts list --max 20`. Se `gws` está instalado, `google_api.py` o usa apontando para o mesmo `~/.hermes/google_token.json` (sem `gws auth login`). (fonte: gws-SKILL.md § Usage; § Notes)
8. Dependências ausentes: `$GSETUP --install-deps` (sincroniza o extra `google` via PM; reinicie o Hermes e rode o OAuth de novo). (fonte: setup.py `install_deps`; gws-SKILL.md § First-Time Setup)
9. Revogar: `$GSETUP --revoke` (POST em `https://oauth2.googleapis.com/revoke`, apaga token e pending). Re-auth = `--revoke` + passos 4–6. (fonte: setup.py `revoke`; gws-SKILL.md § Troubleshooting)

> ATENÇÃO: o `SKILL.md` instrui `--auth-url --services <lista> --format json`, `--auth-code ... --format json`, um campo `auth_url`, `fresh_auth_url` e o arquivo `~/.hermes/google_oauth_last_url.txt`. **Nada disso existe no `setup.py` deste commit** (argparse aceita só `--check`, `--check-live`, `--client-secret`, `--auth-url`, `--auth-code`, `--revoke`, `--install-deps`, mutuamente exclusivos); passar `--services`/`--format` deve falhar no argparse. Use os comandos sem esses flags. Ver §7.

Alternativa via MCP (não é a skill): servidores Google hospedados (Gmail, Calendar) via `auth: oauth` — Hermes adiciona `access_type=offline` e `prompt=consent` quando o issuer é `accounts.google.com`. O Drive MCP oficial (`https://drivemcp.googleapis.com/mcp/v1`) rejeita DCR (400) → exige `oauth.client_id`/`client_secret` próprios + `hermes mcp login googledrive`. (fonte: mcp.md § OAuth-authenticated HTTP servers; § Pitfall — providers that don't support automatic registration)

---

## 3. Parâmetros

### 3.1 Toolsets core

"Default" = presença em `hermes-cli` (e por herança nas plataformas de mensageria iguais a ele).

| Toolset | Tools | Default | Requisito / env |
|---|---|---|---|
| `browser` | `browser_exec`, `browser_cdp`, `browser_dialog`, `browser_vault` | on (gated) | `browser_exec` exige toolset `terminal`; `browser_cdp`/`browser_dialog` só com endpoint CDP (`/browser connect`, `BROWSER_CDP_URL`, `browser.cdp_url`) |
| `clarify` | `clarify` | on | — |
| `code_execution` | `execute_code` | on (gated) | — |
| `connections` | `manage_connections` | só se Nous Portal habilitou connectors (claim `managed_tools`) | identidade Nous |
| `cronjob` | `cronjob_manage` | on (gated) | — |
| `delegation` | `delegate_task` | on | — |
| `file` | `patch`, `read_file`, `search_files`, `write_file` | on | — |
| `computer_use` | `computer_use` | on (gated) | `cua-driver` no `$PATH` |
| `image_gen` | `image_generate` | on | `FAL_KEY` / `OPENAI_API_KEY` / Codex OAuth / xAI OAuth / `KREA_API_KEY` (ou Tool Gateway) |
| `video_gen` | `video_generate`, `xai_video_edit`, `xai_video_extend` | off (opt-in) | plugin backend + credencial (`XAI_API_KEY`, `FAL_KEY`, `OPENROUTER_API_KEY`, `DEEPINFRA_API_KEY`) |
| `kanban` | 14 tools `kanban_*` | off; não entra por `all` | `HERMES_KANBAN_TASK` ou toolset `kanban` explícito |
| `memory` | `memory` | on | — |
| `desktop_ui` | 11 tools (`read_terminal`, `desktop_preview`, …) | só sessões do app desktop | — |
| `project` | `desktop_project` | desktop/GUI | — |
| `catalog` | `manage_catalog` | só desktop; fora de `all`; deferido | — |
| `safe` | `image_generate`, `vision_analyze`, `web_extract`, `web_search` | composite | — |
| `search` | `web_search` | — | ver `web` |
| `session_search` | `session_search` | on | — |
| `skills` | `skill_manage`, `skill_view`, `skills_list` | on | — |
| `terminal` | `process_manage`, `terminal` | on | — |
| `todo` | `todo_list` | on | — |
| `tts` | `text_to_speech` | on | provider (ou Tool Gateway) |
| `vision` | `vision_analyze` | on | — |
| `video` | `video_analyze` | off (opt-in) | — |
| `web` | `web_extract`, `web_search` | on | `EXA_API_KEY` ou `PARALLEL_API_KEY` ou `FIRECRAWL_API_KEY` ou `TAVILY_API_KEY` ou `PERPLEXITY_API_KEY` ou `KEENABLE_API_KEY` (ou `web.backend: nous`) |
| `x_search` | `x_search` | off (opt-in) | `XAI_API_KEY` ou OAuth xAI Grok (SuperGrok/Premium+) |
| `discord` / `discord_admin` | `discord` / `discord_admin` | só `hermes-discord` | `DISCORD_BOT_TOKEN` (+ permissões do bot) |
| `coding` | composite (file+terminal+search+web+skills+browser+todo+memory+session_search+clarify+code_execution+delegation+vision) | composite | — |
| `debugging` | composite (file+terminal+web) | composite | — |

(fonte: toolsets-ref.md § Core Toolsets; § Platform Toolsets; tools-ref.md § `browser` toolset; § `image_gen` toolset; § `video_gen` toolset; § `web` toolset; § `x_search` toolset; § `discord` toolset; § `connections` toolset)

Seleção de provider (Tool Gateway): `web.backend`, `web.search_backend`, `web.extract_backend`, `image_gen.provider`, `image_gen.model`, `tts.provider`, `stt.provider`, `browser.cloud_provider` — valor `nous` = gateway. Uma vez gravada, a seleção manda; uma chave no `.env` **não** muda a rota. `use_gateway: true` é legado. Self-hosted: `TOOL_GATEWAY_DOMAIN`, `TOOL_GATEWAY_SCHEME`, `TOOL_GATEWAY_USER_TOKEN`, `TOOL_GATEWAY_URL`, `CONNECTOR_GATEWAY_URL`, `FIRECRAWL_GATEWAY_URL`. (fonte: tool-gateway.md § One selection key per tool category; § Legacy `use_gateway` flag (deprecated); § Self-hosted gateway (advanced))

### 3.2 Chaves de servidor MCP (`mcp_servers.<name>.*`)

| Chave | Default | Efeito |
|---|---|---|
| `command` / `args` / `env` | — | stdio: executável, args, env passado (só env explícito + baseline seguro) |
| `cwd` | dir da sessão (se fixado) senão dir do processo | diretório do processo stdio |
| `url` / `headers` | — | HTTP: endpoint e headers |
| `transport` | Streamable HTTP | `sse` força SSE |
| `ssl_verify` | `true` | `false` desliga (inseguro) ou caminho de CA PEM |
| `client_cert` / `client_key` | — | mTLS: PEM combinado, `[cert,key]` ou `[cert,key,password]` |
| `identity_header` | — | `{name, value_from: static\|profile, value}`; header explícito em `headers` vence |
| `enabled` | `true` | `false` = sem conexão/discovery/registro |
| `timeout` | `300` | timeout de chamada de tool (s) |
| `connect_timeout` | `60` | timeout de conexão inicial e handshake `initialize` (s) |
| `protocol` | `auto` | `auto` / `stateless` / `legacy` |
| `supports_parallel_tool_calls` | `false` | permite chamadas concorrentes (overlap real só em Streamable HTTP com sampling e elicitation desligados) |
| `single_instance` | — | stdio com um único filho no sistema |
| `skip_preflight` | `false` | pula probe de content-type HTTP |
| `keepalive_interval` | HTTP `180`; stdio desligado | ping de liveness (mínimo 5 s) |
| `lazy` | `false` | registra do cache, conecta na 1ª chamada |
| `idle_timeout_seconds` / `max_lifetime_seconds` | `0` (nunca) | recicla stdio (também aceito sob `lifecycle:`) |
| `tools.include` / `tools.exclude` | — | allow/deny list (exato ou glob); `include` vence |
| `tools.resources` / `tools.prompts` | `true` | wrappers de resources/prompts |
| `auth` | — | `oauth` = OAuth 2.1 + PKCE (só HTTP) |
| `oauth.client_id` / `client_secret` / `token_endpoint_auth_method` / `client_name` | — | cliente pré-registrado |
| `oauth.redirect_host` / `redirect_port` / `redirect_uri` | loopback `127.0.0.1`, porta aleatória ou 27890–27894 (CIMD) | callback |
| `oauth.flow` | browser PKCE | `device` = RFC 8628 |
| `oauth.timeout` | `300` | espera da aprovação |
| `oauth.scope` / `user_agent` / `client_metadata_url` / `cimd` | — / `Hermes-Agent/<version>` / doc oficial / auto | escopo, UA do token endpoint, CIMD próprio, `cimd: false` força DCR |
| `sampling.enabled` | `true` | permitir `sampling/createMessage` |
| `sampling.model` | — | override de modelo |
| `sampling.max_tokens_cap` | `4096` | máx. tokens por resposta |
| `sampling.timeout` | `30` | s por request |
| `sampling.max_rpm` | `10` | rate limit |
| `sampling.max_tool_rounds` | `5` | profundidade de loop |
| `sampling.allowed_models` | `[]` (qualquer) | allowlist |
| `sampling.log_level` | `info` | `debug`/`info`/`warning` |
| `elicitation.enabled` / `elicitation.timeout` | `true` / `300` | pedidos de input do servidor |
| `events` | `false` | tools de eventos (exige `platforms.webhook.extra.public_url` HTTPS + gateway) |
| `trust` | `full` | `untrusted` = toda chamada pede aprovação; valor desconhecido = `untrusted` |
| `tool_costs` / `spend_limit` / `cost_unit` | — / `0` (sem limite) / `credits` | custo por tool e orçamento por chat |

Globais: `mcp.discovery_concurrency` (`4`; `0` = ilimitado), `plugins.mcp_tools.<server>.include/exclude`. (fonte: mcp-ref.md § Root config shape; § Server keys; § Optional per-server keys; mcp.md § Common keys; § MCP Sampling Support; § MCP Elicitation Support; § Discovery time; § Parallel Tool Calls)

### 3.3 Chaves de skills (`skills.*`)

| Chave | Default | Efeito |
|---|---|---|
| `skills.external_dirs` | — | diretórios extras (aceita `~` e `${VAR}`); inexistentes são ignorados |
| `skills.create_dir` | `~/.hermes/skills/` | onde `skill_manage create` escreve |
| `skills.trusted_project_dirs` | — | repos confiáveis (via `hermes skills trust`) |
| `skills.project_discovery` | ativo | `false` desliga project skills |
| `skills.write_approval` | `false` | `true` = writes de `skill_manage` ficam em `~/.hermes/pending/skills/` |
| `skills.guard_agent_created` | não documentado aqui | scanner de conteúdo para skills do agente |
| `skills.tier1_advisory` | ligado se binário no PATH | `false` desliga o scan advisory SkillEvaluator |
| `skills.config.*` | — | settings declarados pelas skills |

Frontmatter: `name`, `description`, `version`, `platforms` (`macos`/`linux`/`windows`), `required_environment_variables`, `required_credential_files`, `metadata.hermes.{tags, category, config, fallback_for_toolsets, fallback_for_tools, requires_toolsets, requires_tools, related_skills}`. (fonte: skills.md § SKILL.md Format; § Conditional Activation (Fallback Skills); § External Skill Directories; § Redirecting Skill Creation; § Trusting a project; § Gating agent skill writes; § Advisory SkillEvaluator scan; gws-SKILL.md frontmatter)

### 3.4 Code execution (`code_execution.*`)

| Recurso/chave | Default | Nota |
|---|---|---|
| `code_execution.mode` | `project` | `project` = cwd da sessão + `VIRTUAL_ENV`/`CONDA_PREFIX`; `strict` = staging temp + `sys.executable` |
| `code_execution.timeout` | `300` s | SIGTERM, SIGKILL após 5 s |
| `code_execution.max_tool_calls` | `50` | erro ao atingir |
| Stdout | 50 KB | head+tail inline; completo em `~/.hermes/cache/exec/` |
| Stderr | 10 KB | incluído em exit ≠ 0 |
| `code_execution.kernel_idle_timeout` | `1800` s | reaping do kernel |
| `code_execution.max_session_kernels` | `4` | evicção do mais antigo |
| `terminal.env_passthrough` | — | allowlist de env para `execute_code` e `terminal` |

Resposta sempre traz `status` (success/error/timeout/interrupted), `output`, `tool_calls_made`, `duration_seconds`. `code_execution.kernel_mode` não é mais um switch. (fonte: code-exec.md § Execution Mode; § Resource Limits; § State Between Calls (the session kernel); § Error Handling; § Persistent session kernel)

### 3.5 Tool Search (`tools.tool_search.*`)

| Chave | Default | Efeito |
|---|---|---|
| `enabled` | `auto` | `auto`/`on` ativam com qualquer tool deferida; `off` desliga |
| `threshold_pct` | `5` | orçamento da listagem (% do contexto) |
| `search_default_limit` | `5` | hits por query |
| `max_search_limit` | `25` | teto (1–50) |
| `listing` | `auto` | manifesto nome+descrição |
| `listing_max_tokens` | `4000` | teto absoluto (200–60000) |
| `defer` | lista curada (`computer_use`, `session_search`, `image_generate`, `todo_list`, `process_manage`, `cronjob_manage`, `text_to_speech`, `manage_connections`, `manage_catalog`, helpers desktop) | `[]` = tudo eager |
| `tools.connectors.enabled` | `true` | `false` = nunca usa connectors |
| `nous.guest` | — | `false` = não cria identidade Nous gratuita |

(fonte: tool-search.md § Configuration; § Connectors (remote tools))

### 3.6 Google Workspace (constantes de `setup.py`)

| Item | Valor |
|---|---|
| Tipo de cliente OAuth | Desktop app (aceita JSON com `installed` ou `web`) |
| Redirect URI | `http://localhost:1` |
| Escopos (sempre todos os 8) | `gmail.readonly`, `gmail.send`, `gmail.modify`, `calendar`, `drive`, `contacts.readonly`, `spreadsheets`, `documents` (prefixo `https://www.googleapis.com/auth/`) |
| Parâmetros de auth | `access_type="offline"`, `prompt="consent"`, PKCE (`autogenerate_code_verifier=True`) |
| Token | `$HERMES_HOME/google_token.json` (default `~/.hermes/`), 0600, escrita atômica |
| Client secret | `$HERMES_HOME/google_client_secret.json`, 0600 |
| Sessão pendente | `$HERMES_HOME/google_oauth_pending.json` (apagada após troca/revoke) |
| APIs a habilitar | Gmail, Calendar, Drive, Sheets, Docs, People |

`HERMES_HOME` vem de `hermes_constants` ou, em fallback, de `$HERMES_HOME` / `~/.hermes`; o token é por perfil ("Profile-scoped token location"). (fonte: setup.py constantes `SCOPES`, `REDIRECT_URI`, `TOKEN_PATH`, `CLIENT_SECRET_PATH`, `PENDING_AUTH_PATH`; _secure_storage.py `write_private_json`; _hermes_home.py; gws-SKILL.md § Step 2)

---

## 4. Armadilhas e avisos

- **Custo de contexto dos schemas**: muitos MCP/plugin tools consomem fração grande do contexto a cada turno → Tool Search (tiers 0/1/2; tier 2 quando nem nomes cabem, ex.: Cloudflare ~3.300 tools ≈ 32K tokens só de nomes). Custos: round trip extra em tool fria, sem cache de system prompt para schemas deferidos, dependência da qualidade do modelo, e editar toolsets no meio da sessão invalida o prompt cache. Para API flat enorme, filtrar com globs `exclude`. (fonte: tool-search.md § When does it activate?; § Trade-offs that don't go away; mcp.md § Glob patterns)
- **Conjunto de tools congelado por sessão**: credencial/daemon que surge no meio da sessão só é visto após `/reload mcp`, `/new` ou compactação. (fonte: mcp.md § Reloading)
- **Falhas "silenciosas"**: servidor que falha continua fora do registry; o resumo em `agent.log` nomeia cada falha (`MCP: registered 116 tool(s) from 4 server(s) (2 failed: ...)`) ou `not attempted (in retry cooldown)`. Servidor que esgota tentativas fica **parked** (tools removidas; nova tentativa após 5 min, dobrando até 1 h). Gateway/`/reload`/self-probe **nunca abrem browser**: refresh token morto deixa o servidor parked com aviso em `gateway.log`. Header estático recusado (401/403) estaciona e **não re-tenta** até mudar o token. (fonte: mcp.md § MCP server not connecting; § Reloading)
- **OAuth enganoso (Drive/Atlassian)**: servidores sem DCR servem `tools/list` sem auth, então parece funcionar mas toda chamada real dá timeout; precisa cliente próprio. Servidores que só pedem auth em `tools/call` devolvem `needs_reauth`. (fonte: mcp.md § Pitfall — providers that don't support automatic registration; § Servers that only ask for auth at call time)
- **WAF bloqueando `127.0.0.1`** no redirect → `oauth.redirect_host: localhost`. WAF que 403 em request sem header → Hermes já manda `User-Agent: Hermes-Agent/<version>`. (fonte: mcp.md § Pitfall — WAF rejects `127.0.0.1` redirect URIs; mcp-ref.md § Optional per-server keys)
- **Env não passado a stdio**: só `env` explícito + baseline seguro. `${VAR}` ausente no `.env` do perfil: em `env` de stdio cuja entrada inteira é uma referência, a entrada é omitida; em `url`/`headers` de servidor remoto, o connect **falha fechado** com `MCP server 'name': ${VAR} in url/headers is not set in this profile's .env or secret source`; nos demais casos fica o placeholder literal. (fonte: mcp.md § Stdio env filtering; mcp-ref.md § Environment variable references)
- **Timeouts**: tool call `timeout` 300 s; `connect_timeout` 60 s; ondas de discovery 120 s / passe 300 s; auto-reload de config dentro da sessão 30 s (insuficiente para OAuth); login OAuth 5 min (`oauth.timeout`); elicitation 300 s; sampling 30 s. (fonte: mcp-ref.md § Server keys; mcp.md § Discovery time; § Pitfall — config auto-reload race; § MCP Elicitation Support)
- **Colisão de nomes**: prefixo de servidor evita colisão com built-ins; servidor MCP nomeado igual a toolset built-in (`browser`, `web`) resolve para built-in **mais** as tools do servidor. Skills: no mesmo diretório, nomes duplicados → `Ambiguous skill name ...`; entre diretórios vence a precedência (cópia sombreada é logada). Bundle com mesmo slug de skill vence. (fonte: mcp.md § How Hermes registers MCP tools; toolsets-ref.md § MCP server toolsets; skills.md § Duplicate skill names; § Behavior)
- **Replay após expirar sessão** (servidor `trust: full`): só tools `readOnlyHint: true` são reenviadas; as demais retornam `outcome_uncertain` — verificar antes de repetir. (fonte: mcp-ref.md § Server keys)
- **Skills — segurança/confiança**: níveis `builtin`, `official`, `trusted`, `community`; `--force` sobrepõe só achados caution/warn, **nunca** `dangerous`. Project skills `dangerous` são quarantinadas. Diretórios externos **não** são barreira de escrita. Linter advisory do `skill_manage` (`incident-log-shape`, `references-sprawl` > 60 arquivos, `oversized-body` > ~24k chars) só avisa. (fonte: skills.md § Trust levels; § Security scanning and `--force`; § Scan-time quarantine; § How it works; § What a skill entry looks like)
- **Skill editada localmente** não é atualizada por `hermes update`/`skills update` (user-modified); use `hermes skills reset`. GitHub API sem token: 60 req/h → `GITHUB_TOKEN`. (fonte: skills.md § Bundled skill updates; § Update lifecycle)
- **Google — modo "Testing"**: a documentação só diz para adicionar a conta como test user (senão `Error 403: access_denied`). **Expiração de token em modo Testing: não documentado.** Requisitos de tela de consentimento além disso: não documentados. (fonte: gws-SKILL.md § Step 2; § Step 3)
- **Google — escopos**: `setup.py` sempre pede os 8 escopos; se o usuário desmarcar algum, `--check` mostra `AUTHENTICATED (partial)`. Novas capacidades de escrita (Drive write/delete, Docs create/edit) exigem `--revoke` e re-autorização. (fonte: setup.py `check_auth`; gws-SKILL.md § Troubleshooting)
- **Google — código expira / aba antiga**: `--auth-code` falha com "The code may have expired. Run --auth-url to get a fresh URL." (o `fresh_auth_url` prometido no SKILL.md não existe no script). (fonte: setup.py `exchange_auth_code`)
- **Google — regras de ação**: nunca enviar e-mail, criar/apagar eventos, apagar/compartilhar arquivos ou modificar Docs/Sheets sem confirmação; horários de Calendar exigem offset/`Z`. (fonte: gws-SKILL.md § Rules)

---

## 5. Diagnóstico (sintoma → causa → correção → verificação)

| Sintoma | Causa provável | Correção | Verificação |
|---|---|---|---|
| Servidor MCP não conecta | deps MCP ausentes; `npx`/`uvx`/node ausente; endpoint inalcançável; auth errada; `enabled: false` | `cd ~/.hermes/hermes-agent && python -c "import pm; pm.sync_venv(['mcp'], explicit=True)"`; `node --version`; `npx --version`; corrigir config | `hermes mcp test <name>` (exit 0); resumo `MCP: registered ...` em `agent.log`; `hermes logs --level debug` mostra endpoint de cada tentativa |
| HTTP 400/405 no `initialize` | endpoint só SSE ou proxy rejeita | `transport: sse` | `hermes mcp test <name>` mostra status + URL + início do body |
| HTTP 401/403 | token/OAuth inválido; header estático recusado (servidor parked) | atualizar token no `.env`/config; `hermes mcp login <server>` | `/reload mcp`; `hermes mcp test` |
| `Registration failed: 404` / `Authorization server metadata issuer mismatch` | metadata/DCR bloqueada por WAF ou issuer divergente | `oauth.user_agent`, cliente pré-registrado, checar URL | `hermes mcp login <server>` |
| Login OAuth aparenta ok mas toda chamada dá timeout | servidor sem DCR (Google Drive, Atlassian) | `oauth.client_id`/`client_secret` próprios | `hermes mcp login` checa se o token chegou ao disco |
| Tools esperadas não aparecem | filtro `include`/`exclude`; `resources/prompts: false`; servidor não suporta capacidade; servidor desabilitado; conectou fora da sessão | ajustar filtro; `hermes mcp configure`; `/reload mcp` ou nova sessão | perguntar "Tell me which MCP-backed tools are available right now."; banner/painel (`lazy` aparece como `N tool(s) (lazy, starts on first use)`) |
| Tool built-in ausente | sem API key/credencial (gated por `check_fn`), tool desligada em `hermes tools`, toolset não incluso na plataforma, opt-in (`video`, `video_gen`, `x_search`, `kanban`), seleção de provider sem key (ex.: `image_gen is configured to use fal ... but FAL_KEY is not set`) | configurar env (`EXA_API_KEY`, `FAL_KEY`, `XAI_API_KEY`...), `hermes tools`, `--toolsets`; depois `/reload mcp` ou `/new` | `hermes tools`; `/tools list`; `hermes portal info`/`hermes status --full` para rotas do gateway |
| Skill não encontrada | não instalada; restrita por `platforms`; escondida por `fallback_for_*`/`requires_*`; desabilitada para a plataforma (`hermes skills`); project skill sem trust ou quarantinada; nome ambíguo; plugin skill (não listada) | `hermes skills install ...`; `hermes skills trust`; usar caminho relativo ou `plugin:skill`; `hermes skills reset <name> --restore` para bundled apagada | `hermes skills list`; `/skills search <x>` |
| Skill recém-instalada não aparece na sessão | system prompt fixo por cache | próxima mensagem já recebe nota da nova skill; `/reload skills` atualiza slash commands; `/reset` ou `--now` (ver §7) | `/skills list` |
| Skill pede segredo no Telegram/WhatsApp | mensageria não coleta segredo | pôr a var em `~/.hermes/.env` ou `hermes setup` localmente | carregar a skill de novo |
| `execute_code` não vê variável | env scrubbing (`KEY`, `TOKEN`, `SECRET`, `PASSWORD`, `CREDENTIAL`, `PASSWD`, `AUTH`; `HERMES_*` fora dos 4 permitidos) | `terminal.env_passthrough` ou `required_environment_variables`; `reset: true` no kernel | log debug `execute_code: dropped N non-allowlisted HERMES_* var(s)` |
| Google `NOT_AUTHENTICATED` | sem `google_token.json` | passos 2–5 do setup | `$GSETUP --check` |
| Google `REFRESH_FAILED` / `TOKEN_REVOKED` | token revogado/expirado (`invalid_grant`) | refazer `--auth-url` + `--auth-code` | `--check` |
| Google `OAUTH_CLIENT_DISABLED` / `LIVE_CHECK_FAILED` | cliente OAuth ou conta desabilitados | checar Cloud Console/conta; **não** re-tentar com conta desabilitada; criar novo cliente | `$GSETUP --check-live` |
| `HttpError 403: Insufficient Permission` / `AUTHENTICATED (partial)` | escopo faltando | `$GSETUP --revoke` + re-autorizar | `--check` sem "partial" |
| `HttpError 403: Access Not Configured` | API não habilitada | habilitar no Cloud Console | repetir comando |
| `Error 403: access_denied` no consentimento | app em Testing sem test user | adicionar em `https://console.cloud.google.com/auth/audience` | refazer `--auth-url` |
| `ModuleNotFoundError` | extra `google` ausente | `$GSETUP --install-deps` e reiniciar Hermes | `--check` |

(fonte: mcp.md § Troubleshooting; § Remote (HTTP) server rejects the connection; § Lazy start; use-mcp.md § Troubleshooting by symptom; § Step 3: verify MCP loaded; mcp-ref.md § Optional per-server keys; tool-gateway.md § One selection key per tool category; skills.md § Skills added during a conversation; § Platform-Specific Skills; § Secure Setup on Load; code-exec.md § Security; § `HERMES_*` variables in the child; setup.py `check_auth`, `check_auth_live`, `exchange_auth_code`, `_load_pending_auth`; gws-SKILL.md § Troubleshooting; gws-doc.md § Troubleshooting)

---

## 6. Segurança

- **Confiança MCP**: `trust: full` (default) vs `untrusted` (toda chamada pede aprovação Allow Once / Session / Always; Always grava `mcp:<server>/<tool>` em `command_allowlist`; anotações `readOnlyHint` de servidor untrusted são ignoradas). YOLO (`/yolo`, `--yolo`) e `approvals.mode: off` pulam o prompt untrusted mas **não** o `spend_limit`. Onde ninguém pode responder (cron, `hermes chat -q`), chamada que cruza o limite é recusada. (fonte: mcp-ref.md § Server keys; mcp.md § Tool costs and spend limits)
- **Filtragem como controle**: allowlist (`tools.include`) para sistemas financeiros/destrutivos; desligar `resources`/`prompts`; escopo estreito (filesystem num diretório). (fonte: mcp.md § Config-level exposure control; use-mcp.md § Safe usage recommendations)
- **Sampling**: desligar (`sampling.enabled: false`) para servidor não confiável; há rate limit, timeout e limite de rounds. (fonte: mcp.md § MCP Sampling Support)
- **Sanitização**: caracteres Unicode TAG (U+E0000–U+E007F) removidos de resultados, resources e descrições; `_meta` com prefixos reservados descartado. (fonte: mcp.md § Tool-result sanitization and `_meta`)
- **OAuth**: tokens 0600; refresh token preso ao issuer original (troca de issuer descarta o refresh); RFC 9207 (`iss`) verificado; conexões OAuth nunca compartilhadas entre perfis em gateway multiplexado. (fonte: mcp.md § OAuth-authenticated HTTP servers; mcp-ref.md § OAuth 2.1 authentication)
- **Deep link `hermes://mcp/install`**: nunca instala sozinho; diálogo de confirmação com config completo, alerta extra para `command`; não sobrescreve nomes. (fonte: mcp-ref.md § Add to Hermes link)
- **Env de subprocessos**: stdio MCP recebe só `env` explícito + baseline. `execute_code` roda com ambiente mínimo (remove nomes contendo `KEY`, `TOKEN`, `SECRET`, `PASSWORD`, `CREDENTIAL`, `PASSWD`, `AUTH`; `HERMES_*` só `HERMES_HOME`, `HERMES_PROFILE`, `HERMES_CONFIG`, `HERMES_ENV`); não pode chamar `execute_code`, `delegate_task` nem tools MCP; credenciais de provider gerenciadas pelo Hermes nunca podem ser re-permitidas. Gateway aprova o script inteiro antes de rodar; CLI/TUI/Desktop/ACP local só pergunta nas chamadas `terminal()`. (fonte: mcp.md § Stdio env filtering; code-exec.md § Execution Mode; § Security)
- **Webhook/eventos MCP**: runs disparados por eventos usam o toolset restrito de webhook (`hermes-webhook`); cada assinatura exige aprovação. (fonte: mcp.md § MCP Events (experimental); toolsets-ref.md § Platform Toolsets)
- **Skills de terceiros**: scanner (exfiltração, prompt injection, comandos destrutivos, supply-chain); quarantine em `.hub/quarantine/`; `lock.json` registra URL, hash, versão do scanner, achados; installs por URL/GitHub copiam só `SKILL.md` + arquivos referenciados. Scan advisory NVIDIA SkillEvaluator Tier 1 opcional (não bloqueia). Project skills exigem `hermes skills trust` e são re-escaneadas por hash (cache em `~/.hermes/cache/project_skill_scans/`). Gate `skills.write_approval`; `hermes curator lock <skill>` impede alterações pelo agente. Taps novos = `community`; promover exige PR em `TRUSTED_REPOS` (`tools/skills_guard.py`). (fonte: skills.md § Skill Directory Structure; § Advisory SkillEvaluator scan; § Scan-time quarantine; § Gating agent skill writes; § Trust levels for taps)
- **Credenciais Google**: `google_client_secret.json`, `google_token.json` e `google_oauth_pending.json` em `$HERMES_HOME`, gravados atomicamente com modo 0600 desde a criação (corrige permissões frouxas ao sobrescrever). O token contém `client_id`, `client_secret`, `refresh_token`, `token_uri` (exigidos por `gws_bridge.py`). Revogação remota via `--revoke`. Não há menção a criptografia em repouso: não documentado. (fonte: _secure_storage.py `write_private_json`; gws_bridge.py `refresh_token`; setup.py `revoke`)

---

## 7. Lacunas e contradições

1. **Prefixo de tools MCP**: `mcp.md` (§ How Hermes registers MCP tools) e `use-mcp.md` (exemplo `mcp_chrome_devtools_win_list_pages`) e `tool-search.md` (exemplos `mcp_github_create_issue`) usam `mcp_<server>_<tool>`; `mcp-ref.md` (§ Tool naming), `tools-ref.md` (§ MCP Tools tip) e `toolsets-ref.md` usam `mcp__<server>__<tool>`. A referência explica que o duplo underscore "matches the convention used by Claude Code, Codex, and OpenCode" — tende a ser o atual, mas não confirmado no código aqui.
2. **Nomes de tools**: `tools.md` cita `process`, `todo`, `cronjob` (e exemplos `process(action="list")`); `tools-ref.md`/`toolsets-ref.md`/`tool-search.md` citam `process_manage`, `todo_list`, `cronjob_manage`.
3. **Google `setup.py` vs `SKILL.md`**: SKILL.md documenta `--services`, `--format json`, campo `auth_url`, `fresh_auth_url`, `~/.hermes/google_oauth_last_url.txt` — ausentes no script (grep confirmou). O script não restringe escopos por serviço (sempre os 8). Por outro lado `--check-live` existe no script e não está no SKILL.md. O docstring do script ainda diz "User pastes the code" e a mensagem de erro diz "missing 'installed' key" embora aceite `web`.
4. **Google — doc do site vs SKILL.md**: `gws-doc.md` lista menos comandos (sem `drive upload/download/share/delete`, `sheets create`, `docs create/append`) e não cita `gws` bridge em detalhe; ambos não documentam expiração de refresh token em app "Testing" nem verificação da tela de consentimento.
5. **Efeito de instalar skill na sessão aberta**: `work-skills.md` diz que vale em novas sessões (ou `/reset` / `--now`); `skills.md` (§ Skills added during a conversation) diz que a próxima mensagem já recebe nota com a nova skill. O flag `--now` não aparece em `skills.md`.
6. **Catálogo inconsistente**: `work-skills.md` instala `official/research/arxiv` e `official/creative/songwriting-and-ai-music`, mas `skills-cat.md` lista `arxiv` e `songwriting-and-ai-music` como **bundled**; e lista `ascii-art`/`excalidraw` como exemplos de bundled, mas `opt-skills-cat.md` os põe como **optional**.
7. **`manage_connections` e MCP install**: `tool-search.md` diz que a tool "installs, enables and authorizes local MCP servers from the catalog"; `tools-ref.md` diz que a ação `install` foi aposentada e retorna erro; `mcp.md` confirma que o catálogo foi removido.
8. **Default de `timeout` MCP**: `mcp.md` só diz "Tool call timeout"; o exemplo em `mcp-ref.md § Root config shape` mostra `timeout: 120`, mas a tabela diz default `300`.
9. **Default de `terminal.timeout`**: só exemplo `180` em `tools.md`; default formal não documentado nestes arquivos.
10. **Não documentado nestes arquivos**: semântica exata de `skills.guard_agent_created` (remete a configuration.md); detalhes do plugin `mcp-serve` (`--tools`, limites) — README externo; lista completa do "safe baseline" de env para stdio MCP; política de retenção/rotação do `google_token.json`; expiração de tokens em OAuth "Testing"; como o gateway de mensageria entrega o link OAuth do Google (o fluxo é sempre colar URL via chat).
11. **`hermes-cli` e kanban**: `toolsets-ref.md` lista kanban dentro de `hermes-cli`, mas também diz que kanban é opt-in e não entra por `all`; a interação (presente mas gated) só é explicada como "check_fn-gated at runtime".
