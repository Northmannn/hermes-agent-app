# 05 — Docker, imagem, backup/transferência e controle de egress

Base: repositório `NousResearch/hermes-agent` @ `a58c96e` (2026-12-03). Fontes lidas por completo: `website/docs/user-guide/docker.md`, `Dockerfile`, `docker-compose.yml`, `docker-compose.windows.yml`, `.dockerignore`, `docker/*` (entrypoint.sh, entrypoint-dispatch.sh, main-wrapper.sh, stage2-hook.sh, tini-shim.sh, hermes-exec-shim.sh, profile-hermes-path.sh, build_agent.py, sandbox-desktop.Dockerfile, sandbox-desktop-smoke.sh, cont-init.d/*, s6-rc.d/*, SOUL.md), `scripts/docker_config_migrate.py`, `website/docs/user-guide/backup-and-transfer.md`, `website/docs/user-guide/egress/{index,iron-proxy,network-isolation}.md`.

Convenção: tudo que é comando, nome de imagem, caminho, porta, variável ou chave de config está literal em `code`. "não documentado" = os arquivos acima não dizem.

---

## 1. Modelo mental

### 1.1 Duas formas de "Docker" no Hermes
- **Hermes DENTRO do Docker** (foco deste extrato): o agente inteiro roda num container; todo o estado do usuário fica num diretório montado em `/opt/data`. A imagem é stateless e pode ser atualizada com pull sem perder config. (fonte: website/docs/user-guide/docker.md § Hermes Docker Setup)
- **Docker como terminal backend**: o agente roda no host e executa comandos `terminal`/`execute_code` dentro de UM container sandbox persistente, que sobrevive entre tool calls, `/new` e subagentes durante a vida do processo Hermes. Configurado por `terminal.backend: docker` + `terminal.docker_image`, `terminal.docker_volumes`, `terminal.docker_forward_env`, `terminal.docker_env`, `terminal.docker_run_as_host_user`, `terminal.docker_extra_args`, `terminal.docker_persist_across_processes`, `terminal.docker_orphan_reaper` (detalhes em configuration.md, fora deste extrato). (fonte: docker.md § intro e nota "Looking for Docker as the terminal backend?")
- Nesse backend, o diretório `~/.hermes/skills/` e arquivos de credencial declarados por skills são bind-montados **read-only** no sandbox; SSH e Modal recebem sync via rsync / Modal mount API antes de cada comando. (fonte: docker.md § Skills and credential files)
- Com o backend `local` (padrão) dentro do container, os comandos das ferramentas executam **no mesmo container** do agente. (fonte: egress/network-isolation.md § Limitations)

### 1.2 Cadeia de boot (PID 1)
1. `ENTRYPOINT [ "/opt/hermes/docker/entrypoint-dispatch.sh" ]`, `CMD [ ]`. (fonte: Dockerfile, final)
2. O dispatcher verifica se é PID 1:
   - **É PID 1** (Docker/Podman normal): se stdin e stdout são TTY, exporta `S6_LOGGING=2` e `S6_CMD_USE_TERMINAL=1` (sem sobrescrever valores explícitos) e faz `exec /init /opt/hermes/docker/main-wrapper.sh "$@"`.
   - **Não é PID 1** (Fly Machines, `docker run --init`, alguns Nomad/K8s): imprime `[hermes] WARNING: container entrypoint is not PID 1; skipping s6-overlay /init ...`, adiciona `/command:/package/admin/s6/command` ao PATH, roda `/opt/hermes/docker/stage2-hook.sh` e faz `exec main-wrapper.sh`. **Serviços supervisionados (dashboard, gateways por perfil) ficam indisponíveis.** (fonte: docker/entrypoint-dispatch.sh; docker.md § What the Dockerfile does)
3. Sob `/init` (s6-overlay v`3.2.3.0`), na ordem lexicográfica de `/etc/cont-init.d/`:
   - `01-hermes-setup` = `exec /opt/hermes/docker/stage2-hook.sh` (como root): rejeita `--user` arbitrário, remapeia UID/GID, grupo do docker.sock, chown direcionado, semeia `.env`/`config.yaml`/`SOUL.md`, gera `API_SERVER_KEY`, migra config, refresca dependências, instala plugins default, bootstrap de `auth.json`/`gateway_state.json`, sync de skills, checa Chromium.
   - `015-supervise-perms`: dá ao grupo `hermes` acesso (`0750` dir, `0660` control FIFO, `0640` status/lock) aos `supervise/` dos serviços s6-rc estáticos, mantendo dono root.
   - `02-reconcile-profiles`: cria `/run/hermes-service` (recusa se for symlink; `hermes:hermes`, `0755`) e roda `python -m hermes_cli.container_boot` como `hermes`, que recria slots `gateway-<perfil>` e auto-inicia só os com intenção `running`.
   (fonte: Dockerfile § s6-overlay service wiring; docker/cont-init.d/*; docker/stage2-hook.sh)
4. s6-rc sobe os serviços estáticos (todos `longrun`, dependem de `base`): `main-hermes`, `profile-gateways`, `dashboard`. (fonte: docker/s6-rc.d/*/type, user/contents.d)
5. `/init` executa o CMD via `main-wrapper.sh` como "main program". **O container termina quando esse programa termina, com o exit code dele.** (fonte: docker.md § What the Dockerfile does; Dockerfile comentário do ENTRYPOINT)

### 1.3 Serviços s6
| Serviço | O que faz | Usuário |
|---|---|---|
| `main-hermes` | No-op: `exec sleep infinity`. Existe porque o bundle `user` precisa de ≥1 serviço e para trabalho futuro. **O CMD do usuário NÃO roda aqui.** | root (sleep) |
| `profile-gateways` | `s6-svscan` aninhado sobre `/run/hermes-service`, rodando como `hermes`; cada gateway de perfil é um slot ali, supervisionado como `hermes` (fora do scandir root `/run/service` por segurança) | `hermes` |
| `dashboard` | Se `HERMES_DASHBOARD` ∈ {`1`,`true`,`yes` (variações de caixa)}: `hermes dashboard --host ${HERMES_DASHBOARD_HOST:-0.0.0.0} --port ${HERMES_DASHBOARD_PORT:-9119} --no-open --external-supervisor`. Senão sai 0 e o `finish` sai 125 (slot "down" permanente). | `hermes` |
(fonte: docker/s6-rc.d/main-hermes/run; profile-gateways/run; dashboard/run; dashboard/finish)

- `dashboard/finish`: exit `78` (EX_CONFIG, ex.: auth gate recusando bind não-loopback sem provider) → `exit 125` = estacionar, não reiniciar. Habilitado e caiu por outro motivo → `exit 0` → s6 reinicia. (fonte: docker/s6-rc.d/dashboard/finish)
- `gateway run` como CMD na imagem s6: é **automaticamente supervisionado pelo s6**; o processo do CMD vira um heartbeat `sleep infinity` e o gateway real é gerenciado pelo s6 (reinício em ~2 s). Opt-out: `--no-supervise` ou `HERMES_GATEWAY_NO_SUPERVISE=1` (semântica antiga: saída do gateway = saída do container; útil para smoke tests de CI). Imagens antigas (tini) rodam `gateway run` em foreground. (fonte: docker.md § Running in gateway mode, tip "Gateway runs supervised")
- A TUI usa esse mesmo gateway supervisionado como backend local; `--tui` inicia o gateway s6 registrado e espera ficar pronto. Perfis normais anexam ao gateway raiz; perfis com `gateway.standalone: true` usam slot próprio. (fonte: docker.md § Running in gateway mode)

### 1.4 Roteamento do CMD (`main-wrapper.sh`)
- Re-hidrata o ambiente via `/command/with-contenv` (o `/init` limpa o env do CMD).
- Rejeita UID não-root e não-`hermes` (caso `--user`) com exit 1 e mensagem orientando `HERMES_UID`/`PUID`.
- `export HOME=/opt/data`; preserva o cwd original (`HERMES_ORIG_CWD` ou `$PWD`, i.e. `-w` do docker).
- Sem args → `hermes`; primeiro arg começando com `-` → sempre `hermes <args>` (corrige restart-loop com `-p <perfil> gateway run`); primeiro arg é executável no PATH (`sleep`, `bash`) → exec direto; senão → `hermes <args>`.
- Sempre cai para `hermes` via `s6-setuidgid hermes` quando é root.
(fonte: docker/main-wrapper.sh)

### 1.5 Usuário e permissões
- Usuário `hermes` criado com `useradd -u 10000 -m -d /opt/data hermes`. `/init` roda como root (para chown), cada serviço e o programa principal descem para `hermes` via `s6-setuidgid`. (fonte: Dockerfile; docker.md § Privilege model)
- `/opt/hermes` (código, `.venv`, `node_modules`, TUI) é **root-owned e read-only** para `hermes` (`COPY --chmod=a+rX,go-w`); `PYTHONDONTWRITEBYTECODE=1`; installs lazy nunca vão para `/opt/hermes`. Auto-melhoria do agente fica restrita a skills, memória, plugins e config em `/opt/data`. (fonte: Dockerfile § Source code; docker.md § Immutable install tree)
- `docker exec hermes hermes ...` passa pelo shim `/opt/hermes/bin/hermes` (primeiro no PATH): se root, `export HOME=/opt/data` e `exec /command/s6-setuidgid hermes /opt/hermes/.venv/bin/hermes`. Opt-out `HERMES_DOCKER_EXEC_AS_ROOT=1|true|yes` (qualquer outro valor, incl. `0`, → drop). Sem `s6-setuidgid` → exit 126; sem binário venv → exit 127. (fonte: docker/hermes-exec-shim.sh; docker.md § docker exec automatically drops)
- `/etc/profile.d/hermes.sh` re-adiciona `/opt/data/.local/bin`, `/opt/hermes/.venv/bin`, `/opt/hermes/bin` ao PATH em login shells (`bash -l`), senão `hermes` dá 127. (fonte: docker/profile-hermes-path.sh)

### 1.6 Onde ficam os dados
- `VOLUME [ "/opt/data" ]`; `HERMES_HOME=/opt/data`; `HERMES_WRITE_SAFE_ROOT=/opt/data`. (fonte: Dockerfile § Runtime)
- Conteúdo documentado de `/opt/data` (= `~/.hermes` do host): `.env`, `config.yaml`, `SOUL.md`, `sessions/`, `memories/`, `skills/`, `home/` (HOME por perfil para subprocessos de ferramentas: `git`, `ssh`, `gh`, `npm`, CLIs de skills), `cron/`, `hooks/`, `logs/`, `skins/`. (fonte: docker.md § Persistent volumes)
- Também criados/usados pelo stage2 e docs: `backups/`, `plans/`, `workspace/`, `pairing/`, `platforms/pairing/`, `profiles/<nome>/`, `installs/` (gerações de dependências PM), `cache/uv`, `logs/gateways/<perfil>/current`, `logs/container-boot.log`, `logs/default-plugins.log`, `state.db` (+`-shm`/`-wal`), `auth.json`, `gateway_state.json`, `gateway.lock`, `gateway.pid`, `processes.json`, `response_store.db`, `active_profile`, `webapp/sign-in-registration.json`. (fonte: docker/stage2-hook.sh § Seed directory structure / ownership; docker.md § What the Dockerfile does, § Where the logs go, § Running the Webapp)
- Fora do volume: Chromium/uv/ffmpeg/ripgrep em `/opt/hermes/tools` (`HERMES_RUNTIME_DIR`, `PLAYWRIGHT_BROWSERS_PATH`); caminho do Chromium em `/etc/hermes/chromium-executable-path`; proveniência em `/etc/hermes/image-provenance.json` (`0444`); stamp em `/opt/hermes/install-stamp.json`; `.install_method` = `docker` em `/opt/hermes/.install_method` (não mais em `$HERMES_HOME`; stage2 apaga um `docker` stale de `$HERMES_HOME/.install_method`). (fonte: Dockerfile; docker/stage2-hook.sh § Install-method stamp)
- Slots s6 de perfil em `/run/hermes-service/` (tmpfs, apagado a cada restart; reconstruído pelo reconciler). Log catch-all do s6 em `/run/uncaught-logs/current` (runtime, não sobrevive). (fonte: docker/cont-init.d/02-reconcile-profiles; docker.md § Where the logs go)

### 1.7 Bootstrap de config (first boot)
- Copia como `hermes` só se o destino não existir: `.env` ← `/opt/hermes/.env.example` (umask 077), `config.yaml` ← `cli-config.yaml.example`, `SOUL.md` ← `docker/SOUL.md`. (fonte: docker/stage2-hook.sh § Seed config files)
- `.dockerignore` exclui `*.md` e `.env*` mas re-inclui `!.env.example`, porque excluí-lo quebrava o seed do `.env` e a geração de `API_SERVER_KEY` (OOF-285). (fonte: .dockerignore)
- `API_SERVER_KEY`: se a env do container já tem → não gera (avisa se `<16` chars: o api_server não sobe e fires de cron se perdem; remove linha vazia `API_SERVER_KEY=` do `.env`). Se não há chave no `.env` → cria `.env` 0600 se faltar e anexa 64 hex de `/dev/urandom`. Se existe em ambos, **o `.env` vence** (carregado com `override=True`). (fonte: docker/stage2-hook.sh § Ensure a gateway api_server key exists)
- `.env` re-apertado para `hermes:hermes` `600` a cada boot; `config.yaml` → `hermes:hermes` `640`. (fonte: stage2-hook.sh § .env / config.yaml permissions)
- Sincroniza `HERMES_PORTAL_BASE_URL`, `NOUS_PORTAL_BASE_URL`, `NOUS_INFERENCE_BASE_URL` da env do container para `$HERMES_HOME/.env` e cada `profiles/*/.env` com marcador `# stage2-managed`; remove essas linhas se a var sumir. Perfil criado com container rodando só é sincronizado no próximo boot. (fonte: stage2-hook.sh § Sync deploy-injected Nous routing overrides)
- Migração de schema: `scripts/docker_config_migrate.py` como `hermes`, exceto se `HERMES_CONFIG_BACKEND=remote` ou se o backend não puder ser determinado. (fonte: stage2-hook.sh § Migrate persisted config schema) — ver §2.7.
- Dependências: `refresh_dependencies` re-resolve seleções em `$HERMES_HOME/installs/*/facts.json` contra o `uv.lock` da nova imagem e coleta gerações não usadas (sem carência de 1 dia no boot). (fonte: stage2-hook.sh § Refresh the dependency generation)
- Plugins default: `python -m hermes_cli.default_plugins ensure --json --timeout 300`; plugins `category: platform` instalam em background. Resultado em `/opt/data/logs/default-plugins.log`. `security.allow_lazy_installs: false` desliga. (fonte: stage2-hook.sh; docker.md § What the Dockerfile does)
- `auth.json` ← `HERMES_AUTH_JSON_BOOTSTRAP` só se não existir; `HERMES_AUTH_JSON_REBOOTSTRAP` troca só `providers.nous` se o atual for terminal ou a semente for mais nova. `gateway_state.json` ← `{"gateway_state":"running"}` só se não existir e `HERMES_GATEWAY_BOOTSTRAP_STATE=running`. (fonte: stage2-hook.sh § auth.json / gateway_state.json)
- Skills empacotadas: `tools/skills_sync.py`. (fonte: stage2-hook.sh § Sync bundled skills)
- Última linha esperada no log: `[stage2] Setup complete; starting user services`. (fonte: stage2-hook.sh, fim)

### 1.8 Conteúdo da imagem (resumo verificável no Dockerfile)
- Base `debian:trixie-20261020@sha256:4c2527...`; SQLite `3.53.4` compilado (corrige bug WAL-reset do 3.46.1 do Debian; build falha se `< 3.51.3` ou FTS5 trigram falhar). (fonte: Dockerfile § sqlite_build/runtime_base)
- apt: `ca-certificates curl iputils-ping python3 ... gcc g++ make cmake ... libolm-dev ... procps git openssh-client docker-cli xz-utils tmux` + libs do Chromium. (fonte: Dockerfile RUN apt-get)
- PM instala `uv`, `chromium` (completo, não headless-shell), `npm`, `ffmpeg`, `ripgrep`; symlinks em `/usr/local/bin` (`python3`, `node`, `npm`, `npx`, `ffmpeg`, `ffprobe`, `rg`). (fonte: Dockerfile § Pinned toolchain)
- venv selada `/opt/hermes/.venv` com extras: `all messaging otlp anthropic bedrock azure-identity matrix matrix-e2ee google-chat fal documents` (NÃO `--all-extras`: exclui `[rl]`, `[yc-bench]`). Sem pip. (fonte: Dockerfile § python_deps)
- TUI pré-compilada (`HERMES_TUI_DIR=/opt/hermes/ui-tui`), dashboard (`HERMES_WEB_DIST=/opt/hermes/hermes_cli/web_dist`), Webapp em `/opt/hermes/apps/desktop/dist-webapp`, sidecar Photon (iMessage) com `npm ci` baked. Sem app Electron. (fonte: Dockerfile; docker.md § Image channels)
- Build arg `HERMES_BOT_DESKTOP=1` adiciona TigerVNC/Xfce/apt `chromium` (variante publicada sob tags `-desktop`; nada inicia no boot). (fonte: Dockerfile § Bot Screen)

---

## 2. Procedimentos

### 2.1 Primeira execução (wizard)
```sh
mkdir -p ~/.hermes
docker run -it --rm \
  -v ~/.hermes:/opt/data \
  nousresearch/hermes-agent setup
```
Grava chaves em `~/.hermes/.env`; recomendado já configurar uma plataforma de chat. Para Nous Portal: dentro do container `hermes setup --portal` (refresh token persiste no volume). Use SSH, não consoles web de VPS (corrompem `:`, `@`, `=`). (fonte: docker.md § Quick start)

### 2.2 Gateway headless
```sh
docker run -d \
  --name hermes \
  --restart unless-stopped \
  -v ~/.hermes:/opt/data \
  -p 8642:8642 \
  nousresearch/hermes-agent gateway run
```
`8642` = API OpenAI-compatível + health; opcional se só usa plataformas de chat. Expor a API:
```sh
  -e API_SERVER_ENABLED=true \
  -e API_SERVER_HOST=0.0.0.0 \
  -e API_SERVER_KEY="$(openssl rand -hex 32)" \
  -e API_SERVER_CORS_ORIGINS='*' \
```
(fonte: docker.md § Running in gateway mode)

Para desligar o hard stop de loop em sessões não interativas (ligado por padrão em gateway/cron):
```yaml
tool_loop_guardrails:
  non_interactive_hard_stop_enabled: false
```
(fonte: docker.md § Running in gateway mode, nota Tool-loop hard stops)

### 2.3 CLI interativa
```sh
docker run -it --rm -v ~/.hermes:/opt/data nousresearch/hermes-agent
# dentro de um container já rodando:
/opt/hermes/.venv/bin/hermes
```
(fonte: docker.md § Running interactively)

### 2.4 Dashboard (mesmo container)
```sh
docker run -d --name hermes --restart unless-stopped \
  -v ~/.hermes:/opt/data -p 8642:8642 -p 9119:9119 \
  -e HERMES_DASHBOARD=1 \
  nousresearch/hermes-agent gateway run
```
Bind não-loopback exige provider de auth: `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` + `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` (+ `HERMES_DASHBOARD_BASIC_AUTH_SECRET` para sessões estáveis entre restarts; adequado a homelab/VPN, não à internet pública), ou `HERMES_DASHBOARD_OAUTH_CLIENT_ID` (Nous), ou `HERMES_DASHBOARD_OIDC_ISSUER` + `HERMES_DASHBOARD_OIDC_CLIENT_ID` (OIDC próprio). Alternativa: `HERMES_DASHBOARD_HOST=127.0.0.1` + túnel SSH/Tailscale. (fonte: docker.md § Running the dashboard)

Atrás de reverse proxy em outro container:
```yaml
dashboard:
  public_url: "https://dashboard.example.com"
  trusted_proxies:
    - "172.20.0.5"      # ou CIDR limitado, ex. "172.20.0.0/24"
```
`*`, `0.0.0.0/0`, `::/0` são rejeitados. (fonte: docker.md § Running the dashboard)

Relay de sessões (`dashboard.sessions: gateway`): o container com `HERMES_DASHBOARD=1` sem gateway rodando inicia um (~12 s) e grava `gateway_state.json`; para evitar, `dashboard.sessions: legacy` (default quando não definido) e, em volume reutilizado, `hermes gateway stop` nos perfis afetados. (fonte: docker.md § Dashboard session relay)

### 2.5 Webapp (Desktop no navegador)
```yaml
webapp:
  enabled: true
  host: 0.0.0.0        # obrigatório em container; 127.0.0.1 = loopback do container
  port: 9120
  public_url: "http://localhost:9120"
```
Publicar `-p 9120:9120` + provider de auth (mesmos `HERMES_DASHBOARD_*`). Atrás de Cloudflare Tunnel/Caddy/Traefik/nginx: `host: 0.0.0.0` (senão 502), `public_url` https (senão callback `http://` não bate), `dashboard.trusted_proxies` (vale também para o Webapp). Exemplo compose com `cloudflare/cloudflared`, rede `tunnel` subnet `172.30.0.0/24`, serviço `http://hermes:9120`. Verificar: `docker exec hermes hermes webapp --status`. (fonte: docker.md § Running the Webapp; § Behind a tunnel or reverse proxy)
- Migrar backend do dashboard para o gateway: `hermes gateway migrate --backends --apply` **não funciona em container** (sai 6; exit 3 = algo bloqueia). Fazer manualmente: `hermes config set webapp.enabled true`, `webapp.host 0.0.0.0`, `webapp.port 9119`, copiar `public_url` (ordem: `HERMES_DASHBOARD_PUBLIC_URL` no `/opt/data/.env` → env do container → `dashboard.public_url`), recriar o container sem `HERMES_DASHBOARD`, checar com `hermes gateway migrate --backends --dry-run`. No compose do repo (host network) usar `webapp.host 127.0.0.1`, apagar o serviço `dashboard:` e `docker compose up -d --remove-orphans && docker compose restart gateway`. (fonte: docker.md § Moving a dashboard backend to the gateway)

### 2.6 Vários perfis num container (recomendado)
```sh
docker exec hermes hermes profile create coder          # registra slot gateway-coder
docker exec hermes hermes -p coder gateway start|stop|restart
docker exec hermes hermes -p coder gateway status       # "Manager: s6 (container supervisor)"
docker exec hermes hermes profile delete coder          # remove o slot
/command/s6-svstat /run/hermes-service/gateway-coder    # caminho absoluto via docker exec
```
- Perfil criado **do host** no bind mount ganha diretório mas não slot; dentro do container `hermes -p <nome> gateway start` registra sob demanda (só `start`, e só se o diretório tem `SOUL.md`); `stop`/`restart` falham com `✗ no such gateway`. (fonte: docker.md § Multi-profile support)
- API server: **todo perfil usa 8642** (de `API_SERVER_PORT` / `platforms.api_server.extra.port`; não há auto-alocação nem `gateway.port`). Para um segundo perfil:
```sh
cat >> /opt/data/profiles/work/.env <<'EOF'
API_SERVER_ENABLED=true
API_SERVER_PORT=8643
EOF
docker exec hermes hermes -p work gateway restart
```
Nunca pôr `API_SERVER_PORT` no `environment:` global. Bridge: publicar `"8643:8643"`. Desktop/dashboard: uma conexão `:9119` serve todos os perfis via seletor. (fonte: docker.md § Reaching more than one profile)
- Container separado por perfil só para isolamento de recursos (`--memory`/`--cpus`), pin de imagem distinto, segmentação de rede ou compliance; cada um com `container_name`, volume e porta próprios (ex.: `~/.hermes-work:/opt/data` `8642:8642`, `~/.hermes-personal:/opt/data` `8643:8642`). (fonte: docker.md § When you DO want a separate container)

### 2.7 Upgrade da imagem
```sh
docker pull nousresearch/hermes-agent:latest
docker rm -f hermes
docker run -d --name hermes --restart unless-stopped \
  -v ~/.hermes:/opt/data nousresearch/hermes-agent gateway run
# ou
docker compose pull && docker compose up -d
```
Migrações não interativas rodam no boot; backups com timestamp ao lado de `config.yaml` e `.env` antes de migrar. `HERMES_SKIP_CONFIG_MIGRATION=1` para inspecionar/migrar manualmente. `hermes update` recusa mudar código da imagem: troque a imagem. Gateways com intenção `running` voltam sozinhos após `docker compose up -d --force-recreate`. Tudo instalado no filesystem do container (fora de `/opt/data`) se perde na recriação. (fonte: docker.md § Upgrading; § Per-profile gateway supervision; § What the Dockerfile does)

Lógica de `docker_config_migrate.py`: pula se `HERMES_SKIP_CONFIG_MIGRATION` ou `HERMES_IGNORE_USER_CONFIG=1`; YAML malformado/raiz não-mapping → aviso e não toca; versão atual ≥ última → nada; abaixo de `SUPPORT_FLOOR_VERSION` → aviso, não migra; senão backup `pre-docker-migrate` em `backups/config/`, `migrate_config(interactive=False)`; exceção → restaura backups e sai 1 (stage2 registra `Warning: docker_config_migrate.py failed; continuing`); `failed_step` → mantém passos aplicados, re-tenta no próximo boot; versão não avançou → restaura e erro. (fonte: scripts/docker_config_migrate.py)

### 2.8 Backup, restauração e transferência
- Backup do Docker = um diretório `~/.hermes` (vs N diretórios com container-por-perfil). (fonte: docker.md § Why one container with many profiles)
- CLI: `hermes backup -o my-agent.zip`; restaurar `hermes import <zip>`. O zip contém todo o Hermes home: perfis, memória, persona, skills, conversas, jobs, settings, `.env`, `auth.json` — **manter privado**. (fonte: backup-and-transfer.md § Back up; § From the command line)
- Transferência (para agente Hermes Cloud): `hermes import my-agent.zip --keep-host` (imprime o undo point); desfazer: `hermes import <undo point> --force --keep-host`. A transferência via UI usa `hermes import --keep-host --messaging-off --routines-paused`: bots chegam desligados (um token de bot só pode ser usado por um Hermes rodando), rotinas chegam pausadas. (fonte: backup-and-transfer.md)
- Uso desses comandos dentro do container (ex.: `docker exec hermes hermes backup ...`) e transferência entre dois hosts self-hosted: **não documentado** explicitamente. Inferência mínima suportada pelos docs: copiar o volume inteiro funciona porque `/opt/data` é a única fonte de verdade (fonte: docker.md § Persistent volumes) — mas cuidado com tokens de bot ativos em dois hosts (fonte: docker.md § Dashboard session relay; backup-and-transfer.md § Messaging bots).

### 2.9 Instalar mais ferramentas
1. npm/PyPI: `npx` / `uvx`; config sob `/opt/data/<tool>/`. 2. apt ocasional: shell root deliberado, dura só até recriação. 3. Imagem derivada:
```dockerfile
FROM nousresearch/hermes-agent:latest
USER root
RUN apt-get update && apt-get install -y --no-install-recommends <your-package> && rm -rf /var/lib/apt/lists/*
# Keep the root entrypoint; s6 drops privileges for the runtime.
```
4. Sidecar em rede compartilhada (`http://my-tool:<port>`). 5. PR upstream. (fonte: docker.md § Installing more tools in the container)

### 2.10 Modelos locais (vLLM/Ollama)
- Mesma rede compose → `base_url: http://vllm:8000/v1` (nome do container; sem barra final; `api_key: "none"`; `model` = `--served-model-name`). (fonte: docker.md § Docker Compose (recommended))
- Servidor no host: macOS/Windows `http://host.docker.internal:8000/v1`; Linux `--network host` + `http://127.0.0.1:8000/v1`. Ollama: `host.docker.internal:11434` / `127.0.0.1:11434` / `http://ollama:11434/v1`. (fonte: docker.md § Standalone Docker run; § Ollama)
- Verificar: `docker exec hermes curl -s http://vllm:8000/v1/models`. (fonte: docker.md § Verifying connectivity)

### 2.11 Áudio (voz) em desktop Linux
Imagem derivada `Dockerfile.audio` com `libasound2-plugins`, `asound.conf` tipo `pulse`, montar `/run/user/${HERMES_UID}/pulse` e `~/.config/pulse/cookie:/tmp/pulse-cookie:ro`, env `XDG_RUNTIME_DIR`, `PULSE_SERVER=unix:/run/user/${HERMES_UID}/pulse/native`, `PULSE_COOKIE=/tmp/pulse-cookie`, `HERMES_UID`/`HERMES_GID` = `$(id -u)`/`$(id -g)`; `docker compose up -d --build`. Verificar: `docker exec hermes /opt/hermes/.venv/bin/python -c "import sounddevice as sd; print(sd.query_devices())"`. (fonte: docker.md § Optional: Linux desktop audio bridge)

### 2.12 Egress control
**(a) Isolamento de rede do container** — `docker-compose.override.yml`:
```yaml
networks:
  internal: { driver: bridge, internal: true }
  egress:   { driver: bridge }
services:
  gateway:
    network_mode: ""
    networks: [internal, egress]
    ports: ["127.0.0.1:9119:9119"]
  dashboard:
    network_mode: ""
    networks: [internal]
```
Com proxy (recomendado): no `gateway` `HTTP_PROXY=http://egress-proxy:3128`, `HTTPS_PROXY=http://egress-proxy:3128`, `NO_PROXY=hermes,hermes-dashboard,localhost`; serviço `egress-proxy` imagem `ubuntu/squid:6.10-24.04_edge`, rede `egress`, volume `./config/squid-allowlist.conf:/etc/squid/conf.d/allowlist.conf:ro`. Allowlist exemplo: `acl allowed_hosts dstdomain api.openai.com` (… `api.anthropic.com`, `openrouter.ai`, `generativelanguage.googleapis.com`, `api.telegram.org`, `api.github.com`, `discord.com`), `http_access allow CONNECT allowed_hosts`, `http_access deny all`. Validação:
```bash
docker compose exec gateway curl -sf --max-time 5 https://example.com && echo "FAIL: egress not blocked" || echo "OK: egress blocked"
docker compose exec gateway curl -sf --max-time 5 http://hermes-dashboard:9119/health && echo "OK: internal reachable" || echo "FAIL"
docker compose exec gateway curl -sf --max-time 5 --proxy http://egress-proxy:3128 https://api.openai.com/v1/models && echo "OK" || echo "FAIL"
```
(fonte: egress/network-isolation.md § Compose Configuration; § Validating the Setup)

**(b) iron-proxy** (injeção de credencial para o **terminal backend Docker**, daemon no host):
```bash
hermes egress install      # binário pinado, SHA-256 verificado
hermes egress setup        # CA, tokens, proxy.yaml (lê ~/.hermes/.env sozinho)
hermes egress start
hermes egress status
```
Config em `config.yaml` → `proxy:` (ver §3.6). Só o backend Docker recebe; Modal/Daytona/SSH/Singularity não. (fonte: egress/iron-proxy.md § Quick start; intro)

---

## 3. Parâmetros

### 3.1 Imagens e tags
| Imagem/tag | Significado |
|---|---|
| `nousresearch/hermes-agent:latest` / `:stable` | Imagem aprovada no gate de release estável; só a promoção completa move essas tags |
| `nousresearch/hermes-agent:main` | Imagem de desenvolvimento (builds da main) |
| `nousresearch/hermes-agent:X.Y.Z` | Estável versionada; para pin exato usar digest |
| tags `-desktop` | Variante com `HERMES_BOT_DESKTOP=1` (Xvnc/Xfce para Bot Screen) |
| `nousresearch/hermes-sandbox:desktop` | Imagem de **sandbox de terminal backend** com desktop (base `nikolaik/python-nodejs:python3.13-nodejs26` + TigerVNC/Xfce/Chromium headed/`cua-driver` `0.28.2`); sem código Hermes; rebuild após cada release estável, semanal e manual; usuário `pn` (uid 1000) com sudo NOPASSWD; `CMD ["sleep","infinity"]` |
| `hermes-agent` (local) | Nome usado pelo `docker-compose.yml` do repo, que faz `build: .` |
Arquiteturas: amd64 e arm64. (fonte: docker.md § Image channels; Dockerfile § Bot Screen; docker/sandbox-desktop.Dockerfile; docker-compose.yml)

### 3.2 Volumes / mounts
| Container | Host / uso |
|---|---|
| `/opt/data` | `~/.hermes` (bind) ou volume nomeado `hermes-data:/opt/data` (recomendado em macOS/Windows por causa do WAL) |
| `/var/run/docker.sock` ou `/run/docker.sock` | opcional, para terminal backend docker de dentro do container; stage2 cria grupo `hostdocker` com o GID do socket e adiciona `hermes` |
| `/run/user/${HERMES_UID}/pulse`, `/tmp/pulse-cookie`, `/etc/asound.conf` | áudio (opcional) |
| `/secrets/google-chat-sa.json:ro` | exemplo para Google Chat (`GOOGLE_CHAT_SERVICE_ACCOUNT_JSON`) |
| Windows: `${USERPROFILE}/.hermes:/opt/data` | `docker-compose.windows.yml` |
(fonte: docker.md § Persistent volumes, § Filesystem requirements, § audio; docker/stage2-hook.sh § Docker socket group; docker-compose.yml; docker-compose.windows.yml)

### 3.3 Portas
| Porta | Serviço | Default/observação |
|---|---|---|
| `8642` | API OpenAI-compatível + health do gateway | precisa `API_SERVER_ENABLED=true`; bind `127.0.0.1` dentro do container salvo `API_SERVER_HOST=0.0.0.0`; mesma porta para todo perfil |
| `9119` | Dashboard | `HERMES_DASHBOARD_PORT`; host `0.0.0.0` no s6, `127.0.0.1` no compose do repo |
| `9120` | Webapp | `webapp.port` |
| `3978` | Teams (`TEAMS_PORT`) | comentado no compose |
| `9090` / `9091` | iron-proxy túnel / forward HTTP (`tunnel_port`, `tunnel_port + 1`) | no host |
| `3128` | squid egress-proxy | exemplo |
(fonte: docker.md; docker/s6-rc.d/dashboard/run; docker-compose.yml; egress/iron-proxy.md; egress/network-isolation.md)

### 3.4 Variáveis de ambiente do container
| Variável | Default | Efeito |
|---|---|---|
| `HERMES_UID` / `HERMES_GID` | build `10000` (compose: `${HERMES_UID:-10000}`) | `usermod -u`/`groupmod -o -g` do usuário `hermes`; valores 1–65534 numéricos; ganham de PUID/PGID |
| `PUID` / `PGID` | — | aliases (convenção LinuxServer.io/NAS) |
| `HERMES_HOME` | `/opt/data` | home de dados (path custom é criado como root) |
| `HERMES_HOME_MODE` | não definido | modo octal forçado no diretório (aplica em container também; sem ele, container não mexe em modos) |
| `HERMES_DASHBOARD` | unset (slot registrado, down) | `1`/`true`/`yes` liga dashboard supervisionado |
| `HERMES_DASHBOARD_HOST` / `_PORT` | `0.0.0.0` / `9119` | bind do dashboard |
| `HERMES_DASHBOARD_INSECURE` | ignorado | **deprecated no-op** desde jun/2026 (loga aviso) |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` / `_PASSWORD` / `_SECRET` | — | provider usuário/senha |
| `HERMES_DASHBOARD_OAUTH_CLIENT_ID` | — | provider Nous OAuth |
| `HERMES_DASHBOARD_OIDC_ISSUER` / `_OIDC_CLIENT_ID` | — | provider OIDC próprio |
| `HERMES_DASHBOARD_PUBLIC_URL` | — | URL pública (o do `/opt/data/.env` sobrepõe o env do container) |
| `API_SERVER_ENABLED` / `API_SERVER_HOST` / `API_SERVER_KEY` / `API_SERVER_PORT` / `API_SERVER_CORS_ORIGINS` | — / `127.0.0.1` / gerada no boot / `8642` / — | API server |
| `HERMES_GATEWAY_NO_SUPERVISE` | — | `1` = gateway em foreground (exit do gateway = exit do container) |
| `HERMES_ALLOW_ROOT_GATEWAY` | — | `1` permite `gateway run` como root (arrisca arquivos root em `/opt/data`) |
| `HERMES_DOCKER_EXEC_AS_ROOT` | — | `1`/`true`/`yes`: `docker exec ... hermes` mantém root |
| `HERMES_SKIP_CONFIG_MIGRATION` | — | `1` pula migração de config no boot |
| `HERMES_CONFIG_BACKEND` | — | `remote` pula migração e preflight de plugins |
| `HERMES_IGNORE_USER_CONFIG` | — | `1` → migração pulada |
| `HERMES_AUTH_JSON_BOOTSTRAP` | — | conteúdo de `auth.json` no primeiro boot |
| `HERMES_AUTH_JSON_REBOOTSTRAP` | — | re-semeia sessão Nous terminal/mais antiga |
| `HERMES_GATEWAY_BOOTSTRAP_STATE` | — | `running` semeia `gateway_state.json` em volume novo |
| `HERMES_PORTAL_BASE_URL`, `NOUS_PORTAL_BASE_URL`, `NOUS_INFERENCE_BASE_URL` | — | sincronizadas para `.env` de todos os perfis |
| `S6_LOGGING` / `S6_CMD_USE_TERMINAL` | `2` / `1` só se TTY interativo | saída de serviços vai para `/run/uncaught-logs/current` em vez da tela |
| `HERMES_ORIG_CWD` | `$PWD` | cwd restaurado antes do CMD |
| Fixas na imagem | — | `PYTHONUNBUFFERED=1`, `PYTHONDONTWRITEBYTECODE=1`, `PLAYWRIGHT_BROWSERS_PATH=/opt/hermes/tools`, `HERMES_RUNTIME_DIR=/opt/hermes/tools`, `HERMES_WEB_DIST`, `HERMES_TUI_DIR`, `HERMES_WRITE_SAFE_ROOT=/opt/data`, `XDG_RUNTIME_DIR=/tmp/hermes-runtime` (0700, chown no boot), `HERMES_PYTHON=/opt/hermes/.venv/bin/python`, `CC=gcc CXX=g++`, `PATH="/opt/hermes/bin:/opt/hermes/.venv/bin:/opt/data/.local/bin:..."` |
| Chaves de provider (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `TELEGRAM_BOT_TOKEN`, ...) | lidas de `/opt/data/.env` | `-e` sobrepõe `.env` (doc § Environment variable forwarding) — mas ver contradição em §7 |
(fonte: docker.md (várias seções); docker/stage2-hook.sh; docker/entrypoint-dispatch.sh; docker/main-wrapper.sh; docker/hermes-exec-shim.sh; docker/s6-rc.d/dashboard/run; Dockerfile § Runtime)

### 3.5 Recursos e healthcheck
| Recurso | Mínimo | Recomendado |
|---|---|---|
| Memória | 1 GB | 2–4 GB (≥2 GB com ferramentas de browser) |
| CPU | 1 core | 2 cores |
| Disco (volume) | 500 MB | 2+ GB |
`--memory=4g --cpus=2`; compose `deploy.resources.limits: memory: 4G, cpus: "2.0"`; browser: `--shm-size=1g`. Rebuild de dependências exige espaço livre = cache uv da imagem + 256 MB. (fonte: docker.md § Resource limits; § Browser tools not working; § What the Dockerfile does)

Healthcheck: **não há `HEALTHCHECK` no Dockerfile nem nos compose**. docs mencionam "health endpoint" na 8642 (caminho não documentado aqui) e `http://hermes-dashboard:9119/health` no teste de isolamento. Verificação documentada: `docker logs --tail 50 hermes`, `docker run -it --rm nousresearch/hermes-agent:latest --version`, `docker stats hermes`, `hermes status --full`, `s6-svstat`. (fonte: Dockerfile; docker.md § Checking container health; egress/network-isolation.md)

### 3.6 `proxy:` (iron-proxy) — defaults
`enabled: false`, `tunnel_port: 9090`, `auto_install: true`, `credential_source: env` (ou `bitwarden`), `enforce_on_docker: true`, `allow_env_fallback: false`, `upstream_deny_cidrs: null` (= loopback, link-local/IMDS `169.254.0.0/16`, RFC1918, ULA, `::ffff:0:0/96`, CGNAT `100.64.0.0/10`, `198.18.0.0/15`), `extra_allowed_hosts: []`. Hosts default: `openrouter.ai`, `*.openrouter.ai`, `api.openai.com`, `api.anthropic.com`, `generativelanguage.googleapis.com`, `api.x.ai`, `api.mistral.ai`, `api.groq.com`, `api.together.xyz`, `api.deepseek.com`, `inference.nousresearch.com`. Estado em `$HERMES_HOME/proxy/` (`ca.crt` 0644, `ca.key` 0600, `proxy.yaml`, `mappings.json`, `iron-proxy.pid`, `.nonce`, `iron-proxy.log` — contém registros por requisição na v0.39.0, `audit.log` vazio). (fonte: egress/iron-proxy.md § Configuration; § State directory layout)

### 3.7 Logs
| Fonte | Onde | Como ler |
|---|---|---|
| Gateway por perfil | `docker logs` + `${HERMES_HOME}/logs/gateways/<perfil>/current` (10 × 1 MB, ISO-8601) | `docker logs -f hermes`, `tail -F ~/.hermes/logs/gateways/default/current` |
| Dashboard | `docker logs` (sem prefixo) | `docker logs -f hermes` |
| Reconciler | `${HERMES_HOME}/logs/container-boot.log`, linha `<ts> profile=<n> prior_state=<s> action=<registered|started>` | `grep profile=coder ~/.hermes/logs/container-boot.log` |
| Hermes genérico | `${HERMES_HOME}/logs/` (`agent.log`, `errors.log`) | `docker exec hermes hermes logs --follow [--level WARNING] [--session <id>]` |
(fonte: docker.md § Where the logs go)

---

## 4. Armadilhas e avisos

- **`--user` não é suportado**: stage2 e main-wrapper abortam (`[stage2] ERROR: container started with --user ...`). Use `HERMES_UID`/`HERMES_GID` ou `PUID`/`PGID`. (fonte: stage2-hook.sh; main-wrapper.sh)
- **Chown é direcionado, não recursivo no volume inteiro**: só o diretório raiz de `$HERMES_HOME` e as subpastas `cron sessions logs hooks memories skills skins plans workspace home profiles pairing platforms/pairing` (quando o dono raiz está errado), mais `profiles cron installs cache/uv platforms/pairing pairing` e uma allowlist de arquivos (`auth.json`, `.env`, `state.db*`, `gateway.lock`, `gateway_state.json`, …) **a cada boot**. Caminhos com componente symlink são recusados. Em Podman rootless o chown falha com warning e segue. (fonte: stage2-hook.sh § Fix ownership / Immutable install tree)
- Não deixe a árvore de dados world-readable (credenciais); ajuste UID/GID ao dono do bind. NAS (UGOS/Synology/unRAID): `-e PUID=1000 -e PGID=10`. (fonte: docker.md § "Permission denied" errors)
- Fora de container o Hermes força `0700` em `HERMES_HOME`; dentro não mexe (para sidecars com outro UID), salvo `HERMES_HOME_MODE`. (fonte: docker.md § Shared data directory keeps resetting to 0700)
- **Nunca dois gateways no mesmo diretório de dados** (sessões e memória não suportam escrita concorrente). (fonte: docker.md § Persistent volumes, warning)
- **Docker socket**: `--group-add <gid>` sozinho não basta (o `s6-setuidgid` refaz os grupos via `initgroups()`); o stage2 resolve criando/usando grupo com o GID do socket. Implicações de segurança de montar o socket: não documentado neste slice. (fonte: stage2-hook.sh § Docker socket group membership)
- **`network_mode: host`** (default do compose do repo) dá egress irrestrito ao agente; `-p` é ignorado e todas as portas ficam expostas no host. (fonte: egress/network-isolation.md; docker.md § Linux (host networking))
- **Sobrescrever `entrypoint:`** remove `/init`: sem supervisão e sem reaper de zumbis (caso real: 284 zumbis em <3 h; aviso `this process is PID 1 with no init above it`). Se for inevitável: `init: true` / `docker run --init`. Tini legado: `/usr/bin/tini` é um shim que descarta flags (`-g`, `-s`, `-p X`, …) e chama `/init` + wrapper (corrige boot-loop `rc.init: 91: -g: not found`). `docker/entrypoint.sh` é shim deprecated que só roda o stage2 e **não executa o CMD**. (fonte: docker.md § Overriding entrypoint; docker/tini-shim.sh; docker/entrypoint.sh)
- **Persistência**: só `/opt/data` sobrevive; apt/installs no filesystem do container somem na recriação (restart mantém a camada gravável); `docker logs` some no `docker rm`; `/run/uncaught-logs` e `/run/hermes-service` são runtime. Cache npx/uvx é refeito após `docker rm`. (fonte: docker.md § Installing more tools; § Where the logs go)
- **`state.db` em virtiofs/9p/drvfs** (Docker Desktop macOS/Windows, OrbStack, Podman macOS): WAL corrompe silenciosamente. DB novo nasce em `DELETE`; DB WAL existente loga erro e `hermes doctor` acusa. NFS/CIFS/sshfs: novo em `DELETE` salvo `database.journal_mode`; FUSE genérico: defina `database.journal_mode: delete`. (fonte: docker.md § Filesystem requirements for state.db)
- **Gateway reativado sem querer**: `gateway_state.json` com `running` no volume faz o gateway subir em qualquer container que reusar o volume, inclusive "só dashboard" — e ativa tokens de bot/cron do `.env`/`config.yaml`. Não deixar token de bot num volume se outro host já faz polling dele. (fonte: docker.md § Dashboard session relay)
- **Coisas com restrição em container**:
  - Browser: Chromium completo pinado vem na imagem; precisa `--shm-size=1g`. Docker seccomp padrão nega user namespaces sem privilégio, então o sandbox interno do Chromium não sobe — "the container is the sandbox" (nota do smoke test da imagem sandbox). (fonte: docker.md § Browser tools not working; docker/sandbox-desktop-smoke.sh passo 4)
  - Voz: só via ponte PulseAudio em desktop Linux; senão `Running inside Docker container -- no audio devices`. (fonte: docker.md § audio bridge)
  - Modelos locais no host: `localhost`/`127.0.0.1` é o próprio container; usar nome do container, `host.docker.internal` (macOS/Windows) ou `--network host` (Linux). Uso de `host.docker.internal` com `--add-host=host.docker.internal:host-gateway` em Linux para o Hermes-no-container: **não documentado** (só aparece para o sandbox do iron-proxy). (fonte: docker.md § Connecting to local inference servers; egress/iron-proxy.md)
  - WhatsApp bridge em container: **não documentado** neste slice (WhatsApp só aparece na lista de plataformas do gateway). (fonte: docker.md § Running in gateway mode)
  - OAuth: `hermes setup --portal` dentro do container; refresh token no volume. Sempre via `docker exec hermes hermes ...` (o shim evita `auth.json` root:root que quebra o gateway com "Hermes is not logged into Nous Portal"). Skills com credenciais em `~` usam `HOME=/opt/data/home` (ex.: `HOME=/opt/data/home xurl auth status`). Login Nous no Webapp vindo de outro computador: colar o endereço final no campo. Fluxos OAuth do Google Workspace em container: **não documentado**. (fonte: docker.md § Quick start tip, § Immutable install tree; hermes-exec-shim.sh; backup-and-transfer.md § Signing in from the Webapp)
  - Desktop Electron: não incluído. `hermes gateway migrate --backends --apply` não funciona em container. (fonte: docker.md § Image channels; § Moving a dashboard backend)
- **Upgrade / migração de config**: roda automaticamente; config abaixo do support floor não é migrada (só aviso). Hosts de catálogos antigos que preservam entrypoint `tini` são cobertos pelo shim. Imagens antigas (antes de fim de ago/2026) podiam travar `/opt/hermes` em `0700`. (fonte: scripts/docker_config_migrate.py; docker.md § Permission denied on every docker exec)
- Console web de VPS corrompe `:`/`@`/`=` nos comandos. (fonte: docker.md § Quick start)

---

## 5. Diagnóstico

| Sintoma | Causa provável | Correção | Verificação |
|---|---|---|---|
| Container sai logo | `.env` ausente/inválido; conflito de porta | rodar `setup` interativo; liberar porta | `docker logs hermes` |
| Restart loop com `rc.init: 91: -g: not found` | entrypoint legado `tini -g --` | atualizar imagem (shim) ou remover override | `docker logs` |
| Restart loop com `-p <perfil> gateway run` (imagens antigas) | wrapper tratava `-p` como executável | imagem atual (argumento com `-` vai para `hermes`) | — |
| Restart loop de todos os serviços | `installs/locks/install.lock` criado como root | restart (stage2 corrige dono de `installs` todo boot) | `ls -l /opt/data/installs` |
| `ERROR: container started with --user` | `--user` no run/compose | remover; usar `HERMES_UID`/`PUID` | log `[stage2]` |
| Permission denied no volume | UID do host ≠ 10000 | `-e HERMES_UID=$(id -u) -e HERMES_GID=$(id -g)` (ou `PUID`/`PGID`) | log `[stage2] Changing hermes UID to ...` |
| Permission denied em todo `docker exec` | `/opt/hermes` em `0700` (imagens < fim ago/2026) | nova imagem ou `docker exec -u root hermes chmod 0755 /opt/hermes` | `docker exec hermes hermes --version` |
| Gateway diz "not logged into Nous Portal" após login | `auth.json` gravado como root | usar shim (padrão); restart re-chowna `auth.json` | `ls -l /opt/data/auth.json` (dono `hermes`) |
| Gateway não sobe em volume novo | sem `gateway_state.json` `running` → slot `gateway-default` fica down (comentário stage2) | `docker exec hermes hermes gateway start` ou `HERMES_GATEWAY_BOOTSTRAP_STATE=running` | `container-boot.log`, `hermes gateway status` |
| Gateway parado após restart | foi parado com `hermes gateway stop` (`stopped` persiste) | `hermes -p <n> gateway start` | `container-boot.log` `prior_state=` |
| `✗ no such gateway` | perfil criado do host, nome errado, ou `stop/restart` em slot não registrado | `hermes -p <n> gateway start` (precisa `SOUL.md`) | `/command/s6-svstat /run/hermes-service/gateway-<n>` |
| Dois perfis brigando por 8642 | `API_SERVER_PORT` global ou ausente | porta distinta no `.env` do perfil | `docker exec hermes hermes -p work gateway restart` |
| API server não sobe / crons somem | `API_SERVER_KEY` <16 chars ou `.env` vazio sobrepondo | chave forte (`openssl rand -hex 32`); remover linha vazia | log `[stage2] Warning: ... shorter than 16` |
| Dashboard parado, não reinicia | exit 78 (bind não-loopback sem auth) → slot estacionado | configurar provider ou `HERMES_DASHBOARD_HOST=127.0.0.1`; `docker restart` | mensagem em `docker logs` |
| Dashboard "down" | `HERMES_DASHBOARD` não truthy | `-e HERMES_DASHBOARD=1` (recriar container) | `s6-svstat` |
| Webapp 502 via Cloudflare | `webapp.host` = `127.0.0.1` | `host: 0.0.0.0` | `hermes webapp --status` |
| Callback OAuth `http://` errado | sem `webapp.public_url`/`trusted_proxies` | configurar ambos | login |
| `docker logs` não mostra o gateway em `-it` | `S6_LOGGING=2` em modo TTY | ler `/run/uncaught-logs/current` ou `logs/gateways/...` | — |
| Zumbis `<defunct>` | `entrypoint:` sobrescrito, hermes é PID 1 | restaurar entrypoint ou `init: true` | `ps -eo stat,ppid,comm \| awk '$1 ~ /^Z/'` |
| Ferramentas de browser falham | pouca `/dev/shm` | `--shm-size=1g` | log `[stage2] Using pinned Chromium binary:` |
| Não alcança Ollama/vLLM do host | `localhost` aponta para o container; servidor ouvindo em `127.0.0.1` | nome do container / `host.docker.internal` / `--network host`; servidor em `0.0.0.0` | `docker exec hermes curl -s http://<host>:<port>/v1/models`; `docker network inspect hermes-net` |
| Terminal backend docker EACCES no socket | GID do socket sem entrada em `/etc/group` | stage2 resolve no boot; ver log | `[stage2] Added hermes to group ...` |
| Gateway travado após rede cair | — | `docker restart hermes` | `docker logs` |
| Corrupção / erro de journal em `state.db` | WAL em virtiofs/9p | parar processos; `docker exec hermes python3 -c "import sqlite3; print(sqlite3.connect('/opt/data/state.db').execute('PRAGMA journal_mode=DELETE').fetchone()[0])"` + `database.journal_mode: delete`, ou volume nomeado | `hermes doctor` |
| Dependências extras somem após upgrade | rebuild falhou/sem espaço → volta ao ambiente da imagem | liberar espaço (cache uv + 256 MB); próximo boot | log `[stage2] dependency environment:` |
| Sandbox sem alcançar iron-proxy (Linux) | `ufw` bloqueia `docker0` | `sudo ufw allow in on docker0 to any port 9090 proto tcp` (e 9091) | `docker run --rm --add-host host.docker.internal:host-gateway busybox nc -zv -w 3 host.docker.internal 9090` |
| Sandbox 403 / 401 / erro SSL | host fora da allowlist / tokens rotacionados / CA não montada | `extra_allowed_hosts` + `setup` + restart; reiniciar sandboxes; checar `proxy.enabled` | `hermes egress status`; `cat /etc/ssl/certs/hermes-egress-ca.crt` |
(fonte: docker.md § Troubleshooting e seções citadas; docker/stage2-hook.sh; docker/main-wrapper.sh; docker/tini-shim.sh; docker/s6-rc.d/dashboard/finish; egress/iron-proxy.md § Troubleshooting)

---

## 6. Segurança

- **Modelo de isolamento**: container roda serviços como `hermes` (não-root); `/opt/hermes` imutável; estado mutável só em `/opt/data`. Gateways de perfil ficam numa árvore s6 que roda como `hermes`, separada da árvore root (scripts graváveis por `hermes` nunca rodam como root). Serviços estáticos: `supervise/` com dono root, grupo `hermes` só com controle mínimo. (fonte: docker.md § Immutable install tree; docker/s6-rc.d/profile-gateways/run; docker/cont-init.d/015-supervise-perms)
- **Fronteira de execução**: o terminal backend é a fronteira primária; com backend `local`, comandos rodam no mesmo container que tem `.env`. Para mais isolamento: combinar segmentação de rede com backend sandbox (Docker, Modal, Daytona). (fonte: egress/network-isolation.md § Threat Model; § Limitations)
- **O que o container alcança**: com `network_mode: host`, tudo. Com override `internal`/`egress`, o gateway (dual-homed) ainda tem egress; DNS externo continua resolvível na rede `internal` sem resolvedor local. (fonte: egress/network-isolation.md)
- **iron-proxy** (sandbox do backend Docker): sandbox só tem tokens opacos; daemon no host troca pelo segredo real; nunca bind `0.0.0.0` (Linux: gateway da bridge `172.17.0.1:<tunnel_port>`; Docker Desktop: `127.0.0.1`); allowlist default-deny; deny de IMDS/RFC1918 mesmo após DNS rebinding. NÃO protege: host comprometido, chaves AWS SigV4 / `GOOGLE_APPLICATION_CREDENTIALS` (ficam reais no sandbox), sockets crus (Node parcialmente mitigado por `NODE_OPTIONS=--use-openssl-ca`), arquivos de credencial montados (`terminal.credential_files`), exfiltração para host permitido, roubo de `ca.key`. Com `enforce_on_docker: true` o sandbox é recusado se o proxy estiver habilitado e parado, ou se `docker_env`/`docker_forward_env`/`docker_extra_args` (`-e HTTPS_PROXY=`, `--env-file`, `--network`) colidirem. (fonte: egress/iron-proxy.md § Bind policy; § Security model; § Failure modes)
- **Dashboard/API expostos**: auth obrigatória em bind não-loopback (origem: campanha de jun/2026 que usou dashboards e API servers expostos para plantar backdoor de chave SSH via config MCP). Abrir portas em máquina exposta à internet é risco. `trusted_proxies` só com IP/CIDR limitados. API server: `API_SERVER_KEY` obrigatória ao expor. (fonte: docker.md § Running the dashboard warning; § Running in gateway mode; docker-compose.yml comentários)
- **Segredos no compose**: preferir `.env` em `/opt/data` (forçado `600` a cada boot) ou `environment:` com `${VAR}` interpolado do host; `-e` útil para secret managers "sem chaves no disco". Para SA JSON: montar `:ro` e apontar a var para o caminho. `auth.json` e `.env` semeados com umask 077. `.dockerignore` impede `.env`, `data/`, `.hermes-docker/` etc. de vazarem para camadas da imagem. O backup zip contém `.env`/`auth.json` — tratar como segredo. (fonte: docker.md § Environment variable forwarding; docker-compose.yml; stage2-hook.sh; .dockerignore; backup-and-transfer.md)
- **Proveniência/supply chain**: base Debian por digest, SQLite, s6-overlay e toolchain PM verificados por sha256; `/etc/hermes/image-provenance.json` `0444`. (fonte: Dockerfile)
- **Fly**: stage2 dá ao grupo `hermes` escrita no socket `/.fly/api` (controla só a própria máquina). (fonte: stage2-hook.sh § Fly Machines API socket)
- **Hardening do container** (`read_only: true`, `cap_drop`, `no-new-privileges`, seccomp/AppArmor custom, rootless): **não documentado**. Observação factual: o boot depende de root para `usermod`/`groupmod`/`chown`/`groupadd` e escreve em `/etc/group` (socket docker) — impacto de cap drops/rootfs read-only não é discutido. (fonte: stage2-hook.sh)

---

## 7. Lacunas e contradições

1. **ENTRYPOINT**: `docker-compose.yml` (comentário) diz que o default é `["/init", "/opt/hermes/docker/main-wrapper.sh"]`; o `Dockerfile` real usa `[ "/opt/hermes/docker/entrypoint-dispatch.sh" ]` (que só então chama `/init`). O mesmo comentário cita "dashboard toggle" entre os cont-init.d — não existe; o toggle está no `run` do serviço s6. (fonte: docker-compose.yml linhas 18–24; Dockerfile final; docker/cont-init.d/)
2. **`docker-compose.windows.yml` usa `--insecure`** e `HERMES_DASHBOARD_HOST=0.0.0.0` sem provider de auth, enquanto docker.md diz que `--insecure` foi removido/é no-op e que bind não-loopback sem provider falha fechado; o próprio `docker-compose.yml` diz "do NOT pass --insecure --host 0.0.0.0". O comportamento real da flag `--insecure` na CLI: não documentado aqui. (fonte: docker-compose.windows.yml; docker.md § Running the dashboard)
3. **Tamanho mínimo de `API_SERVER_KEY`**: docker.md diz "minimum 8 characters"; stage2 diz que o startup guard recusa `<16`. (fonte: docker.md § Running in gateway mode; stage2-hook.sh)
4. **`API_SERVER_ENABLED`**: docker.md diz que o API server é condicionado a `API_SERVER_ENABLED=true`; stage2 gera `API_SERVER_KEY` em todo boot para um api_server loopback (cron fires) sem mencionar `API_SERVER_ENABLED`. O compose do repo também fala só de `API_SERVER_KEY`/`API_SERVER_HOST`. Relação exata: não documentada. (fonte: docker.md; stage2-hook.sh; docker-compose.yml)
5. **Precedência `-e` vs `.env`**: docker.md diz "Direct `-e` flags override values from `.env`"; stage2 diz que `.env` é carregado com `override=True` e vence (para `API_SERVER_KEY`); docker.md também diz que `HERMES_DASHBOARD_PUBLIC_URL` do `.env` sobrepõe o env do container. Regra geral ambígua. (fonte: docker.md § Environment variable forwarding, § Moving a dashboard backend; stage2-hook.sh)
6. **Conteúdo da imagem**: docker.md diz "Debian 13.4", "Python 3.14" e "Node.js 26 and npm from the digest-pinned Node source image"; o Dockerfile usa `debian:trixie-20261020` e obtém node/npm/python via PM (`pm/lock.json`), sem estágio de imagem Node. Lista de extras do doc omite `matrix-e2ee`, `google-chat`, `fal`, `documents`. (fonte: docker.md § What the Dockerfile does; Dockerfile)
7. **Gateway em volume novo**: docker.md diz que "a fresh container ships with one supervised gateway out of the box"; stage2 diz que sem `gateway_state.json` o slot `gateway-default` é registrado mas fica DOWN até alguém iniciar (motivo de `HERMES_GATEWAY_BOOTSTRAP_STATE`). Não fica claro se `CMD gateway run` inicia o slot nesse caso (provável pelo texto "gateway run is automatically supervised", mas não explícito). (fonte: docker.md § Why one container; stage2-hook.sh § gateway_state.json)
8. **Dashboard em container separado**: docker.md diz que funciona se compartilhar namespace de PID e rede com o host ("e.g. `network_mode: host`, as the repo's own docker-compose.yml does"); o compose do repo tem `network_mode: host` mas **não** `pid: host`. (fonte: docker.md § Running the dashboard; docker-compose.yml)
9. **network-isolation.md inconsistente com o compose**: diagrama cita serviços `hermes-agent` e `hermes-gtw` inexistentes; o "agent core" é o próprio serviço `gateway`, que no override fica em `internal` + `egress`, então o teste "From the agent container: this should FAIL (no egress)" executado em `gateway` contradiz a topologia (só faria sentido forçando proxy). Porta `9119` publicada no `gateway` embora o dashboard seja outro serviço; publicação de porta em rede `internal: true` não discutida. (fonte: egress/network-isolation.md)
10. **iron-proxy com Hermes dentro do Docker**: o doc assume daemon no host e backend Docker no host; usar iron-proxy quando o próprio Hermes roda em container (bind na bridge, socket montado) não é documentado. `egress/index.md` diz "remote terminal sandboxes" mas a v1 só cobre Docker. (fonte: egress/iron-proxy.md; egress/index.md)
11. **Healthcheck**: não há `HEALTHCHECK`; caminho do health endpoint da 8642 não documentado neste slice. (fonte: Dockerfile; docker.md)
12. **Tabela de volumes incompleta** em docker.md (omite `profiles/`, `installs/`, `state.db`, `auth.json`, `cache/uv`, `workspace/`, `plans/`, `backups/`, `pairing/`). (fonte: docker.md § Persistent volumes vs stage2-hook.sh)
13. **UID no doc**: "`docker exec` drops to UID 10000" — com `HERMES_UID` remapeado, o drop é para o usuário `hermes` com o UID remapeado. (fonte: docker.md vs stage2-hook.sh/hermes-exec-shim.sh)
14. **Backup/restore em container e migração entre hosts self-hosted**: não documentados (só Desktop/Webapp/Cloud e CLI genérica). (fonte: backup-and-transfer.md)
15. **Não documentado neste slice**: WhatsApp bridge em container, OAuth do Google Workspace em container, hardening (`read_only`, `cap_drop`), riscos de montar o docker socket, rotação de logs do `docker logs`, limites do `S6_*` além dos dois citados.
16. `docker-compose.yml` do repo faz `build: .` (imagem local `hermes-agent`), enquanto todos os exemplos de docker.md usam `nousresearch/hermes-agent`. (fonte: docker-compose.yml; docker.md § Docker Compose example)
