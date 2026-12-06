# 04 — Instalação (internals), atualização, canais de release e gerenciamento de pacotes

Escopo: `scripts/install.sh`, `setup-hermes.sh`, `updating.md`, `package-management.md`, `switching-to-source.md`, `termux.md`, `windows-wsl-quickstart.md`, `learning-path.md`, `pyproject.toml`; skims de `nix-setup.md`, `windows-native.md`, `stable-releases.md`, `source-update-completion.md`, `hermes_cli/release_channels.py`, `hermes_cli/update_channel.py`, `hermes_cli/version_info.py`, `hermes_cli/subcommands/update.py`. Repositório no commit a58c96e. Caminhos de fonte são relativos à raiz do repo; docs relativos a `website/docs/`.

---

## 1. Modelo mental

### 1.1 O que é uma instalação "source" no Linux

- **O instalador não instala dependências pesadas.** `install.sh` é um *bootstrap*: clona o repo, obtém `uv` e um Python de bootstrap, e entrega o checkout para a mesma rotina de "completion" que um `hermes update` executa (publicação de comandos, builds de produtos, manutenção pós-build). Binários de ferramentas, browsers e Node são responsabilidade do PM (`hermes pm install`). (fonte: `scripts/install.sh` § cabeçalho)
- **Dois diretórios distintos:**
  - **Data dir / HERMES_HOME**: `HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"`. (fonte: `scripts/install.sh` § variáveis iniciais)
  - **Code dir / INSTALL_DIR**: padrão `INSTALL_DIR="${INSTALL_DIR:-$HERMES_HOME/hermes-agent}"` — o checkout git fica *dentro* do HERMES_HOME por padrão. (fonte: `scripts/install.sh` § variáveis iniciais)
  - "Flat install": quando a raiz do checkout é o próprio `$HERMES_HOME` (ex.: `HERMES_INSTALL_DIR=$HERMES_HOME`, ou instaladores antigos); o estado de runtime (`state.db`, `state-snapshots/`, `sessions/`, `config.yaml`, `auth.json`, `memories/`…) fica dentro do checkout como arquivos untracked/git-ignored. (fonte: `getting-started/updating.md` § Local changes on non-interactive updates)
- **Checkout git = clone blobless parcial** (`git clone --filter=blob:none`): todos os commits, árvores e tags de release locais; conteúdo de arquivos baixado sob demanda. Instaladores de fim de setembro/2026 faziam clones *treeless* (`--filter=tree:0`), que são convertidos. O instalador desativa `maintenance.commit-graph.enabled`, `gc.writeCommitGraph`, `fetch.writeCommitGraph` no checkout. (fonte: `scripts/install.sh` § stage_repository; `getting-started/updating.md` § `.git` keeps growing in a partial clone)
- **uv**: sempre o artefato fixado em `pm/lock.json` (versão `UV_PIN_VERSION="0.13.5"`), nunca um `uv` já presente no PATH. Vai para `${HERMES_RUNTIME_DIR:-$HERMES_HOME/tools}/uv-0.13.5-<target>/uv` (target: `linux-x64`, `linux-arm64`, `linux-x64-musl`, `linux-arm64-musl`, `darwin-x64`, `darwin-arm64`). (fonte: `scripts/install.sh` § uv_bootstrap_pin, ensure_uv)
- **Python de bootstrap**: versão lida de `packages.python.version` em `pm/lock.json` (major.minor; fallback `3.14`). Prefere um Python gerenciado pelo uv, depois um Python do sistema com o mesmo minor, senão baixa com `uv python install --no-bin --no-registry`. Esse interpretador só serve para iniciar o PM; o PM é dono do runtime final. (fonte: `scripts/install.sh` § bootstrap_python)
- **PM (`python -m pm.cli install`)** cria o ambiente de dependências ("hash-verified via uv.lock"), provisiona ferramentas e seleciona o extra `all`. (fonte: `scripts/install.sh` § bootstrap_pm; `reference/package-management.md` § Source installs and packaged builds)
- **Node**: chega via PM conforme os builds pedem ("Node, browsers and the frontend build tools arrive through pm as the build asks for them"). (fonte: `scripts/install.sh` § stage_products)
- **Launchers**: `hermes_cli/source_completion.py --source "$INSTALL_DIR"` publica os comandos; há um launcher interno `$INSTALL_DIR/.hermes/bin/hermes` (usado pelos stages `setup`/`gateway`/`complete`); os comandos de usuário ficam em `~/.local/bin` (o instalador adiciona `~/.local/bin` ao PATH nos rc files). (fonte: `scripts/install.sh` § stage_products, wire_shell_path, stage_setup; `getting-started/updating.md` § Manual Uninstall)
- **Estado gravável do PM** (sob a raiz de dados padrão): `tools/` (store de ferramentas), `cache/partials/` (downloads retomáveis), `installs/INSTALL_KEY/` (seleção e journal por instalação), `installs/INSTALL_KEY/environments/` (gerações Python), `installs/INSTALL_KEY/pm-runtime/generations/`, `installs/INSTALL_KEY/leases/…`, `installs/INSTALL_KEY/locks/`, `logs/update_receipts/`. INSTALL_KEY deriva do caminho canônico do checkout → checkouts distintos têm seleções Python distintas; perfis que compartilham a instalação compartilham o ambiente. (fonte: `reference/package-management.md` § Writable state)
- **Arquivos de pin/estado**: `pm/lock.json` (versões/URLs/SHA-256 das ferramentas), `pm/pyproject.toml`+`pm/uv.lock` (runtime do próprio PM), `pyproject.toml`+`uv.lock` (deps da aplicação), `facts.json` do tool-store e por-instalação, `manifest.json` do payload, `install-stamp.json` (proveniência do build e dono declarado de distribuição/update). (fonte: `reference/package-management.md` § Pins, installed state, and runtime selection)
- **Marcador de conclusão**: `$INSTALL_DIR/.hermes-bootstrap-complete` (JSON com `schemaVersion`, `pinnedCommit`, `pinnedBranch`, `completedAt`). (fonte: `scripts/install.sh` § stage_complete)
- **Data dir criado pelo stage `config`**: `cron/ sessions/ logs/ pairing/ hooks/ image_cache/ audio_cache/ memories/ skills/` sob `$HERMES_HOME`; `.env` copiado de `.env.example` (ou vazio) com `chmod 600`; `config.yaml` copiado de `cli-config.yaml.example` se não existir. (fonte: `scripts/install.sh` § stage_config)

### 1.2 Stages do instalador (ordem autoritativa)

`prerequisites → repository → venv → python-deps → config → products → setup → gateway → complete` (`desktop` existe como stage avulso via `--stage desktop`, mas não é listado no manifesto). (fonte: `scripts/install.sh` § stage_names, stage_record)

| Stage | Título | Input do usuário? | O que faz |
|---|---|---|---|
| `prerequisites` | System prerequisites | não | exige `git` e `curl`; em musl exige `libstdc++.so.6`; em glibc não-root com TTY, se faltar `libatomic.so.1`, faz `sudo -v` para cachear credencial |
| `repository` | Download Hermes Agent | não | clona/repara/atualiza checkout |
| `venv` | Create Python environment | não | só bootstrap de uv+Python ("PM prepares the dependency environment") |
| `python-deps` | Install Python dependencies | não | `python -m pm.cli install [--without …]` |
| `config` | Prepare config and skills | não | diretórios, `.env`, `config.yaml` |
| `products` | Install command and app(+desktop) | não | `source_completion.py`, PATH nos rc |
| `setup` | Configure API keys and settings | **sim** | `hermes setup </dev/tty` |
| `gateway` | Configure gateway service | **sim** | `hermes gateway install --if-missing </dev/tty` |
| `complete` | Finish install | não | grava marker; `hermes update --set-channel` se `--channel` explícito |

(fonte: `scripts/install.sh` § stage_* , stage_record)

### 1.3 Canais de release e identificação de versão

- **Canais de uma instalação source**: `stable` (padrão para checkout do repo oficial: último release `vX.Y.Z` publicado no GitHub — nunca draft, prerelease ou tag canary — na commit exata; move só de release em release) e `main` (todo commit). Forks/mirrors seguem `main`. (fonte: `getting-started/updating.md` § Updating; `hermes_cli/update_channel.py` § default_channel)
- `hermes update --channel` aceita também `canary` ("'stable' and 'canary' select published releases, 'main' the branch tip. Source installs only"). Nomes de canal são validados por regex `[a-z0-9]+(?:-[a-z0-9]+)*` (≤32 chars) e "resolved from the release archive, not a built-in list". (fonte: `hermes_cli/subcommands/update.py`; `hermes_cli/release_channels.py` § validate_name)
- **Políticas de canal no protocolo R2**: `preview`, `stable-release`, `canary-release`, `source-branch`; nomes são objetos R2 (`releases/channels/NAME.json`), sem registro local. Canais de preview são criados por `scripts/release.py --channel NAME …`. (fonte: `hermes_cli/release_channels.py` § _POLICIES, channel_key; `developer-guide/stable-releases.md` § Dynamic channels in R2)
- **Onde a escolha fica salva**: por instalação em `config.yaml` raiz: `update.installs.<id>.channel` (+ `path`), onde `<id>` = sha16 do caminho canônico do checkout. Não existe `update.channel` global (seria inseguro: um `~/.hermes` pode servir host, container e desktop). Ver o id: `hermes update --install-id`. (fonte: `hermes_cli/update_channel.py` § docstring; `getting-started/updating.md` § Updating)
- **Tags**: stable `vMAJOR.MINOR.PATCH` (regex `^v(0|[1-9]\d{0,2})\.(0|[1-9]\d*)\.(0|[1-9]\d*)$`); canary `canary.<YYYYMMDDTHHMMSSZ>-v<stable>` publicando versão `<stable>+canary.<stamp>`; commit builds `commit.<stamp>-v<core>`; tentativas `rc.<N>-vX.Y.Z`; receipts de canal `v0.0.7+channel.<stamp>.<run-id>`. A versão commitada do projeto é sempre `0.0.0` (`pyproject.toml` `version = "0.0.0"`); release jobs estampam a versão. Família SemVer semeada em `0.21.5` (último release CalVer legado, v2026.9.24). (fonte: `hermes_cli/update_channel.py` § regexes; `developer-guide/stable-releases.md` § Order, Tag namespaces and receipts; `pyproject.toml` § [project])
- **Como a versão instalada é identificada** (ordem): 1) `install-stamp.json` (autoritativo para Docker, Nix, desktop); 2) git ao vivo (checkout source sem stamp); 3) `unknown`. Formato exibido: `<base>+<distance>` (ex. `+N.g<sha>`, `.dirty`); checkout sem tags mostra `git.<sha>`. Comando: `hermes --version`. (fonte: `hermes_cli/version_info.py` § docstring, _derived_version; `getting-started/updating.md` § Checking your current version)
- **Desktop/pacotes**: canal "baked" no pacote; stable e canary são aplicações separadas (canary: CLI `hermes-canary`, ícone amarelo); builds one-off `hermes-<short-sha>` não recebem updates. (fonte: `getting-started/updating.md` § Bundled desktop updates)
- **Canary**: roda diariamente às 06:41 UTC com `--no-require-green`. (fonte: `developer-guide/stable-releases.md` § Tag namespaces and receipts)

### 1.4 Como updates são aplicados e revertidos (source checkout)

Fases de `hermes update` (fonte: `getting-started/updating.md` § What happens during an update):
1. **Snapshot pré-update** por perfil em `state-snapshots/` (pairing, cron, `config.yaml`, `.env`, `auth.json`); modo `updates.pre_update_backup` = `quick` (padrão) | `full` | `off`; best-effort (falha → `⚠ Pre-update snapshot FAILED` e continua).
2. **Code update** (branch ou tag stable + submódulos). Em Linux/macOS os gateways desta instalação são pausados imediatamente antes da primeira alteração do checkout.
3. **Validação de sintaxe antes e depois** dos arquivos de `[tool.hermes] update-startup-files`; se falhar após o pull → **auto-rollback** (`git reset --hard <pre-pull-sha>` ou `git checkout --detach <sha>` / `git checkout <branch>`).
4. **Preparação de dependências** pelo PM (plugins incompatíveis vão para `plugins.disabled`, registrados em `plugins.disabled_by_update`; nunca falham o update; só um core que não builda falha).
5. **Migração de config**.
6. **Rebuild do Desktop** (stage-and-swap) se foi buildado deste checkout.
7. **Auto-restart de gateways** (reescreve unit systemd/plist/launchers se divergirem).
8. **Migração multiplex** (2+ perfis com um gateway por perfil → um gateway multiplexado), se não houver bloqueios.

- **Ponto de commit**: depois que a árvore mudou, `hermes update` sai 0 a menos que o código tenha sido revertido; falhas de passos posteriores viram `⚠` + `followups` no receipt e são re-tentadas no próximo launch/update. Exit 2 = recusado/concorrente; exit 1 = nada commitado ou revertido; Ctrl-C pós-commit = 130. (fonte: `developer-guide/source-update-completion.md` § After the commit point nothing fails the update)
- **Completion em processo novo**: o comando envia um request JSON a `update_completion.py` *da árvore nova*; bootstrap stdlib com `-I -S`; PM prepara deps; nada de recarregar módulos antigos. (fonte: `developer-guide/source-update-completion.md` § Phase seam, New-code owner)
- **Sem rollback automático de código após manutenção iniciada** (snapshots SQLite = recuperação de perda de arquivo, não rollback). (fonte: `developer-guide/source-update-completion.md` § Parent lifecycle and failures)
- **Rollback de dados/release**: um release antigo não roda em `state.db` já escrito pelo runtime de gateway; `hermes update` recusa alvos anteriores a isso. (fonte: `getting-started/updating.md` § Rolling back to an older release)

---

## 2. Procedimentos

### 2.1 Instalação nova (Linux/macOS/WSL2)

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
source ~/.bashrc
hermes
```
(fonte: `user-guide/windows-wsl-quickstart.md` § Install Hermes inside WSL; `getting-started/updating.md` § Fetch fails with `not a git repository`)

Passando argumentos via pipe: `curl -fsSL …/install.sh | bash -s -- --dir <path>`. (fonte: `getting-started/updating.md` § Fetch fails with `not a git repository`)

Uso completo do script:
```
install.sh [--channel stable|main] [--branch NAME] [--commit SHA]
           [--dir PATH] [--hermes-home PATH]
           [--manifest] [--stage NAME] [--json]
           [--non-interactive] [--include-desktop] [--verbose]
           [--skip-browser] [--skip-computer-use]
```
(fonte: `scripts/install.sh` § -h|--help)

Outros métodos (só citados aqui; detalhes em outros extratos): Docker (`docker pull nousresearch/hermes-agent:latest` + recriar container com o mesmo mount), Nix (flake/profile), Termux APT, AppImage/MSIX/macOS bundles. (fonte: `getting-started/updating.md` § Updating, Image-managed installs)

Ambiente de desenvolvimento a partir de clone (não é o instalador de usuário):
```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
./setup-hermes.sh          # ou: source ./activate
source ./activate
hermes setup
```
`setup-hermes.sh` aceita só `--runtime-only` e `--test-environment[=…]`; qualquer outra opção → `Unknown setup option` (exit 2). (fonte: `setup-hermes.sh` § parsing de opções, Done; `reference/package-management.md` § Prepare a checkout)

### 2.2 Instalação headless / não interativa

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash -s -- --non-interactive
# depois:
hermes setup
hermes gateway install
```
- `--non-interactive` (alias `--skip-setup`) pula os stages `setup` e `gateway` (marcados `skipped`, reason `needs user input`). (fonte: `scripts/install.sh` § run_stage, parsing)
- Sem TTY (`/dev/tty` não abre — ex. Docker build, `curl | bash` sem terminal), os stages `setup`/`gateway` são pulados com aviso `run 'hermes setup' after install` / `run 'hermes gateway install' after install`. (fonte: `scripts/install.sh` § has_terminal, stage_setup, stage_gateway)
- Em modo não interativo o pré-cache de `sudo` para `libatomic` não é feito. (fonte: `scripts/install.sh` § stage_prerequisites)
- Saída completa (sem linha de status): `--verbose`, ou env `CI`, `GITHUB_ACTIONS`, `HERMES_INSTALL_VERBOSE`, ou stdout não-TTY. (fonte: `scripts/install.sh` § quiet_output)
- Protocolo de stages (para drivers como Hermes-Setup): `--manifest` (JSON `{"protocol_version":1,"stages":[…]}`), `--stage NAME [--json]` (emite `{"ok":…,"stage":…,"skipped":…,"reason":…}`). (fonte: `scripts/install.sh` § emit_manifest, json_frame)

### 2.3 Fixar canal / versão

| Objetivo | Comando |
|---|---|
| Instalar ponta do `main` | `install.sh --channel main` ou `HERMES_INSTALL_CHANNEL=main` (salvo como `hermes update --set-channel main`) |
| Instalar stable (padrão no repo oficial, branch main) | sem flag, ou `--channel stable` |
| Fixar um commit | `install.sh --commit <SHA>` (o commit precisa estar em `--branch`, senão `commit <SHA> is not on branch <BRANCH>`); HEAD fica detached |
| Branch específica | `install.sh --branch NAME` (instalada na ponta) |
| Mudar canal persistente | `hermes update --set-channel main` / `--set-channel stable` |
| Override de uma execução | `hermes update --channel main` (nada é salvo) |
| Atualizar contra branch | `hermes update --branch NAME` (one-run) |

(fonte: `scripts/install.sh` § stable_target, stage_repository; `getting-started/updating.md` § Updating, Updating against a non-default branch)

- `--set-channel stable` fixa o checkout na commit exata do release, *mesmo que mais antiga* (o Desktop chama isso de rollback; `hermes update --check` diz que o checkout é mais novo). Instalação que nunca escolheu canal só anda para frente. (fonte: `getting-started/updating.md` § Updating)
- Resolução do último stable pelo instalador: API GitHub `releases/latest` → redirect de `github.com/…/releases/latest` → maior tag `vX.Y.Z` via `git ls-remote`. Instalação nova sem resposta → falha (`Rerun the installer to retry, or pass --channel main`). (fonte: `scripts/install.sh` § latest_stable_release, stable_unreachable)

### 2.4 `hermes update` e flags

`hermes update --check` compara com o alvo do canal sem aplicar código/deps/restart (pode buscar metadados git; "not a promise of zero filesystem writes").

| Flag | Efeito |
|---|---|
| `--gateway` | modo gateway: IPC por arquivo para prompts (uso interno do `/update`) |
| `--check` | verifica se há update sem instalar |
| `--plan` | mostra plano (tipo de instalação git/docker/nix, serviços, supervisores, versões, mecanismo de restart); read-only |
| `--list-venv-holders` | Windows: lista processos que travam o venv (JSON); exit 0 livre / 3 com holders; sempre `[]` fora do Windows |
| `--no-backup` | pula snapshot rápido e zip; sobrepõe `updates.pre_update_backup` |
| `--backup` | força backup FULL |
| `--yes`, `-y` | aceita migração de config e restauração de stash; pula prompt de fork-upstream; entrada de API key é pulada (rodar `hermes config migrate` depois) |
| `--keep-stash` | stasha mas não reaplica mudanças locais (usado pelo Desktop) |
| `--branch NAME` | atualiza contra a branch (auto-stash, `git checkout -B <name> origin/<name>`) |
| `--switch-branch` | com `updates.parked_branch_strategy: update_in_place`, força o caminho "switch" nesta execução |
| `--force` | Linux/macOS: para todos os gateways imediatamente (kill após ~12 s); Windows: prossegue com outro `hermes.exe` detectado |
| `--force-venv` | Windows: muta o venv mesmo com processos segurando-o |
| `--set-channel CHANNEL` | persiste canal desta instalação |
| `--install-id` | imprime id e caminho da instalação |
| `--channel CHANNEL` | canal só nesta execução (`stable`, `canary`, `main`; só source) |
| `--no-gateway-restart` | atualiza código e deps mas adia restart da frota (para updates rodando dentro do cgroup do gateway) |

(fonte: `hermes_cli/subcommands/update.py`; `getting-started/updating.md` § Gateway downtime during an update, Preview-only, Fleet preview)

Pelo chat: `/update` (Telegram, Discord, Slack, WhatsApp, Teams) — puxa código, atualiza deps, reinicia gateways; bot offline ~5–15 s. (fonte: `getting-started/updating.md` § Updating from Messaging Platforms)

Validação pós-update recomendada:
```bash
git status --short
hermes doctor
hermes --version
hermes gateway status
hermes pm status
```
(fonte: `getting-started/updating.md` § Recommended Post-Update Validation)

### 2.5 Rollback / recuperação após update falho

- **Update que quebrou sintaxe**: auto-rollback automático; rodar `hermes update` de novo quando o fix upstream chegar. (fonte: `getting-started/updating.md` § What happens during an update, item 3)
- **Commits locais perdidos por reset**: estão em `refs/hermes-update-backups/diverged-main-<stamp>-<sha>`; `git log origin/main..<ref>`; recuperar com `git branch <name> <ref>` ou `git cherry-pick`. Mantém os 10 mais novos por tipo, descarta >30 dias. (fonte: `getting-started/updating.md` § Local commits on the target branch)
- **Mudanças locais stasheadas** (Desktop/`--keep-stash`):
  ```bash
  cd ~/.hermes/hermes-agent
  git stash list --format='%gd %H %s'
  git stash apply stash@{0}
  ```
  Instalador também cria `hermes-install-autostash-<stamp>`. (fonte: `getting-started/updating.md` § Local changes on non-interactive updates; `scripts/install.sh` § stage_repository)
- **Voltar para release anterior** (com dados):
  1. `hermes gateway stop`
  2. checkout do release antigo
  3. restaurar snapshot (`/snapshot restore <id>`) ou backup full (`hermes import <backup.zip>`). Snapshots quick pulam `state.db` > 1 GiB → precisa de backup full. Sessões após o update se perdem.
  (fonte: `getting-started/updating.md` § Rolling back to an older release)
- **Rollback manual de código**: após mudar a revisão rodar `python -m pm.cli install`; `pip install` puro não equivale. Checkout de código não é rollback de dados. (fonte: `getting-started/updating.md` § Manual source maintenance and rollback)
- **`.git` danificado** ("This Hermes checkout's git data is damaged"): rodar o instalador de novo; ele move o checkout para `hermes-agent.broken-<timestamp>` e clona fresco. (fonte: `getting-started/updating.md` § Fetch fails with `not a git repository`; `scripts/install.sh` § stage_repository)
- **Deps quebradas**: `hermes pm repair` e reiniciar. (fonte: `reference/package-management.md` § Diagnostics)
- **Gateways rodando código velho após deps falharem**: `hermes update` de novo e depois `hermes gateway restart`. (fonte: `getting-started/updating.md` § Gateway downtime during an update)
- **Nix**: `nix profile rollback`. (fonte: `getting-started/updating.md` § Note for Nix users)

### 2.6 Alternar entre instalação empacotada e source

1. `hermes backup` e `hermes gateway status`; guardar backup fora de diretórios a remover.
2. Sair do Desktop e `hermes gateway stop` (sair do app não para gateway independente).
3. `git clone https://github.com/NousResearch/hermes-agent.git && cd hermes-agent`
4. Escolher `HERMES_HOME` antes, depois `source ./activate` e `hermes --version`.
5. Mesmo `HERMES_HOME` para uso normal; home separado para desenvolvimento (`export HERMES_HOME="$HOME/hermes-source-data"`).
6. Voltar: parar runtime source, `deactivate`, abrir app empacotado, conferir `command -v hermes`. Retornar a versão mais antiga não desfaz migrações de schema.
(fonte: `user-guide/switching-to-source.md` § 1–4, Switch back without assuming a downgrade is safe)

Docker: `/opt/data` é caminho do container; um `docker build -t hermes-agent .` produz outra instalação image-managed, não um checkout auto-atualizável. (fonte: `user-guide/switching-to-source.md` § Docker users)

### 2.7 Desinstalar

```bash
hermes uninstall --dry-run
hermes uninstall            # pode preservar config/dados
hermes uninstall --full     # remove dados também
hermes uninstall --data     # remove dados do usuário sem apagar código empacotado
```
- Todos os modos validam `HERMES_HOME` antes (recusa raiz, home do usuário ou acima, dentro do install dir, não-diretório, sem estado Hermes). `--full` recusa `HERMES_HOME` symlink; `--yes --full` nunca remove `profiles/` nomeados. `--data` deixa `.hermes-data-removed`. (fonte: `getting-started/updating.md` § Uninstalling)
- Manual:
  ```bash
  hermes gateway stop
  systemctl --user disable hermes-gateway
  rm -f ~/.local/bin/hermes
  rm -rf /path/to/hermes-agent
  rm -rf ~/.hermes            # opcional
  ```
  (fonte: `getting-started/updating.md` § Manual Uninstall)
- Termux: `pkg uninstall hermes-agent` (preserva config, sessões, skills, memórias). (fonte: `getting-started/termux.md` § Uninstall)

### 2.8 Mover uma instalação

- Para outra máquina: `hermes backup` + `hermes import` (não os backups de update). (fonte: `getting-started/updating.md` § Full pre-update backup tip)
- Mover o checkout na mesma máquina: **não documentado** como procedimento. Fatos relevantes: id do canal e INSTALL_KEY do PM derivam do caminho canônico do checkout (um novo caminho = novo id/estado); estados órfãos são coletados por `pm gc`. Reinstalar com `--dir <path>` é o mecanismo do instalador para outro local. (fonte: `hermes_cli/update_channel.py` § docstring; `reference/package-management.md` § Writable state, Commands)
- Mudar `HERMES_HOME` não move dados nem estado de runtime; rodar o bootstrap para o novo home. (fonte: `user-guide/switching-to-source.md` § 4)

### 2.9 Termux (Android)

```bash
pkg install curl gnupg
mkdir -p "$PREFIX/etc/apt/keyrings"
curl -fsSL https://hermes-assets.nousresearch.com/releases/termux/canary/key.asc -o "$PREFIX/etc/apt/keyrings/hermes-agent.asc"
gpg --show-keys --with-fingerprint "$PREFIX/etc/apt/keyrings/hermes-agent.asc"
# esperado: C572 B5FD D1A2 9CCF A9A9 12B6 840B 0848 E139 156D
printf '%s\n' "deb [signed-by=$PREFIX/etc/apt/keyrings/hermes-agent.asc] https://hermes-assets.nousresearch.com/releases/termux/canary hermes-canary main" > "$PREFIX/etc/apt/sources.list.d/hermes-agent.list"
pkg update && pkg install hermes-agent
hermes setup && hermes --tui
# update: pkg update && pkg upgrade hermes-agent
```
(fonte: `getting-started/termux.md` § Install, Files and updates)

---

## 3. Parâmetros

### 3.1 Flags e env vars do `install.sh`

| Flag / Env | Padrão | Efeito |
|---|---|---|
| `--channel stable\|main` / `HERMES_INSTALL_CHANNEL` | vazio → stable se repo oficial e branch `main`; senão segue a branch | canal; valor explícito é persistido via `hermes update --set-channel` no stage `complete`. Outro valor → exit 2 |
| `--branch NAME` (`-Branch`) | `main` | branch a clonar/seguir |
| `--commit SHA` (`-Commit`) | vazio | fixa commit (deve estar na branch); desabilita resolução stable |
| `--dir PATH` / `HERMES_INSTALL_DIR` | `$HERMES_HOME/hermes-agent` | diretório do checkout |
| `--hermes-home PATH` (`-HermesHome`) / `HERMES_HOME` | `$HOME/.hermes` | data dir |
| `HERMES_REPO_URL` | `https://github.com/NousResearch/hermes-agent.git` | origem; em reruns também reaponta `origin` |
| `HERMES_RUNTIME_DIR` | `$HERMES_HOME/tools` | store onde o uv é colocado |
| `--non-interactive` / `--skip-setup` (`-NonInteractive`) | off | pula `setup` e `gateway` |
| `--include-desktop` (`-IncludeDesktop`) | off | builda o desktop dentro de `products` (também automático se já existe build desktop no checkout) |
| `--skip-browser` / `--no-playwright` (`-SkipBrowser`) | off | `pm install --without agent-browser`; lembrado por instalações futuras e `hermes update`; desfazer: `hermes pm install chromium` |
| `--skip-computer-use` (`-SkipComputerUse`) | off | `--without cua-driver`; desfazer: `hermes pm install cua-driver` |
| `--verbose` / `HERMES_INSTALL_VERBOSE` / `CI` / `GITHUB_ACTIONS` | off | stream completo das saídas |
| `--manifest`, `--stage NAME`, `--json` | — | protocolo de stages |
| `NO_COLOR` | — | desativa cor |
| `UV_NO_CONFIG=1` | exportado pelo script | impede uv de ler `uv.toml`/`pyproject.toml` do home errado sob `sudo -u` (#21269) |
| `TERMUX_VERSION` / `PREFIX=*com.termux/files/usr*` | — | detecta Termux e aborta |

(fonte: `scripts/install.sh` § parsing, variáveis, quiet_output, check_platform, bootstrap_pm; `getting-started/updating.md` § Local changes on non-interactive updates)

Arquivos/paths gerados: `$HERMES_HOME/logs/install.log` (log do modo quiet), `$HERMES_HOME/telemetry/shared_metrics/pending_installs/<id>.json` (receipt local), `$INSTALL_DIR/.hermes-bootstrap-complete`. (fonte: `scripts/install.sh` § INSTALL_LOG, write_install_receipt, stage_complete)

### 3.2 Chaves de config e env vars de update

| Chave / Env | Padrão | Efeito |
|---|---|---|
| `updates.check` | `true` | `false` suprime avisos passivos de versão e requisições de checagem (não afeta Desktop nem `hermes update --check`) |
| `updates.pre_update_backup` | `quick` | `quick` \| `full` \| `off`; legado `true`=`full`, `false`=`off` |
| `updates.non_interactive_local_changes` | `stash` | `stash` (auto-restaura) \| `discard` (descarta via stash-drop) para updates sem terminal |
| `updates.parked_branch_strategy` | switch (padrão) | `update_in_place` mescla `origin/main` na branch atual (tag de segurança `pre-update-<stamp>`) |
| `updates.auto_switch_parked_branch` | (true implícito) | `false` desativa o auto-switch de branch estacionada |
| `update.installs.<id>.channel` / `.path` | não definido → padrão por origem | canal persistido por instalação |
| `agent.restart_after_turn_timeout` | 30 min | intervalo de aviso enquanto o gateway drena |
| `agent.gateway_timeout`, `cron.inflight_max_minutes` (30 min) | — | trabalho "travado" é excluído da espera de restart |
| `cron.require_restart_safe_scope` | — | relacionado a workers de cron em scope systemd próprio |
| `security.allow_lazy_installs` | (true implícito) | `false` desativa instalação on-demand |
| `worktrees.install_state_retention_days` | 14 (0 = para sempre) | retenção de estado órfão para `pm gc` |
| `HERMES_GATEWAY_LOCK_DIR` / `$XDG_STATE_HOME/hermes/gateway-locks` | — | diretório de rendezvous do host (registro de restart devido `host-update-restart-<install key>.json`) |
| `UV_CONCURRENT_DOWNLOADS=1`, `UV_HTTP_TIMEOUT` | — | links lentos (usar o primeiro antes de aumentar o segundo) |
| `UV_INDEX_URL` / `index-url` em `pip.conf`; `UV_EXTRA_INDEX_URL`, `UV_NATIVE_TLS`, `UV_INSECURE_HOST`, `UV_HTTP_RETRIES` | — | mirrors/transporte respeitados pelo PM |
| `npm_config_registry`, `npm_config_userconfig`, `$HERMES_HOME/npmrc`, `~/.npmrc` | — | registry para pnpm/npm do PM |
| Desktop `updates.json` `"backgroundPrestage": false` | `true` | desliga pré-staging em background |

(fonte: `getting-started/updating.md` § Passive update notices, Full pre-update backup, Local changes…, Checkout parked on a feature branch, Why the gateway restart can take a while, Update receipts…, Background update pre-staging; `reference/package-management.md` § Lazy-install policy, Commands (`pm gc`), Release age and package mirrors; `hermes_cli/update_channel.py` § docstring)

Logs/estado de update: `~/.hermes/logs/update.log` (espelho de toda saída), `~/.hermes/logs/update_receipts/` (últimos 20, `latest.json`), `serve_restart_pending/`, `logs/gateway-update-resume.log`, `.git/hermes-update.lock`. (fonte: `getting-started/updating.md` § If your terminal disconnects…, Update receipts…, Manual backend restart reminders, Gateway downtime…, When an update or launch refuses…)

### 3.3 Pré-requisitos de sistema

| Item | Requisito | Quem provê |
|---|---|---|
| SO | Linux (glibc ou musl) ou macOS (Darwin). Outros → `unsupported platform`; Windows → `install.ps1` | — |
| Arquitetura | x86_64/amd64 ou arm64/aarch64; senão `no pinned uv build for this platform` | — |
| `git` | obrigatório (sem versão mínima no script); git ≥ 2.53 tem bug com partial clone sem `.promisor` (tratado) | sistema |
| `curl` | obrigatório | sistema |
| `sha256sum` ou `shasum` | usado para verificar o uv | sistema |
| `tar` (suporte a `-o`), `od`, `awk`, `find`, `mktemp` | usados pelo script | sistema |
| `libstdc++.so.6` | obrigatório em musl (Alpine: `apk add libstdc++`; Void: `xbps-install libstdc++`) | sistema |
| `libatomic.so.1` | glibc: necessário ao Node; PM instala o pacote da distro com `sudo -n` (Debian/Ubuntu: `libatomic1`) | PM/sistema |
| Python | **3.14** (runtime). `requires-python = ">=3.11,<3.15"` só para ponte de update de venvs antigos | uv/PM |
| uv | `0.13.5` fixado | instalador |
| Node.js, npm, pnpm | versões de `pm/lock.json`; pnpm `^12` (`engines.pnpm`) | PM |
| Compilador C | só para deps sem wheel; sem compilador → hint `sudo apt install build-essential` | sistema |
| ripgrep, ffmpeg | não documentado no instalador; Nix/Termux os incluem; "The shell's uv, node, npm, ripgrep and ffmpeg are the lock's builds too" (contexto `nix develop`) | PM (lock) — versão mínima não documentada |
| WSL | WSL2 obrigatório (WSL1 não confiável); systemd recomendado | — |
| AppImage desktop | x86_64: glibc 2.35+ (Ubuntu 22.04/Debian 12; CUDA/ROCm 2.38+); arm64: glibc 2.39+ | — |

(fonte: `scripts/install.sh` § check_platform, uv_bootstrap_target, stage_prerequisites, ensure_uv, bootstrap_python; `getting-started/updating.md` § Python 3.14 and older interpreters, Bundled desktop updates, Fetch fails with `should_include_obj…`; `reference/package-management.md` § Prepare a checkout, Work on this source tree, Python operation interfaces; `user-guide/windows-wsl-quickstart.md` § Install WSL2; `pyproject.toml` § requires-python)

### 3.4 `pyproject.toml` — essencial para operador

- `requires-python = ">=3.11,<3.15"`; todas as deps de runtime com marcador `python_version >= '3.14'`; `[tool.uv] environments = ["python_version >= '3.14'"]`. Deps core exatamente fixadas (`==X.Y.Z`) desde 2026-05-12 (resposta ao worm Mini Shai-Hulud em `mistralai 2.4.6`). (fonte: `pyproject.toml` § [project], [tool.uv])
- **Entry points**: `hermes = "hermes_cli.main:main"`, `hermes-agent = "agent.legacy_cli:main"`, `hermes-acp = "acp_adapter.entry:main"`. (fonte: `pyproject.toml` § [project.scripts])
- **`[all]`** (selecionado por instaladores source): `cron`, `pty`, `mcp`, `uvloop`, `sms`, `acp`, `google`, `web`, `youtube`. Política: só o que não pode ser preparado on-demand. (fonte: `pyproject.toml` § all)
- **Extras sob demanda (fora de `[all]`)** e o que habilitam:

  provider: `anthropic`, `bedrock`, `vertex`, `azure-identity` · busca: `exa`, `firecrawl`, `parallel-web`, `ddgs` · imagem: `fal` · TTS/STT: `edge-tts`, `tts-premium` (elevenlabs), `mistral`, `neutts` (só Python <3.14), `kittentts` (opt-in explícito), `piper`, `voice`, `stt-whisper`, `audio-io`, `wake*`, `silk` · mensageria: `telegram`, `discord`, `slack`, `matrix`/`matrix-e2ee` (só Linux), `teams`, `sms`, `feishu`, `google-chat`, `messaging` · `google` (skill google-workspace: Gmail, Calendar, Drive, Contacts, Sheets, Docs) · `web` (`hermes dashboard`) · `computer-use` (cliente MCP do `cua-driver`) · sandboxes: `modal`, `daytona`, `vercel` · `keychain`, `otlp`, `documents`, `documents-pdf`, `doc-extract`, `trace-upload` · perfis `termux`, `termux-all` · no-op de compatibilidade: `vision`, `pty`, `cron`, `nemo-relay`.

Gates de plataforma em `[tool.hermes.extras-platforms]` (ex.: `matrix = "sys_platform == 'linux'"`). (fonte: `pyproject.toml` § [project.optional-dependencies], [tool.hermes.extras-platforms])

---

## 4. Armadilhas e avisos

- **root vs não-root**: o script não proíbe root. Como root, `tar -o` evita herdar uid 1001 do tarball do uv; não-root com TTY cacheia `sudo -v` para o PM instalar `libatomic` com `sudo -n`; o ticket é renovado com `sudo -n -v` antes do PM. Sob `sudo -u <user>` o `UV_NO_CONFIG=1` evita ler config do home errado. Restrições adicionais de root: não documentado. (fonte: `scripts/install.sh` § ensure_uv, stage_prerequisites, bootstrap_pm)
- **`sudo hermes update`** deixa lock read-only em `.git`; ainda utilizável em macOS/Linux; mas checkout de outra conta faz `hermes desktop` recusar com `.../.git/hermes-update.lock is not writable`. (fonte: `getting-started/updating.md` § When an update or launch refuses instead of guessing)
- **PATH**: o instalador grava `~/.local/bin` em `~/.bashrc`, `~/.profile` (e `~/.bash_profile`/`~/.bash_login` se existirem), ou `~/.zshrc`+`~/.zprofile`, ou `~/.config/fish/config.fish`, baseado em `$SHELL`; respeita linha existente. O shell atual não herda → `source ~/.bashrc` ou novo terminal ("`hermes` not found after running the installer"). (fonte: `scripts/install.sh` § wire_shell_path, print_path_reload_hint; `user-guide/windows-wsl-quickstart.md` § Common pitfalls)
- **Diretório de destino ocupado**: `$INSTALL_DIR` existente e não-checkout → `exists and is not a Hermes git checkout. Move it aside, or install elsewhere with --dir <path>`. Diretório vazio é aproveitado. (fonte: `scripts/install.sh` § stage_repository)
- **`GIT_DIR`/`GIT_WORK_TREE` exportados** (dotfiles alias, hook) redirecionariam o git; o instalador os remove por stage (#146032); `$HOME` gerenciado por git é protegido com `GIT_CEILING_DIRECTORIES`. (fonte: `scripts/install.sh` § drop_git_location_env, stage_repository)
- **Python antigo**: `pip install .`, `uv pip install .`, `pip install -e .`, Homebrew/PyPI em 3.11–3.13 instalam **sem dependências** e não importam — não suportado. Launcher apontando para venv pré-PM: reparar com `hermes update` ou `python -m pm.cli install`, não reinstalando no venv velho. (fonte: `getting-started/updating.md` § Python 3.14 and older interpreters)
- **Não mexer com pip/uv cru** em ambientes Hermes; não editar `facts.json` nem caminhos de geração. (fonte: `reference/package-management.md` § Developer workflow, Writable state)
- **Rerun do instalador não é update**: só avança o checkout para o release se ele *descende* do HEAD; caso contrário mantém e deixa para `hermes update`. Com canal escolhido ≠ `main`, rerun nunca move o checkout. Em branch não fast-forward, faz backup em `refs/hermes-update-backups/…` e `git reset --hard origin/<branch>`. Mudanças locais são stasheadas (`hermes-install-autostash-<stamp>`); se não for possível stashear, aborta. (fonte: `scripts/install.sh` § stage_repository; `getting-started/updating.md` § Updating)
- **Commits locais em `main`** são resetados no update (salvos em refs de backup). Para patches permanentes use branch própria com `update_in_place`. (fonte: `getting-started/updating.md` § Local commits on the target branch)
- **Branch estacionada suja** → update de código **SKIPPED** com aviso; linha final mostra branch/HEAD reais (`✓ Update complete! [main @ 30fcf9580]`). (fonte: `getting-started/updating.md` § Checkout parked on a feature branch)
- **Flat install**: arquivos untracked não ignorados na raiz entram no autostash; mova-os ou use `.git/info/exclude`. (fonte: `getting-started/updating.md` § Local changes on non-interactive updates)
- **Gateway durante update**: em Linux/macOS é pausado antes da mudança do checkout e reiniciado após deps (bots offline nesse intervalo). Restart espera ociosidade; nunca interrompe trabalho vivo por timer (só `--force`). Update lançado *de dentro* do gateway morre no próprio restart (`KillMode=mixed`) → usar `--no-gateway-restart` + restart separado (ex.: timer 10–15 min depois). Supervisores s6/custom/`--external-supervisor` não são pausados. (fonte: `getting-started/updating.md` § Gateway downtime…, Why the gateway restart…, Automated updates from inside the gateway)
- **Deps falharam após checkout mudar**: gateways voltam com as deps anteriores e ficam nelas até reiniciar — rodar `hermes update` e `hermes gateway restart`. (fonte: `getting-started/updating.md` § Gateway downtime…)
- **Frota com versões mistas**: update sai 0 mas registra follow-up `gateway_restart`; todo comando avisa até a frota rodar o código novo. (fonte: `getting-started/updating.md` § Update receipts and the fleet version check)
- **Backends manuais** (`hermes serve`, `hermes dashboard`) não são reiniciados pelo updater; reinicie você. (fonte: `getting-started/updating.md` § Manual backend restart reminders)
- **Migrações de config**: `hermes update` detecta opções novas e pergunta; se pulou: `hermes config check` e `hermes config migrate`. Ex.: migração v51 remove `cron.bot_chat_delivery_timeout_seconds`. (fonte: `getting-started/updating.md` § tip, Upgrading to the gateway-owned session runtime)
- **Downgrade com dados novos**: release antigo não roda em `state.db` com histórico do runtime de gateway; `sessions delete/prune` recusam. (fonte: `getting-started/updating.md` § Rolling back to an older release)
- **Builds diferentes no mesmo profile** não têm isolamento de schema; fazer backup antes de testar canary/commit builds. (fonte: `getting-started/updating.md` § Bundled desktop updates)
- **Partial clone**: não remover `remote.origin.promisor`/`partialclonefilter` (gc falha com `bad tree object`). Desktop antigo em checkout treeless pode encher disco (relato de 434 GB). (fonte: `getting-started/updating.md` § Fetch fails with `should_include_obj…`, `.git` keeps growing)
- **Desconexão SSH**: `hermes update` ignora SIGHUP; não precisa `screen`/`tmux`; Ctrl-C após código novo → exit 130 e passos pendentes completam no próximo launch. (fonte: `getting-started/updating.md` § If your terminal disconnects mid-update)
- **`hermes pm update` não atualiza o Hermes** (comando de mantenedor de pins). Não rode `hermes update` para "refrescar" uma feature branch. (fonte: `getting-started/updating.md` § Updating; `reference/package-management.md` § Refresh dependencies without changing branches)
- **Docker/Nix/APT**: `hermes update` recusa (Docker: exit 2, com `docker pull nousresearch/hermes-agent:latest`; marker `/etc/hermes/image-provenance.json`, fail-closed mesmo com checkout bind-mounted). Docker também desliga lazy installs. (fonte: `getting-started/updating.md` § Image-managed installs; `reference/package-management.md` § Lazy-install policy)
- **Termux**: `install.sh` aborta ("Termux is installed from its APT repository, not install.sh: pkg install hermes-agent"). Página avisa: **pacote Termux atualmente quebrado**; só canal `canary` publicado (URLs `stable` dão 404); só aarch64, prefixo padrão, API 24; sem systemd (gateway via `hermes gateway run`/`nohup`), Android pode matar processos em background; `sys.platform == "android"`. (fonte: `scripts/install.sh` § check_platform; `getting-started/termux.md` § aviso, Install, Gateway, Limits)
- **WSL**: usar WSL2 (WSL1 não confiável); manter tudo no filesystem Linux (`/mnt/c` 10–100× mais lento, permissões e inotify ruins); `/etc/wsl.conf` com `systemd=true` e `wsl --shutdown`; VM só vive enquanto algo a usa (Task Scheduler `wsl.exe -d Ubuntu --exec /bin/sh -c "sleep infinity"`); clock drift após sleep (`sudo hwclock -s`) quebra OAuth/HTTPS; CRLF (`core.autocrlf input`); `localhost` WSL ≠ Windows (mirrored mode ou bind `0.0.0.0` + `netsh portproxy`). (fonte: `user-guide/windows-wsl-quickstart.md` § Install WSL2, Filesystem, Networking, Running Hermes services long-term, Common pitfalls)
- **`.env` sensível**: instalador força `chmod 600 $HERMES_HOME/.env`. (fonte: `scripts/install.sh` § stage_config)

---

## 5. Diagnóstico

| Sintoma | Causa | Correção | Verificação |
|---|---|---|---|
| `Termux is installed from its APT repository…` | `install.sh` no Termux | seguir guia APT | `hermes --version` |
| `unsupported platform` / `no pinned uv build for this platform` | SO/arch fora de Linux/macOS x64/arm64 | Windows: `install.ps1` | — |
| `git is required…` / `curl is required…` / `git is installed but cannot run` | ferramenta ausente/quebrada | instalar via gerenciador | `git --version` |
| `musl host: the Node.js runtime needs the system libstdc++` | musl sem libstdc++ | `apk add libstdc++` / `xbps-install libstdc++` | rerun |
| aviso `sudo failed; if Node.js fails, install libatomic (Debian/Ubuntu: libatomic1)` | sem sudo/senha | instalar `libatomic1` e rerun | `ldconfig -p \| grep libatomic.so.1` |
| `failed to download pinned uv …` / `uv download digest mismatch …` | rede/mirror; bytes alterados | rerun; checar rede/proxy; mismatch é falha de integridade | — |
| `pinned uv staged but does not run on this host` | binário incompatível (ex. detecção libc) | não documentado | — |
| `bootstrap Python installation failed` | download do Python falhou | rerun; ver `$HERMES_HOME/logs/install.log` | — |
| `could not look up the latest stable release` | GitHub API/web/ls-remote indisponíveis | rerun ou `--channel main` | — |
| `<dir> exists and is not a Hermes git checkout` | destino ocupado | mover ou `--dir <path>` | — |
| `… is not a usable git checkout … moving it aside to …broken-<ts>` | clone interrompido/.git danificado | automático; depois apagar `.broken-*` | `hermes --version` |
| `could not stash local changes …` | mudanças não stasheáveis | commitar/mover e rerun | `git status` |
| `commit <SHA> is not on branch <BRANCH>` | `--commit` fora da branch | ajustar `--branch` | — |
| `pm install failed` | falha de deps | ver log; `hermes pm status`, `hermes pm doctor` | `hermes pm status` |
| `app products or command publication failed` | build TUI/web/desktop ou launchers | ver `install.log`; rerun | `hermes --version` |
| `hermes: command not found` após instalar | PATH não recarregado | `source ~/.bashrc` / novo terminal | `command -v hermes` |
| `This Hermes checkout's git data is damaged` | `.git` com HEAD vazio/gitdir inválido | rerun do instalador (com `--dir` se não padrão) | `hermes update --check` |
| `should_include_obj should only be called on existing objects` | git ≥2.53, packs sem `.promisor` | rerun instalador ou marcar packs à mão (loop `for p in …pack-*.pack`) | `hermes update` |
| `.git` crescendo sem parar | checkout treeless + Desktop antigo | sair do Desktop, matar `git rev-list/maintenance/commit-graph`, `rm -f "$repo"/.git/objects/pack/tmp_pack_*`, `hermes update` (ou `git fetch --refetch --filter=blob:none origin` + `git config remote.origin.partialclonefilter blob:none`) | tamanho de `.git` |
| `⚠ Pre-update snapshot FAILED` | falha do snapshot (best-effort) | checar espaço/permissões; `--backup` para full | receipt `pre_update_backup` |
| `⏳ still waiting for idle …` | trabalho em andamento no gateway | terminar/matar o trabalho listado ou `hermes update --force` | `hermes gateway status` |
| aviso "A previous `hermes update` pulled new code but did not restart running gateways" | restart devido | `hermes gateway restart` ou rerun `hermes update` | matriz de versões da frota |
| `⚠ Disabled plugin '<name>' in <home>: <reason>` | plugin incompatível | aguardar release compatível ou `hermes plugins enable <name>` / `disable` | `hermes doctor`, `plugins.disabled_by_update` |
| `another Hermes launch is finishing an interrupted 'hermes update'` | reparo concorrente | relançar em instantes | — |
| `Cannot safely repair` | módulos de lock/custody danificados | esperar update em curso terminar | — |
| `.git/hermes-update.lock is not writable` | `.git` de outra conta | corrigir dono/perms de `.git` | — |
| update recusa antes de mover (restart record não gravável) | `$HERMES_GATEWAY_LOCK_DIR`/`$XDG_STATE_HOME/hermes/gateway-locks` sem escrita com múltiplos perfis | tornar diretório gravável | rerun |
| timeout baixando wheels | link lento | `UV_CONCURRENT_DOWNLOADS=1`, depois `UV_HTTP_TIMEOUT` | rerun |
| `has no publish time` em `hermes pm lock` | mirror sem upload times | usar `https://pypi.org/simple` nesse passo | — |
| `The wheel is invalid` / `RECORD file is invalid` | cache uv corrompido | `hermes pm doctor --repair` | `hermes pm doctor` |
| deps danificadas / import faltando | geração corrompida | `hermes pm repair` + restart | `python -c "import httpx; print(httpx.__file__)"` |
| `git status --short` sujo após update | mudanças locais reaplicadas ou lockfile mexido | inspecionar antes de continuar | — |
| Docker: `hermes update` exit 2 | install image-managed | `docker pull nousresearch/hermes-agent:latest` + recriar | receipt `refused` |

Ferramentas gerais: `hermes doctor`, `hermes pm doctor`, `hermes pm status`, `hermes update --plan`, `hermes update --check`, `tail -f ~/.hermes/logs/update.log`, `~/.hermes/logs/update_receipts/latest.json`, `$HERMES_HOME/logs/install.log`, `hermes logs update`. (fonte: `scripts/install.sh` § fail/log calls; `getting-started/updating.md` §§ citadas; `reference/package-management.md` § Diagnostics, Release age and package mirrors; `developer-guide/source-update-completion.md` § After the commit point…, Damaged recovery code)

---

## 6. Segurança

- **O que o instalador baixa/executa**:
  1. O próprio `install.sh` via `curl | bash` — nenhuma verificação de checksum/assinatura do script é documentada.
  2. uv `0.13.5` de `github.com/astral-sh/uv/releases/...` (mirror `https://hermes-assets.nousresearch.com/upstream/sha256/<sha>` só em falhas de rede: códigos curl `5|6|7|18|22|28|52|55|56`), **verificado por SHA-256 fixado** (gerado de `pm/lock.json` por `scripts/gen-bootstrap-pins.py`); "no astral-latest, no curl|sh".
  3. Python via `uv python install --no-bin --no-registry`.
  4. Código via `git clone` HTTPS de `HERMES_REPO_URL`; para stable, tag obtida da API/web do GitHub ou `git ls-remote` e validada só pelo formato `vX.Y.Z` — verificação de assinatura de tag git **não documentada**.
  5. Executa `python -m pm.cli install` e `hermes_cli/source_completion.py` do checkout clonado; depois `hermes setup` e `hermes gateway install --if-missing`.
  (fonte: `scripts/install.sh` § cabeçalho, uv_bootstrap_pin, ensure_uv, latest_stable_release, bootstrap_pm, stage_products)
- **Telemetria**: o instalador grava receipt local (só tokens fechados e timestamps, nunca paths/URLs) e "never sends anything"; Hermes reporta como `hermes.install.run` somente se a coleta de métricas compartilhadas estiver ligada, senão apaga. (fonte: `scripts/install.sh` § write_install_receipt)
- **PM / ferramentas**: `pm/lock.json` tem versões, URLs por target e SHA-256; `hermes pm doctor` checa identidade, arquivos e digests realizados. Bytes de pnpm/npm via registry do usuário (pode ser `http://` na LAN) precisam bater o SHA-256 do lock; >256 MiB em http é abandonado; redirect http precisa ficar no host; demais downloads só HTTPS. Downloads retomáveis só reutilizam ranges com tamanho/validador/hash conferidos. Não há retry para hash errado ou falha de certificado. (fonte: `reference/package-management.md` § Pins…, Network retries, Release age and package mirrors)
- **iron-proxy / bws**: pins em `pm/security_packages.py` + `pm/lock.json`; para iron-proxy também arquivos de assinatura e checksums; verificação GPG condicional à presença do executável; rejeição explícita aborta. Executáveis no PATH têm precedência e ficam fora das garantias do PM. (fonte: `reference/package-management.md` § Optional security tools)
- **Dependências Python**: instaladas "hash-verified via uv.lock"; deps core com pin exato; quarentena de idade mínima de 3 dias (`exclude-newer = "3 days"`) aplicada no lock (CI e `hermes pm lock`), não na máquina do usuário; exceção permanente `certifi`. JS: `minimumReleaseAge` 20160 min (14 dias) em `pnpm-workspace.yaml`; `minimumReleaseAgeExclude` só `name@version` exato. npm recusa instalar no checkout (`engine-strict=true`); pnpm deve ser a versão fixada (preinstall). `[all]` mínimo para reduzir "blast radius". (fonte: `pyproject.toml` § dependencies comment, [tool.uv]; `reference/package-management.md` § Release age and package mirrors, Work on this source tree; `scripts/install.sh` § bootstrap_pm)
- **TLS**: PM usa `truststore` (store de certificados do SO). Ambiente: variáveis `UV_*` ambientes não redirecionam projeto/interpretador/cache. (fonte: `reference/package-management.md` § Developer workflow, Release age and package mirrors)
- **Plugins**: "PM is a dependency manager, not a sandbox for plugin code"; `security.allow_lazy_installs` não é sandbox. (fonte: `reference/package-management.md` § Lazy-install policy)
- **Sandboxing**: `environments/` e `pm-runtime/generations/` podem ficar read-only; só `installs/INSTALL_KEY/leases/` e `locks/` precisam de escrita (estável entre builds). (fonte: `reference/package-management.md` § Writable state)
- **Updates**: arquivos de startup compilados antes/depois; código de recuperação publicado em `<git dir>/hermes-update-recovery/<pre>/` com `MANIFEST` de blob ids e só executado se os hashes baterem. (fonte: `getting-started/updating.md` § What happens…; `developer-guide/source-update-completion.md` § Damaged recovery code)
- **Releases**: stable admite o SHA exato do tag object anotado e ancestralidade em `origin/main`; artefatos Docker/R2 imutáveis dos bytes testados; receipt final `vX.Y.Z` vincula ref, commit, SHA-256 do manifesto e digest Docker. Ruleset que protege `refs/tags/v*`, `rc.*` etc. **ainda não aplicado** ("honor-system"). Leitor de canais R2 valida SHA-256 de manifestos, rejeita JSON com chaves duplicadas e exige HTTPS (http só em loopback). (fonte: `developer-guide/stable-releases.md` § Order, Tag namespaces and receipts; `hermes_cli/release_channels.py` § public_base, decode_json, ChannelReader.read_bytes)
- **Termux**: APT assinado; conferir fingerprint `C572 B5FD D1A2 9CCF A9A9 12B6 840B 0848 E139 156D`; nunca desativar verificação. (fonte: `getting-started/termux.md` § Install, Troubleshooting)
- **Desktop macOS**: ZIP assinado verificado pelo Squirrel.Mac antes de parar backends. (fonte: `getting-started/updating.md` § Background update pre-staging)

---

## 7. Lacunas e contradições

1. **Canais no instalador vs. no CLI**: `install.sh` só aceita `--channel stable|main` (outro valor → exit 2), enquanto `hermes update --channel` aceita `canary` e qualquer nome R2 validado. Para seguir canary numa instalação source é preciso instalar e depois `hermes update --set-channel canary` (inferência; procedimento não documentado). (fonte: `scripts/install.sh` § case "$CHANNEL"; `hermes_cli/subcommands/update.py`)
2. **Ajuda de `--branch` no `hermes update`** diz "instead of the default (main)", mas o padrão real de um checkout oficial é o canal `stable` (tag de release). (fonte: `hermes_cli/subcommands/update.py`; `getting-started/updating.md` § Updating)
3. **`setup-hermes.sh` vs `install.sh`**: (a) store do uv: `setup-hermes.sh` usa `${HERMES_RUNTIME_DIR:-$HOME/.hermes/tools}` (ignora `HERMES_HOME`), `install.sh` usa `${HERMES_RUNTIME_DIR:-$HERMES_HOME/tools}` — por isso a doc pede exportar `HERMES_RUNTIME_DIR` junto com `HERMES_HOME`; (b) `setup-hermes.sh` cria `.env` **no checkout**, `install.sh` em `$HERMES_HOME/.env`; (c) linha de PATH sem guarda (`export PATH="$HOME/.local/bin:$PATH"`) vs linha com guarda; (d) `setup-hermes.sh` sincroniza skills (`python -m tools.skills_sync`, fallback `cp -rn`), `install.sh` delega à completion. (fonte: `setup-hermes.sh`; `scripts/install.sh` § ensure_uv, stage_config, SHELL_PATH_LINE; `reference/package-management.md` § Prepare a checkout)
4. **URL do instalador**: docs Linux/WSL usam `https://hermes-agent.nousresearch.com/install.sh`; a página Windows usa `https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.ps1` e também `https://hermes-agent.nousresearch.com/install.ps1`. Relação entre o host do site e o arquivo do repo: não documentada. (fonte: `getting-started/updating.md` § Fetch fails…; `user-guide/windows-native.md` § Quick install)
5. **Flags não listadas no `--help`**: `--skip-setup` (alias de `--non-interactive`), `--no-playwright`, aliases estilo PowerShell (`-Branch`, `-Commit`, `-Channel`, `-HermesHome`, `-Stage`, `-Manifest`, `-Json`, `-NonInteractive`, `-SkipBrowser`, `-SkipComputerUse`, `-IncludeDesktop`, `-Verbose`). Env `HERMES_INSTALL_DIR`, `HERMES_REPO_URL`, `HERMES_RUNTIME_DIR`, `HERMES_INSTALL_VERBOSE` não aparecem na ajuda. (fonte: `scripts/install.sh` § parsing)
6. **Nome do pacote browser**: help diz "undo with 'hermes pm install chromium'", mas o script passa o nome legado `--without agent-browser` (porque o PM stable que ele instala rejeitaria `chromium`). (fonte: `scripts/install.sh` § bootstrap_pm; `reference/package-management.md` § Commands)
7. **Versão do Python**: metadata `>=3.11,<3.15` vs runtime só 3.14 — explicado como ponte de update, mas é fonte frequente de confusão. (fonte: `pyproject.toml`; `getting-started/updating.md` § Python 3.14…)
8. **ripgrep/ffmpeg**: nenhum dos arquivos lidos documenta se o instalador source os provisiona nem versões mínimas (só Nix/Termux os incluem explicitamente). **Não documentado.**
9. **Usuário root / instalação system-wide / serviço systemd de sistema**: não documentado no escopo; o stage `gateway` usa `hermes gateway install --if-missing` (unit de usuário `hermes-gateway`, conforme uninstall manual com `systemctl --user`). (fonte: `scripts/install.sh` § stage_gateway; `getting-started/updating.md` § Manual Uninstall)
10. **Mover instalação**: sem procedimento documentado; efeitos de mudar o caminho (novo install id → canal salvo não se aplica; novo INSTALL_KEY → nova geração PM) só podem ser inferidos. (fonte: `hermes_cli/update_channel.py`; `reference/package-management.md` § Writable state)
11. **Termux**: a página diz "Termux is currently broken"; `install.sh` direciona para `pkg install hermes-agent` sem mencionar o canal canary nem a necessidade de configurar o repositório. (fonte: `getting-started/termux.md`; `scripts/install.sh` § check_platform)
12. **WSL distro**: a página WSL diz "the one-line installer assumes a Debian-derived `apt` system", mas `install.sh` não chama `apt` diretamente (só exige git/curl; libatomic é instalada pelo PM via `sudo -n`, gerenciador não especificado). (fonte: `user-guide/windows-wsl-quickstart.md` § Distro choice; `scripts/install.sh` § stage_prerequisites)
13. **Nix** (skim): "Tier 2 platform", best-effort, "Commits to `main` may break these packages". Nix substitui Python/Node/deps por derivations uv2nix, CLI config commands bloqueados no módulo NixOS, updates por `nix flake update hermes-agent` / `nix profile upgrade hermes-agent`, rollback `nix profile rollback`. (fonte: `getting-started/nix-setup.md` § aviso, What's different; `getting-started/updating.md` § Note for Nix users)
14. **Ruleset de tags** de release ainda não aplicado ("honor-system") — provenance de tags depende de controle de acesso ao repo. (fonte: `developer-guide/stable-releases.md` § Tag namespaces and receipts)
15. **`/update` pelo chat**: `updating.md` diz bot offline "typically 5–15 seconds", mas a mesma página descreve pausa durante git+sync de deps e espera por ociosidade (pode ser muito mais longa). (fonte: `getting-started/updating.md` § Updating from Messaging Platforms vs § Gateway downtime during an update)
16. **`learning-path.md`**: não contém nada sobre instalação/update além de apontar Installation/Quickstart e recomendar `hermes setup --portal` (Nous Portal OAuth cobre modelo + Tool Gateway). (fonte: `getting-started/learning-path.md` § First-time provider setup)

### Skims

- **Windows nativo**: `iex (irm …/install.ps1)`, sem admin, instala em `%LOCALAPPDATA%\hermes\` (checkout em `hermes-agent\`, store `tools\`, `installs\`, launchers `bin\` na User PATH). Parâmetros `-Channel stable|main`, `-Branch`, `-Commit`, `-HermesHome`, `-InstallDir`, `-NonInteractive` (`-SkipSetup` alias deprecado), `-IncludeDesktop`, `-ShowResolvedPaths`, `-Verbose`, `-Manifest`/`-ProtocolVersion`, `-Stage NAME -Json`; não aceita `-NoVenv` nem `-Tag`. Gateway como Scheduled Task. Dados WSL (`~/.hermes`) e nativos coexistem. (fonte: `user-guide/windows-native.md` § Quick install, What the source installer does, Data layout)
- **Stable releases** (dev): pipeline `Stable Release` com attempt refs `rc.<N>-vX.Y.Z`, lanes (source, Docker, Nix, PM bundle, install/update E2E, Windows, signed-package), publicação promove Docker `stable/latest`, App Installer, macOS, APT, R2 só após verde/autopublish; versão commitada sempre `0.0.0`. (fonte: `developer-guide/stable-releases.md` § Order)
- **Source update completion** (dev): separa processo de comando (lock, snapshots, pausa, git/ZIP) do "new-code owner" (PM sync, launchers, builds, manutenção, restart, verificação); após commit point nada falha o update; receipts `running`→`interrupted` se morto; `source-completion-pending` re-tentado no próximo launch. (fonte: `developer-guide/source-update-completion.md`)
