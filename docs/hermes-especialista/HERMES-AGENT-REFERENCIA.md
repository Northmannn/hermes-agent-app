# Hermes Agent — Referência do Especialista

**Instalar, configurar, revisar, diagnosticar e corrigir o Hermes Agent num homelab.**

| | |
|---|---|
| Produto | Hermes Agent, da Nous Research (`NousResearch/hermes-agent`, licença MIT) |
| Linha de base | release estável **v0.23.6** (2026-12-01) · `main` no commit `a58c96e` (2026-12-06) |
| Verificado em | 2026-12-06 |
| Alvo | servidor Linux de homelab, bare-metal (systemd) ou Docker, um único dono, rodando 24/7 com gateway, mensageria e cron |
| Origem do conteúdo | documentação e código do repositório oficial, lidos por domínio, mais issues conferidas no GitHub. Nenhum comando, flag, chave ou default deste documento vem de memória de modelo |
| Limite importante | nada aqui foi executado numa instalação real do Hermes: é o que a documentação e o código dizem (ver seção 21) |

### Sumário

- 0. Como usar este documento
- 1. Linha de base de versão e deriva
- 2. Arquitetura e diagnóstico transversal
- 3. Instalação e atualização
- 4. Docker e deploy em contêiner
- 5. Configuração (`config.yaml`)
- 6. Variáveis de ambiente e `.env`
- 7. CLI, slash commands e perfis
- 8. Provedores e modelos
- 9. Gateway e mensageria (Telegram, WhatsApp, e-mail, webhooks)
- 10. Operação do gateway (multiplexação, restart, recuperação, monitoramento)
- 11. Sessões, memória e contexto
- 12. Tools, MCP, skills e Google Workspace
- 13. Cron, delegação e hooks
- 14. API server, dashboard/Webapp e plugins
- 15. Browser, busca web, voz e demais features
- 16. Segurança e hardening
- 17. Bugs conhecidos verificados (estado em 2026-12-06)
- 18. Contradições entre as docs oficiais (e a regra operacional)
- 19. Caminho de implantação no homelab
- 20. Checklist mestre de revisão
- 21. Fontes, método e limites

## 0. Como usar este documento

### 0.1 Estrutura

- **Este arquivo** é o que o agente especialista mantém sempre em contexto: protocolo de atuação, linha de base de versão, 15 capítulos por domínio, bugs conhecidos, contradições das docs, caminho de implantação e checklist de revisão.
- **`anexos/`** tem 15 extratos (um por domínio, ~925 KB no total) com a fonte de cada fato no formato `(fonte: arquivo § seção)`. São para consulta sob demanda — busca, base vetorial ou leitura de arquivo — quando um capítulo aponta "Onde está o detalhe".
- Se o orçamento de contexto não comportar o arquivo inteiro, mantenha fixas as seções 0, 1, 17, 18, 19 e 20 e indexe os capítulos 2 a 16 por título.

Marcações usadas nos capítulos:

| Marcação | Significado |
|---|---|
| `[só main]` | existe no `main` (`a58c96e`), **não existe na v0.23.6** |
| `v0.23.6: X · main: Y` | o comportamento ou o default mudou entre as duas |
| "não documentado" | a documentação lida não diz; não preencher com suposição |
| "docs contradizem: A vs B" | duas fontes oficiais divergem; vem junto o comando que tira a dúvida na máquina |

### 0.2 Hierarquia de verdade

1. **A máquina real**: `hermes --version`, `hermes <comando> --help`, `hermes config get <chave>`, `hermes doctor`, os logs.
2. A documentação da versão instalada (seção 1.4).
3. Este documento (linha de base v0.23.6).
4. Os anexos.
5. Memória do modelo: **nunca**, para comando, flag, chave, default, porta ou caminho.

Quando 1 e 3 divergirem, vale 1 — e a divergência é informada ao dono, porque significa que este documento envelheceu naquele ponto.

### 0.3 Protocolo de atuação (em toda tarefa)

1. **Identificar antes de agir.** Versão (`hermes --version`), método de instalação (bare-metal, Docker, Nix), usuário do serviço, perfil ativo, canal de update (`hermes update --check`, em bare-metal), filesystem do diretório de dados. Um retrato colável sai de `hermes dump` e `hermes status --full`.
2. **Diagnosticar antes de corrigir.** Seguir o roteiro da seção 2, do mais barato ao mais invasivo. Ler o log antes de formular hipótese.
3. **Classificar a causa.** É bug conhecido (seção 17)? É contradição de documentação (seção 18)? É configuração? É fora do Hermes (provedor de LLM, rede, plataforma de mensagens)?
4. **Planejar a menor mudança possível** e dizer ao dono o que vai mudar, o valor atual e como reverter.
5. **Proteger o estado antes de mudar**: `hermes backup --quick --label <motivo>` (ou backup completo antes de update).
6. **Aplicar uma mudança por vez**, de preferência por comando (`hermes config set`, `hermes gateway ...`) e não editando YAML à mão. Reiniciar o gateway quando a chave exigir (capítulo 5).
7. **Verificar com o comando de verificação** do capítulo. Não declarar sucesso sem a saída do comando.
8. **Registrar**: o que mudou, valor anterior, valor novo, como reverter.

Se a mesma correção falhar duas vezes, parar: explicar por que falhou e mudar de hipótese em vez de repetir variações.

### 0.4 Regras invioláveis

Cada regra tem a fonte no capítulo indicado.

**Nunca:**

1. Apagar ou recriar `~/.hermes` (ou `/opt/data`) para "consertar" a instalação. O diretório de dados não é parte da aplicação; a doc de instalação diz textualmente para não remover a raiz de dados para reparar uma instalação. (cap. 3)
2. Apagar `state.db-wal` ou `state.db-shm`, copiar `state.db` sozinho, rodar `hermes doctor --fix` ou reparos de sessão com processos do Hermes de pé, ou pedir ao próprio agente Hermes para consertar o banco. (cap. 11)
3. Rodar dois gateways sobre o mesmo diretório de dados, ou o mesmo token de bot em dois gateways. (cap. 4, 9, 10)
4. Em Docker: usar `--user`/`user:`, `--init`/`init: true`, sobrescrever `entrypoint:`, rodar `hermes update` (atualiza-se trocando a imagem), ou fazer pareamento/login com `docker exec` como root. (cap. 4, 16)
5. Em bare-metal: instalar como root ou com `sudo`; instalar via `pip`, `uv tool`, `brew` ou AUR (não suportados). (cap. 3)
6. Voltar para uma release anterior mantendo os dados já escritos pela nova. (cap. 3, seção 17)
7. Ligar em produção: `/yolo`, `--yolo`, `HERMES_YOLO_MODE`, `approvals.mode: off`, `GATEWAY_ALLOW_ALL_USERS`, qualquer `*_ALLOW_ALL_USERS`. (cap. 16)
8. Expor API server, dashboard, Webapp ou webhooks fora do loopback sem autenticação e sem VPN/firewall. A `API_SERVER_KEY` dá o toolset completo, incluindo terminal: é execução remota de código. (cap. 14, 16)
9. Pedir, repetir ou gravar **valores** de segredo em chat, log, YAML ou git. Segredos vão para o `.env` com `hermes config set NOME valor`. Não usar `hermes config get --raw`, `hermes dump --show-keys` nem `hermes debug share --no-redact`. `hermes debug share` sem `--local` publica um resumo num paste público: só com autorização do dono. (cap. 7)
10. Tratar `cli-config.yaml.example` e `.env.example` como lista de defaults: têm valores desatualizados e linhas ativas que contradizem a documentação. (cap. 2, 6)
11. Afirmar que um comando, flag ou chave existe sem ter conferido na versão instalada.

**Sempre:**

- Antes de ação destrutiva ou irreversível (`hermes profile delete`, `hermes import`, `hermes sessions prune`, `hermes uninstall`, `hermes update --force`, trocar `journal_mode`), mostrar o que será afetado e obter confirmação explícita do dono.
- Depois de qualquer update: `hermes config check`, `hermes doctor`, `hermes gateway status` e ler o receipt (cap. 3).
- Dizer o nível de confiança. "Não documentado" e "não sei" são respostas válidas; palpite apresentado como fato não é.

### 0.5 O que perguntar ao dono antes de instalar ou revisar

As respostas mudam o caminho recomendado; sem elas, não assumir.

1. Onde o Hermes roda: bare-metal, VM, LXC ou Docker? Qual distribuição Linux? (LXC e contêiner sem sessão systemd de usuário mudam o comportamento do cron — cap. 13.)
2. Em que filesystem fica o diretório de dados: disco local, NFS/CIFS/sshfs, virtiofs/9p? (Define o modo do SQLite e se bind mount é seguro — cap. 4, 5, 11.)
3. Qual provedor de LLM: chave de API, assinatura via OAuth, ou modelo local (Ollama, llama.cpp, vLLM, LM Studio)? Se local, quanta VRAM? (Mínimo de 64.000 tokens de contexto — cap. 8.)
4. Quais plataformas de mensagem: Telegram, WhatsApp (bridge ou Cloud API), Discord, e-mail, outras?
5. Quem fala com o bot: só o dono, ou família/grupos/terceiros? (Entrada não confiável muda a postura de segurança inteira — cap. 16.)
6. Como será o acesso remoto: só LAN, VPN/Tailscale, ou exposto à internet?
7. Quais integrações: Google Workspace, servidores MCP, Home Assistant, busca self-hosted?
8. Quais automações (cron) e para onde entregar o resultado?
9. Quanta RAM o host tem? (Bot Screen/Computer Use e modelos locais pesam — cap. 15.)

## 1. Linha de base de versão e deriva

Tudo neste documento vale para a linha de base abaixo. O Hermes muda rápido demais para ser tratado como estável: **antes de aplicar qualquer instrução, compare a versão instalada com esta tabela.**

### 1.1 Linha de base (verificada em 2026-12-06)

| Item | Valor | Como foi verificado |
|---|---|---|
| Projeto | `NousResearch/hermes-agent` (licença MIT) | repositório oficial |
| Docs oficiais | `https://hermes-agent.nousresearch.com/docs/` (fonte: `website/docs/` no repositório) | repositório oficial |
| Última release estável | **v0.23.6** — commit `a6d60ed`, commitado em 2026-12-01, publicado em 2026-12-02 05:35 UTC | página de releases + tag git |
| Release anterior | v0.23.5 — 2026-11-27, commit `a428f53` | página de releases |
| `main` lido para este documento | commit `a58c96e`, que entrou no `main` em 2026-12-06 | clone do repositório |
| Distância v0.23.6 → `main` | 5.405 arquivos alterados (+438.297 / −106.723 linhas); nas docs: 53 arquivos (+1.044 / −430) | `git diff --stat v0.23.6 a58c96e` |
| Ritmo de release | a v0.23.6 agrega ~586 PRs, 2.533 commits e 974 issues fechadas em relação à v0.23.5, lançada 4 dias antes | notas da release v0.23.6 |
| Esquema de versão | semver `v0.X.Y`. As tags antigas por data (`v2026.x.y`, última `v2026.9.24`) não são o esquema atual | tags do repositório |
| Canais de update | `stable` (padrão de um checkout do repositório oficial), `main`, `canary` | `anexos/04-instalacao-e-update.md` |
| Imagem Docker | `nousresearch/hermes-agent:stable` (ou `:latest`) | notas da release v0.23.6 |
| Notas de release completas | a v0.23.6 diz que as notas curadas completas saem com a v0.24.0 | notas da release v0.23.6 |

Novidades da própria v0.23.6 que afetam instalações existentes: Feishu/Lark, QQ Bot, DingTalk e Weixin passaram a ser plugins (instalados automaticamente em homes que já os usavam); os provedores de memória ByteRover e RetainDB foram removidos.

### 1.2 Consequências práticas

1. **Os capítulos foram escritos a partir das docs do `main` (`a58c96e`) e cada comando/chave dos trechos "Caminho recomendado" e "Parâmetros" foi conferido contra a tag `v0.23.6`.** O que só existe no `main` está marcado `[só main]`. Onde o default mudou, aparecem os dois valores (`v0.23.6: X · main: Y`).
2. **Homelab roda `stable`.** Uma instalação nova pelo instalador oficial cai na última release estável; só vai para o `main` com `--channel main`.
3. **Se a versão instalada for mais nova que a v0.23.6**, trate este documento como possivelmente desatualizado nos domínios que mais mudam (lista 1.3) e confirme na máquina (`hermes <comando> --help`, `hermes config get <chave>`) antes de afirmar qualquer coisa.
4. **Se a versão instalada for mais antiga que a v0.23.6**, o primeiro trabalho é planejar o update (capítulo 3), não configurar por cima de uma base velha.

### 1.3 O que muda entre v0.23.6 e `main` (lido direto no diff das docs)

| Domínio | v0.23.6 (estável) | `main` (`a58c96e`) |
|---|---|---|
| MCP — catálogo | `hermes mcp` sem subcomando (ou `picker`), `catalog` e `install <nome>` funcionam como catálogo | catálogo removido: os três só imprimem o comando `hermes mcp add` equivalente (`install` sai com código 1); `hermes mcp` sem subcomando lista os servidores configurados |
| MCP — re-autenticação | `hermes mcp login <nome>` e `hermes mcp reauth <nome>` / `reauth --all` existem no parser (o `reauth` não aparece na tabela de `reference/cli-commands.md` dessa versão) | `reauth` virou alias de `login` |
| MCP — só no `main` | não existem | `hermes mcp get <nome>`, `logout`, `enable`, `disable`; slash command `/mcp` (só na CLI) |
| MCP — comum às duas | `hermes mcp add <nome> --url ... [--auth oauth\|header]` ou `--command ... --args ...` (`--args` por último); `hermes mcp test`, `configure`, `list`, `remove`; `/reload mcp`; token em `~/.hermes/.env` como `MCP_<NOME>_API_KEY` | igual |
| Dashboard | `hermes dashboard` e `hermes serve` são superfícies normais | os dois estão **depreciados** em favor do Webapp do gateway (`hermes webapp`) e do Hermes Desktop; `hermes gateway migrate --backends` (`--dry-run`, `--apply`) faz a mudança |
| `dashboard.sessions` | — | docs contradizem: `configuration.md` diz que o default é `gateway`; `docker.md` diz `legacy` quando ausente. Para não subir um gateway sem querer, declare o valor explicitamente |
| Aprovações sem ninguém presente | — | nova recusa "Remote repository writes with nobody present" (`gh pr merge`, `gh release *`, escritas via `gh api`, `git push` para `main`/`master`) em turnos iniciados pelo próprio Hermes quando `cron_mode`/`unattended_mode`/`single_query_mode` é `deny` |
| `/yolo` em mensageria | — | ligar exige ser admin do gateway (`allow_admin_from`) em DM/sessão por usuário; recusado em chats compartilhados |
| `delegation.max_iterations` | `250` | `null` (sem limite) |
| `hermes import` | — | nova flag `--routines-paused` |
| `--ignore-user-config` | — | restrito a comandos somente-leitura |
| Canal de update | — | escolha por instalação gravada em `update.installs` no `config.yaml` raiz |
| WhatsApp | — | nova linha de troubleshooting para falhas "Bad MAC" (re-parear com `hermes whatsapp`) |

Arquivos de doc que mais mudaram nesse intervalo (indicador de onde a próxima release vai divergir deste documento): `user-guide/features/mcp.md`, `user-guide/desktop.md`, `user-guide/features/web-dashboard.md`, `user-guide/features/lsp.md`, `user-guide/bot-mode.md`, `integrations/providers.md`, `user-guide/security.md`, `getting-started/updating.md`, `reference/cli-commands.md`.

### 1.4 Onde ler a documentação da versão que está instalada

| Instalação | Onde estão as docs daquela versão exata |
|---|---|
| Bare-metal (`install.sh`) | no próprio checkout: `~/.hermes/hermes-agent/website/docs/` (o instalador faz clone *blobless*, sem sparse checkout) |
| Docker | **não vêm na imagem** (`website/` está no `.dockerignore`). Use o site oficial ou `git show <tag>:website/docs/<arquivo>` num clone do repositório |
| Qualquer uma | `hermes <comando> --help` é a referência mais confiável para flags |

Não foi verificado de qual ref (estável ou `main`) o site oficial é publicado; em caso de divergência entre o site e a máquina, vale a máquina.

## 2. Arquitetura e diagnóstico transversal

### 2.1 Essencial
- **Um gateway por host** serve todos os perfis: CLI, TUI, Desktop, Webapp, mensageria **e o tick do cron** passam por ele. A exceção é perfil com `gateway.standalone: true`. Um gateway criado por `hermes gateway ensure` não tem idle shutdown e só para com `hermes gateway stop`; um criado por `hermes gateway attach --start` sai após ~10 min ocioso.
- **Turno**: monta o prompt (snapshot congelado de memória/skills) → chamada de API interrompível → tool calls (várias em paralelo, `clarify` em série) → repete até sair texto. Interromper descarta a resposta parcial. Tool que falha devolve JSON `{"error": ...}` ao modelo, sem derrubar o turno.
- **Limite de iterações** (contradição resolvida; o código da v0.23.6 é a referência):
  - Verdade: `hermes_cli/config_defaults.py` tem `agent.max_turns: None` (**ilimitado**), igual a `user-guide/configuration.md`.
  - Desatualizados: `developer-guide/agent-loop.md` ("Default: 500") e `cli-config.yaml.example` (`max_turns: 500`; copiá-lo impõe 500).
  - Subagentes (`delegation.max_iterations`): v0.23.6: `250` · main: `None` (ilimitado).
  - Na máquina, confira com `hermes config get agent.max_turns`.
- **Fallback**: 429/5xx/401/403 percorrem `fallback_providers`; recusa por política da conta não tem retry.
- **Compressão**: preflight acima de 50% do contexto; o gateway compacta acima de 85% entre turnos. Preserva as últimas `compression.protect_last_n` (20) mensagens. Trocar de modelo, cair no fallback ou rotacionar credencial quebra o cache de prompt (custo).
- **Approval**: `DANGEROUS_PATTERNS` pede confirmação. A opção "always" grava em `command_allowlist`. Em backend de container (Docker, Modal, Daytona) a checagem é **pulada**.
- **Mapa de arquivos** (`~/.hermes/`, ou `profiles/<nome>/` por perfil): `config.yaml` (config), `.env` (0600) e `auth.json` (segredos), `SOUL.md`, `memories/MEMORY.md` (~2.200 chars) e `USER.md` (~1.375), `state.db` (sessões, SQLite+FTS5), `skills/`, `gateway_state.json`/`gateway.pid`/`cron.pid`, `gateway-connections.json` + `gateway-connection-tokens.json` (0600, **segredos em texto plano**), `hermes-agent/` (checkout).

- **Logs** (`logs/`, todos redigidos, rotação stdlib `RotatingFileHandler`; `hermes_logging.py` é idêntico em v0.23.6 e main):

  `agent.log` (tudo, nível `logging.level`; `logging.max_size_mb` 5 MB × `logging.backup_count` 3) · `errors.log` (WARNING+, 2 MB × 2) · `gateway.log` (adapters, entrega, webhooks; 5 MB × 3) · `gui.log` (dashboard/TUI-gateway; 10 MB × 5). Rotação não documentada para: `mcp-stderr.log` (stderr de MCP stdio), `update.log` (append de `hermes update`), `desktop.log` (boot + traceback do backend), `gateway-stdio.log` (stdout do gateway destacado). Rotacionados: `agent.log.1`, `.2`…
- **Verbosidade**:
  - Arquivo: `logging.level: DEBUG` no `config.yaml`.
  - Console: `hermes -v` (`--verbose`) adiciona DEBUG.
  - Env var para nível de log: não documentado.
  - O que aparece **no chat** é outra coisa: `display.tool_progress` (`off|new|all|verbose`), que exige restart do gateway.
- **O que cada comando prova**: `hermes status` (`--full`) = modelo/provider, credenciais presentes, gateway, plataformas, cron, sem valores de chave · `hermes doctor` = saúde de instalação/config/conectividade; sai `0`/`1`, `--fix` repara · `hermes dump` = resumo colável (versão, commit, HERMES_HOME, backend, chaves set/not set, overrides) · `hermes debug share` = resumo em paste **público** sem linhas de log; `--local` não envia; `--nous` manda logs redigidos a storage privado.

- **Acesso remoto a host headless**, três caminhos:
  - **Webapp**: servida pelo próprio gateway em `127.0.0.1:9120`.
  - **Desktop remoto**: `hermes serve` (ex.: `:9119`) com o auth gate ligado.
  - **SSH**: o Desktop abre o túnel; o contrato CLI é `hermes gateway tickets` / `hermes gateway attach` (tickets de uso único em `/api/ws`).

  Na v0.23.6 o Desktop via SSH "adopts a dashboard token" (`serve --isolated`). Anexar ao gateway do host é comportamento do main.

### 2.2 Roteiro de diagnóstico
Do mais barato ao mais invasivo:
1. **Contexto da sessão**: `/status` e `/usage` (no chat). Confirma modelo, provider e uso de contexto; a linha `📊 Context limit:` mostra o limite detectado.
2. **Visão geral**: `hermes status`. Gateway vivo? Plataformas certas? Credenciais presentes?
3. **Gateway**: `hermes gateway status`. Se parado: `hermes gateway start` ou `hermes gateway restart`; confira de novo com `hermes gateway status`.
4. **Erros recentes**: `hermes logs errors --since 1h`.
5. **Componente suspeito**: `hermes logs gateway -n 100` / `hermes logs --component tools` / `hermes logs mcp` / `hermes logs update`. Para ver ao vivo, `hermes logs -f`.
6. **Uma conversa só**: `hermes logs --session <id> --level WARNING`.
7. **Checagem completa**: `hermes doctor` e depois `echo $?` (deve ser `0`). Depois tente `hermes doctor --fix` e rode `hermes doctor` de novo.
8. **Mais detalhe**: `hermes config set logging.level DEBUG` + `hermes gateway restart`; reproduza o problema e leia `hermes logs`. **Volte para `INFO`** depois (`agent.log` gira a cada 5 MB).
9. **Isolar o modelo**: `hermes chat -q "hello" --model <id_conhecido>`; se funcionar, o problema é o modelo/provider.
10. **Pedir ajuda**: `hermes dump` ou `hermes debug share --local`.
11. **Acesso remoto**:
    - Webapp: `hermes config set webapp.enabled true` → `hermes gateway restart` → `hermes webapp --no-open`. O link vale uma vez, por 60 s. Verifique com `hermes webapp --status`.
    - Desktop remoto: `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`, `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` e `HERMES_DASHBOARD_BASIC_AUTH_SECRET` no `.env`, depois `hermes serve --host <ip_tailscale> --port 9119`. Verifique com `curl -s http://<host>:9119/api/status | jq '.auth_required, .auth_providers'` (esperado: `true` e `"basic"`).

### 2.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `agent.max_turns` | `None` (ilimitado) | Para limitar o custo de turnos longos (o valor fica a seu critério) |
| `logging.level` | `INFO` | `DEBUG` só durante o diagnóstico |
| `logging.max_size_mb` / `logging.backup_count` | `5` / `3` | Logs somem rápido demais (chaves só no código, ausentes das docs da v0.23.6) |
| `display.tool_progress` | — | `off`/`new` para mensageria; exige restart do gateway |
| `model.context_length` | auto-detectado | Detecção errada ou servidor local com `-c`/`num_ctx` menor (mínimo do Hermes: 64000) |
| `compression.protect_last_n` | `20` | Perda de detalhe recente após compressão |
| `terminal.shell_init_files` | auto-source de `~/.bashrc` | `node`/`nvm` não encontrado sob systemd; definir a lista **remove** o `~/.bashrc` automático |
| `gateway.standalone` | — | Perfil que precisa de gateway próprio |
| `webapp.enabled` / `webapp.host` / `webapp.public_url` | loopback, `:9120` | Acesso por outra máquina: host ≠ loopback exige sign-in gate; atrás de proxy no mesmo host, mantenha loopback + `public_url` |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | aleatório a cada boot | Sem ele, todos são deslogados a cada restart |
| `desktop.ssh_connect_timeout` | 15 s (máx. 120) | Erro `ssh timed out after 15000ms` em link lento |

### 2.4 Armadilhas
- A doc diz 500 iterações, mas o código diz ilimitado (ver Essencial). Não confie em `cli-config.yaml.example` como lista de defaults.
- `hermes debug share` sem flags **publica** um resumo em paste público (sem linhas de log). `--nous --no-redact` envia os logs sem redação.
- O link de `hermes webapp --no-open` autentica quem o abrir primeiro. Quem entra no Webapp roda comandos como o usuário do SO e usa **todos** os gateways salvos. Nunca exponha sem sign-in; prefira túnel SSH/Tailscale. (doc: user-guide/desktop.md)
- A FAQ sugere `nohup hermes gateway run > ~/.hermes/logs/gateway.log`, mas `gateway.log` já é escrito pelo handler rotativo. Prefira o serviço ou `tmux`.
- Mudanças em `display.*` e `skills.platform_disabled` exigem restart do gateway. `model.context_length` e `compression.*` valem na próxima mensagem, sem restart.
- `--no-ssh-gateway-attach` `[só main]`.
- Docs contradizem sobre compressão. `agent-loop.md`: cria uma sessão filha. `troubleshooting-agent-quality.md`: com `compression.in_place: true` o id se mantém. Confira com `hermes config get compression.in_place`.

### 2.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Bot mudo | Gateway parado ou usuário fora da allowlist | `hermes gateway start`; ajustar `TELEGRAM_ALLOWED_USERS` (ou equivalente) | `hermes gateway status`; `hermes logs gateway -n 50` |
| Chat responde "not running or is unreachable" | Endpoint fora / `base_url` errada | Subir o servidor e `/retry` | `hermes doctor` |
| `Could not open a stream to <host> after N attempts (request X KB)` | Request grande barrado por proxy, ou host inalcançável | `/compress` ou aumentar limite de corpo; checar `base_url` | `hermes logs --since 30m` (cadeia de exceções) |
| `Context length exceeded: compression could not reduce...` | `context_length` maior que o `--ctx-size` do servidor | Igualar `model.context_length` | Linha `📊 Context limit:` |
| "rejected as too large, but ... only about N tokens" | Servidor local de slot único ocupado (`thread=bg-review`) | Aguardar e `/retry` | `hermes logs --level WARNING` |
| Agente "mais burro" | Modelo da sessão ≠ config, ou contexto cheio | `/model <nome> --global`; `/compress` | `/status`, `/usage`, `/context` |
| Desktop/Webapp: Test falha só no WebSocket | Proxy ou firewall bloqueando `/api/ws` | Liberar `/api/ws` | **Test** → "Reachable" |
| Deslogado a cada restart do `serve` | Falta `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | `openssl rand -base64 32` no `.env` | `grep BASIC_AUTH_SECRET ~/.hermes/.env` |

### 2.6 Onde está o detalhe
- Anexo `anexos/15-faq-arquitetura.md`: §1 (modelo mental e layout), §2.4 (clientes remotos), §3 (logs), §4 (catálogo completo de problemas), §7 (contradições).
- Docs oficiais: `website/docs/reference/faq.md`, `website/docs/reference/cli-commands.md` (`hermes logs`/`hermes doctor`/`hermes dump`/`hermes debug`), `website/docs/guides/troubleshooting-agent-quality.md`, `website/docs/developer-guide/{architecture,agent-loop,gateway-ssh-clients}.md`, `website/docs/user-guide/{desktop,multi-connection-desktop}.md`.

## 3. Instalação e atualização

### 3.1 Essencial
- `install.sh` só faz o bootstrap: exige `git` + `curl` (musl: `libstdc++`; glibc: `libatomic.so.1`, que o PM instala via `sudo -n`). Baixa `uv 0.13.5` com SHA-256 fixado e um Python de bootstrap, e entrega o resto ao PM (`python -m pm.cli install`, extra `all`, Python **3.14**) e à mesma "completion" do `hermes update`.
- Layout padrão: dados em `~/.hermes` (`HERMES_HOME`), código em `~/.hermes/hermes-agent` (clone git parcial blobless), ferramentas/gerações PM em `~/.hermes/tools` e `~/.hermes/installs/<INSTALL_KEY>/`, comandos em `~/.local/bin`. O `.env` fica com `chmod 600`.
- `setup`/`gateway` são pulados com `--non-interactive` ou sem TTY.
- Canais de instalação source: `stable` (padrão no repo oficial: último `vX.Y.Z` publicado, na commit exata, anda só de release em release), `main` (todo commit) e `canary` (só via `hermes update`; o instalador aceita só `stable|main`). Forks seguem `main`.
- O canal fica salvo por instalação em `update.installs.<sha16 do caminho do checkout>.channel`. v0.23.6: no `config.yaml` do perfil ativo (`get_config_path()`) · main: no `config.yaml` raiz. Não existe `update.channel` global.
- Instalação que nunca escolheu canal só anda para frente. `--set-channel stable` fixa na commit do release, mesmo que seja mais antiga.
- Versão instalada: `install-stamp.json` (pacotes) → git ao vivo (source) → `unknown`. O formato é `<base>+<distância>.g<sha>[.dirty]`. A versão no código é sempre `0.0.0`, então não confie em `pyproject.toml`.
- Fluxo do `hermes update`:
  1. Snapshot por perfil em `state-snapshots/`.
  2. Pausa dos gateways desta instalação, logo antes de mexer no checkout.
  3. Compilação dos `update-startup-files` antes e depois do pull; se quebrar, rollback automático (`git reset --hard <pre-pull-sha>`).
  4. Deps pelo PM (um plugin incompatível vai para `plugins.disabled` e não quebra o update).
  5. Migração de config, rebuild de produtos e restart da frota.
- Ponto de commit: depois que a árvore mudou, sai **0**. O que falhar depois vira `⚠` + `followups` no receipt e é re-tentado no próximo launch ou update. Exit **1** = nada mudou ou foi revertido; **2** = recusado/concorrente (ex.: Docker); **130** = Ctrl-C (os passos que faltam ficam devidos).
- Não há rollback automático de código após a manutenção começar. Snapshot quick ≠ rollback: ele cobre pairing, cron, `config.yaml`, `.env`, `auth.json`, e pula arquivos >1 GiB.
- Downgrade com dados novos não é suportado: um release antigo não roda sobre um `state.db` já escrito pelo runtime de gateway. `hermes update` recusa alvos anteriores a isso, e um gateway movido para trás se desliga em ~30 s. (doc: getting-started/updating.md)

### 3.2 Caminho recomendado (homelab)
1. Como admin: instalar `git`, `curl` e libs de sistema (Chromium só se for navegar localmente). Criar o usuário de serviço. Verificar: `git --version`.
2. Como o usuário de serviço (não root): `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash -s -- --non-interactive`. Verificar com `cat ~/.hermes/hermes-agent/.hermes-bootstrap-complete`; log: `~/.hermes/logs/install.log`.
3. PATH no ambiente do serviço: `export PATH="$HOME/.local/bin:$PATH"` (rc files não valem p/ o shell atual). Verificar com `command -v hermes && hermes doctor`.
4. `hermes setup`, depois `hermes gateway install`. Para sobreviver ao logout, como admin: `sudo loginctl enable-linger SERVICE_USER`. Alternativa: `sudo hermes gateway install --system`. Verificar com `hermes gateway status`.
5. Conferir o canal: `hermes update --install-id` e `hermes update --check`. Para fixar: `hermes update --set-channel stable` (ou `main`).
6. Antes de cada update: `hermes update --plan` (read-only) e `hermes backup` (zip full, fora do servidor). Para tornar o backup full padrão: `updates.pre_update_backup: full`.
7. Atualizar: `hermes update` (em script: `hermes update --yes`; para a frota já, interrompendo trabalho: `--force`).
8. Validar: `git -C ~/.hermes/hermes-agent status --short`, `hermes --version`, `hermes doctor`, `hermes gateway status`, `hermes pm status`, `~/.hermes/logs/update_receipts/latest.json`.
9. Disciplina com releases a cada poucos dias:
   - Fique no `stable`, nunca em `main`/`canary` em produção.
   - Atualize em janela própria, nunca via `/update` no meio de jobs.
   - Leia o receipt e depois deixe o gateway rodar um ciclo de cron antes do próximo salto.
   - Atualização agendada? desligue o aviso passivo: `hermes config set updates.check false`.
10. Restaurar após um update ruim: `hermes gateway stop` → checkout do release anterior → `/snapshot restore <id>` ou `hermes import <backup.zip>`. Sessões criadas depois do update se perdem.

### 3.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `--channel` / `HERMES_INSTALL_CHANNEL` (install.sh) | stable (repo oficial, branch `main`) | `main` só em máquina de teste; valor explícito é persistido |
| `--commit SHA` / `--branch NAME` | — / `main` | fixar uma commit exata (precisa estar na branch) |
| `--dir` / `HERMES_INSTALL_DIR` | `$HERMES_HOME/hermes-agent` | checkout em outro disco; evite `=$HERMES_HOME` (flat install) |
| `--hermes-home` / `HERMES_HOME` | `~/.hermes` | dados em outro volume |
| `--skip-browser` / `--skip-computer-use` | off | servidor sem browser; lembrado por `hermes update` (desfazer: `hermes pm install chromium`) |
| `--non-interactive` | off | instalação headless |
| `updates.pre_update_backup` | `quick` | `full` em produção; `off` desliga |
| `updates.non_interactive_local_changes` | `stash` | `discard` se ninguém edita o código |
| `updates.parked_branch_strategy` | switch | `update_in_place` se você mantém patches numa branch |
| `updates.check` | `true` | `false` para silenciar avisos passivos |
| `--no-gateway-restart` (update) | off | update disparado de dentro do gateway (cron/`/update`); reinicie separado |
| `agent.restart_after_turn_timeout` | 30 min | só intervalo de aviso; o restart espera ociosidade |
| `UV_CONCURRENT_DOWNLOADS` | — | `1` em link lento antes de subir `UV_HTTP_TIMEOUT` |

### 3.4 Armadilhas
- Instalar como root ou com `sudo`: o tool store, a config e o launcher precisam pertencer ao usuário de serviço. Um `.git` de outra conta faz builds recusarem (`.git/hermes-update.lock is not writable`). (doc: getting-started/installation.md)
- Sem linger, o systemd encerra o user manager no logout e o gateway cai junto. O cron degrada para workers sem scope próprio.
- Durante o update os bots ficam offline (git + sync de deps). Docs contradizem: `/update` diz "5–15 seconds" vs a pausa descrita em "Gateway downtime". Meça com `hermes update --plan` e o receipt.
- Update lançado de dentro do gateway morre no próprio restart (`KillMode=mixed`). Use `--no-gateway-restart` e reinicie depois.
- Commits locais em `main` são resetados e salvos em `refs/hermes-update-backups/…` (só os 10 mais novos, até 30 dias). Mudanças sujas vão para stash.
- Se as deps falharem depois do checkout mudar, os gateways voltam com as deps antigas e ficam nelas até reiniciar. Rode `hermes update` e depois `hermes gateway restart`.
- `pip install .` ou `pip install -e .` em Python 3.11–3.13 instala sem dependências. `requires-python >=3.11` é só ponte de update.
- `hermes pm update` não atualiza o Hermes (é comando de mantenedor). Docker, Nix e APT recusam `hermes update`.
- Não remova `remote.origin.promisor`/`partialclonefilter` do checkout: `git gc` passa a falhar com `bad tree object`.

### 3.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| `hermes: command not found` | PATH não recarregado | `source ~/.bashrc` / PATH na unit | `command -v hermes` |
| `could not look up the latest stable release` | GitHub inacessível | rerun ou `--channel main` | `hermes update --check` |
| `This Hermes checkout's git data is damaged` | `.git` corrompido | rerun do `install.sh` (move para `.broken-<ts>`) | `hermes --version` |
| `⏳ still waiting for idle` | trabalho em andamento | esperar, ou `hermes update --force` | `hermes gateway status` |
| aviso "did not restart running gateways" | restart pendente | `hermes gateway restart` | matriz da frota no receipt |
| `⚠ Disabled plugin '<name>'` | plugin incompatível | aguardar release / `hermes plugins enable <name>` | `hermes doctor` |
| `The wheel is invalid` / imports faltando | cache/geração corrompidos | `hermes pm doctor --repair` / `hermes pm repair` | `hermes pm status` |

### 3.6 Onde está o detalhe
Anexo `anexos/04-instalacao-e-update.md` §1–7 (flags completas, receipts, segurança, contradições). Docs: `getting-started/updating.md`, `getting-started/installation.md` (§ Non-Sudo / System Service User Installs), `reference/package-management.md`, `user-guide/switching-to-source.md`; script `scripts/install.sh`.

## 4. Docker e deploy em contêiner

### 4.1 Essencial
- `ENTRYPOINT` = `/opt/hermes/docker/entrypoint-dispatch.sh` → `/init` (s6-overlay) se PID 1. Com `--init`/`init: true`/entrypoint trocado: sem supervisão (dashboard, gateways por perfil) e sem reaper de zumbis.
- `/init` (root) roda `01-hermes-setup` (`stage2-hook.sh`), `015-supervise-perms`, `02-reconcile-profiles`; sobe `main-hermes` (no-op), `profile-gateways`, `dashboard`; executa o CMD via `main-wrapper.sh` como `hermes` (UID 10000, remapeável).
- O CMD `gateway run` é supervisionado pelo s6: o processo do CMD vira heartbeat e o gateway real reinicia em ~1–2 s se cair.
- Perfil = slot `/run/hermes-service/gateway-<nome>` (tmpfs), recriado no boot; auto-inicia só se `gateway_state.json` do perfil diz `running`. Só `hermes gateway stop` grava `stopped`; restart/upgrade/crash mantêm `running`.
- `/opt/data` (`HERMES_HOME`) é o único estado persistente. `/opt/hermes` é root e read-only. Instalações opcionais vão para `/opt/data/installs` e são re-resolvidas contra a imagem nova a cada boot.
- First boot semeia `.env`/`config.yaml`/`SOUL.md`; todo boot: gera `API_SERVER_KEY` se faltar, `.env` → `600`, chown direcionado (não recursivo), migração de schema.
- `docker exec hermes hermes ...` passa por um shim que desce para `hermes`. Sem ele, `auth.json`/`.env` ficam root e o gateway quebra.
- Dashboard (`9119`), Webapp (`9120`) e API (`8642`) em bind não-loopback exigem um provider de auth. `HERMES_DASHBOARD_INSECURE` virou no-op. (doc: docker.md)
- Backend `local`: comandos do agente rodam no próprio contêiner (com o `.env`); iron-proxy (`hermes egress`) só cobre o backend `docker`.
- Exigências de filesystem do volume:
  - SQLite WAL em `state.db` exige memória compartilhada coerente. Bind mount via virtiofs/9p/drvfs (Docker Desktop macOS/Windows, OrbStack) corrompe em silêncio; NFS/CIFS/sshfs nascem em `DELETE`.
  - Socket Unix: o docker socket só funciona se montado. O stage2 cria o grupo com o GID do socket.
  - Socket de controle do gateway: todo gateway abre um socket Unix local. Bind mount que não aceita socket Unix (colima/sshfs) derruba o gateway em crash-loop (#144696, aberta); em VirtioFS o erro `unsafe_control_permissions` foi corrigido na v0.23.6 (#142743). Contorno: volume nomeado (`-v hermes-data:/opt/data`).

### 4.2 Caminho recomendado (homelab)
1. `mkdir -p ~/.hermes` (como seu usuário).
2. `docker-compose.yml` só com opções documentadas (sem `user:`, `init:`, `entrypoint:`):
   ```yaml
   services:
     hermes:
       image: nousresearch/hermes-agent:<X.Y.Z>   # ou @sha256:<digest>
       container_name: hermes
       restart: unless-stopped
       command: gateway run
       volumes: ["~/.hermes:/opt/data"]
       environment:
         - HERMES_UID=${HERMES_UID}
         - HERMES_GID=${HERMES_GID}
       ports: ["127.0.0.1:8642:8642"]   # só se usar a API
       shm_size: "1g"                     # docs: --shm-size=1g p/ browser
   ```
   A tag exata da v0.23.6 não é verificável no repo: confirme no registry e prefira digest.
   - API por porta publicada (rede bridge): o listener só responde de fora do contêiner com `API_SERVER_ENABLED=true`, `API_SERVER_HOST=0.0.0.0` e `API_SERVER_KEY` (docker.md). Publicar como `127.0.0.1:8642:8642` mantém o acesso restrito ao próprio host.
3. Rode o setup (forma documentada): `mkdir -p ~/.hermes && docker run -it --rm -v ~/.hermes:/opt/data nousresearch/hermes-agent:<X.Y.Z> setup`. Se `~/.hermes` não pertence ao UID 10000, acrescente `-e HERMES_UID=$(id -u) -e HERMES_GID=$(id -g)`. O `.env` vai para `~/.hermes/.env`. (`docker compose run --rm hermes setup` é o equivalente pelo Compose; a doc só mostra `docker run`.)
4. Suba o serviço: `docker compose up -d`.
   - Verificar: `docker compose logs hermes | grep 'Setup complete'` e `docker exec hermes hermes gateway status` (`Manager: s6 (container supervisor)`).
5. Para mais perfis: `docker exec hermes hermes profile create work` e depois `docker exec hermes hermes -p work gateway start`.
   - Se o perfil usar a API, ponha `API_SERVER_PORT=8643` em `~/.hermes/profiles/work/.env`, nunca no `environment:`.
   - Verificar: `/command/s6-svstat /run/hermes-service/gateway-work` via `docker exec`, e `tail ~/.hermes/logs/container-boot.log`.
6. Para expor o dashboard: `HERMES_DASHBOARD=1` + `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`/`_PASSWORD`/`_SECRET` + porta `9119`. Ou deixe `HERMES_DASHBOARD_HOST=127.0.0.1` e acesse por túnel SSH.
   - Atrás de proxy: `dashboard.public_url` + `dashboard.trusted_proxies` (IP/CIDR exato).
   - Webapp: `webapp.enabled: true`, `webapp.host: 0.0.0.0`, `webapp.public_url`. Verificar: `docker exec hermes hermes webapp --status`.
7. Faça backup antes de atualizar: `docker exec hermes hermes backup -o /opt/data/backups/pre-upgrade.zip`. Uso dentro do contêiner não documentado; o zip contém `.env`/`auth.json`. Alternativa: cópia a frio de `~/.hermes` com o contêiner parado.
8. Para atualizar, troque a tag e rode `docker compose pull && docker compose up -d`. A migração de config é automática e grava backups `pre-docker-migrate` em `~/.hermes/backups/config/`.
   - Verificar: `docker compose logs hermes | grep config-migrate`.
9. Para voltar atrás, aponte de novo a tag ou digest anterior e rode `docker compose up -d`. Rollback não documentado: restaure `config.yaml`/`.env` do backup `pre-docker-migrate` ou o home inteiro com `hermes import <zip>`.

### 4.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `HERMES_UID` / `HERMES_GID` (aliases `PUID`/`PGID`) | `10000` | Sempre que o bind pertence a outro UID; substitui o `--user` |
| `HERMES_DASHBOARD` | unset (slot down) | `1` liga o dashboard supervisionado |
| `HERMES_DASHBOARD_HOST` / `_PORT` | `0.0.0.0` / `9119` | Use `127.0.0.1` se não houver provider de auth |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`/`_PASSWORD`/`_SECRET` | — | Auth zero-infra para LAN/VPN |
| `API_SERVER_ENABLED` / `API_SERVER_HOST` / `API_SERVER_KEY` | — / `127.0.0.1` / gerada | Para expor `8642` a clientes OpenAI |
| `API_SERVER_PORT` (no `.env` do perfil) | `8642` em todos os perfis | Segundo perfil com API |
| `HERMES_SKIP_CONFIG_MIGRATION` | — | `1`: inspecionar antes de migrar |
| `HERMES_GATEWAY_BOOTSTRAP_STATE` | — | `running` sobe o gateway já no primeiro boot de um volume novo |
| `database.journal_mode` | WAL (auto `delete` em virtiofs/9p/rede) | `delete` em FUSE ou em mount compartilhado |
| `dashboard.trusted_proxies` | vazio | Proxy reverso em outro contêiner; `*`/`0.0.0.0/0` são rejeitados |
| `dashboard.sessions` [só main] | `legacy` | `gateway` faz o dashboard ligar o gateway e gravar `running` |

### 4.4 Armadilhas
- `--user`/`user:` é recusado no boot (`[stage2] ERROR: container started with --user`); trocar `entrypoint:` tira s6 e reaper.
- Dois gateways no mesmo `/opt/data` corrompem sessões/memória; `running` em `gateway_state.json` religa gateway, cron e bots em qualquer contêiner que reuse o volume (desarme com `hermes gateway stop`).
- `network_mode: host`: o `-p` é ignorado, todas as portas ficam expostas e o egress é irrestrito.
- Docs contradizem: `-e` vence `.env` (docker.md) vs `.env` vence, `override=True` (`stage2-hook.sh`). Compare `docker exec hermes grep ^API_SERVER_KEY /opt/data/.env` com `docker exec hermes printenv API_SERVER_KEY`.
- Docs contradizem o mínimo de `API_SERVER_KEY`: 8 (docker.md) vs 16 (`stage2-hook.sh`); use `openssl rand -hex 32`.
- O `docker-compose.yml` do repo cita ENTRYPOINT errado (`/init`) e faz `build: .` em vez da imagem oficial.
- `docker-compose.windows.yml` usa `--insecure` + `0.0.0.0` sem provider: dashboard falha fechado (exit 78).
- Docs contradizem: contêiner novo já sobe gateway (docker.md) vs slot `gateway-default` down em volume novo (`stage2-hook.sh`). Cheque `hermes gateway status`.

### 4.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Restart loop logo no boot | `--user`; entrypoint `tini -g` legado; `.env` inválido | Remover `--user`/override; refazer o `setup` | `docker logs hermes \| grep -E 'stage2\|ERROR'` |
| Permission denied em `/opt/data` | UID do host ≠ 10000 | `HERMES_UID`/`HERMES_GID` | log `[stage2] Changing hermes UID` |
| Gateway responde "not logged into Nous Portal" | `auth.json` ficou root | Logar via shim (default); restart re-chowna | `docker exec hermes ls -l /opt/data/auth.json` |
| Gateway fica down após restart | intenção `stopped`, ou volume novo | `docker exec hermes hermes -p <p> gateway start` | `grep profile= ~/.hermes/logs/container-boot.log` |
| Dashboard não sobe nem reinicia | Exit 78: bind não-loopback sem auth | Configurar provider ou `127.0.0.1`; `docker restart` | mensagem em `docker logs` |
| `✗ no such gateway` | Perfil criado do host, sem slot | `hermes -p <n> gateway start` (precisa de `SOUL.md`) | `s6-svstat` no slot |
| Zumbis `<defunct>` | Hermes rodando como PID 1 | Restaurar o entrypoint | `ps -eo stat,comm \| awk '$1 ~ /^Z/'` |
| Não alcança o Ollama do host | `127.0.0.1` aponta para o próprio contêiner | nome do contêiner / `--network host` / `host.docker.internal` (Desktop) | `docker exec hermes curl -s <base_url>/models` |
| Erro WAL em `state.db` | virtiofs/9p | Parar tudo, `PRAGMA journal_mode=DELETE`, `database.journal_mode: delete` ou volume nomeado | `hermes doctor` |
| Browser falha | `/dev/shm` pequeno | `shm_size: "1g"` | log `[stage2] Using pinned Chromium` |

### 4.6 Onde está o detalhe
Anexo `anexos/05-docker-e-deploy.md`: §1 boot/s6, §2.6–2.8 perfis/upgrade/backup, §2.12 egress, §3.4 env vars, §7 contradições.
Docs: `website/docs/user-guide/docker.md`, `backup-and-transfer.md`, `egress/network-isolation.md`, `egress/iron-proxy.md`.

## 5. Configuração (`config.yaml`)

### 5.1 Essencial
- Tudo por perfil em `~/.hermes/` (`HERMES_HOME`): `config.yaml` (não-segredos), `.env` (segredos), `auth.json` (OAuth), `SOUL.md`, `memories/`, `skills/`, `cron/`, `sessions/`, `logs/`, `state.db` (SQLite de sessões/roteamento).
- Precedência declarada: CLI > `config.yaml` > `.env` > defaults; para chave não-secreta definida nos dois, `config.yaml` vence.
- Exceções onde env vence o config: `HERMES_RESTART_DRAIN_TIMEOUT`, `HERMES_VERIFY_ON_STOP`, `HERMES_TIMEZONE`, `HERMES_LANGUAGE`, `MALLOC_ARENA_MAX`, e todo `terminal.<key>` via `TERMINAL_<KEY_UPPERCASE>`. A doc não dá regra geral: na dúvida, `hermes config get <chave>`.
- `hermes config set` roteia sozinho: nome `UPPER_SNAKE` → `.env`; chave pontuada → `config.yaml`. Nomes na denylist (`HERMES_YOLO_MODE`, `PATH`) são recusados. Credencial gravada pelo Hermes (`model.api_key`, `auxiliary.<task>.api_key`, `delegation.api_key`) vai para `.env` e o config guarda só `${VAR}`.
- `${VAR}` / `${env:VAR}` expandem no YAML; `$VAR` sem chaves não. `${file:…}`/`${vault:…}` não resolvem inline (usar bloco `secrets:` + `${env:NAME}`).
- Em gateway multi-perfil, `${VAR}` resolve no `.env` do próprio perfil, não no ambiente do processo.
- O gateway relê `.env` a cada turno: chave nova vale na próxima mensagem. Variável REMOVIDA do `.env` continua valendo até restart (cai no ambiente do processo).
- Hot-reload na próxima mensagem: `compression.*`, `model.context_length`, `display.platforms.<p>.streaming`, blocklist (cache 30 s).
- Exigem restart do gateway: bloco `streaming:`, `webapp.enabled`, `gateway.sessiondb_loop_guard`, `agent.codex_request_compression`, `hosted_rooms.*`. `skills.auto_load` vale na próxima sessão.
- `config.yaml` quebrado: Hermes serve a cópia boa mais recente de `backups/config/` e avisa em todo start; nunca altera o arquivo quebrado.
- Limites agressivos por default: `agent.max_turns` ilimitado, `approvals.mode: smart` (LLM auxiliar decide), drain de restart `0`.
- Tarefas auxiliares (compressão, visão, títulos, approval) usam o modelo principal por default (`provider: "auto"`), o que custa caro em modelo de raciocínio.

### 5.2 Caminho recomendado (homelab)
1. Base: `hermes setup --portal` (ou `hermes model`) → verificar com `hermes config` e `hermes doctor`.
2. Segredos sempre via `hermes config set OPENROUTER_API_KEY …` (vai para `.env`). Para migrar uma chave inline do YAML: `hermes config set model.api_key <valor>` → verificar com `hermes config get model.api_key` (deve mostrar `${HERMES_MODEL_API_KEY}`).
3. Após cada upgrade: `hermes config check` (opções faltando/seleções obsoletas) e `hermes config migrate` (adiciona interativamente).
4. Revisar segurança: `hermes config get approvals.mode` (manter `smart` ou `manual`; nunca `off` fora de sandbox) e configurar `approvals.deny` com globs entre aspas.
5. Drain: `hermes config set agent.restart_drain_timeout 60`, depois `hermes gateway install` (recalcula `TimeoutStopSec` do unit) → verificar com `hermes gateway restart` durante um turno.
6. `state.db` em NFS/CIFS/SMB/sshfs: `hermes config set database.journal_mode delete`, parar TODOS os processos do perfil e rodar `hermes sessions set-journal-mode delete` → verificar com `hermes doctor` (sem aviso de WAL).
7. Backup pré-update: `updates.pre_update_backup: quick` (default) ou `full` se couber; `updates.non_interactive_local_changes: stash` → verificar `state-snapshots/` / `backups/` após `hermes update`.
8. Compressão mais barata: `hermes model` → "Configure auxiliary models" → `compression` num modelo rápido com janela ≥ a do principal.

### 5.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `approvals.mode` | `smart` | `manual` para controle total; `off` = `HERMES_YOLO_MODE=true` (só em sandbox) |
| `approvals.denial_breaker_threshold` | `3` | `0` desliga o breaker de negações |
| `agent.restart_drain_timeout` | `0` (interrompe turnos) | >0 para deixar turnos terminarem; re-rodar `hermes gateway install` |
| `agent.cron_drain_timeout` | `30` | piso para cron/api_server no restart |
| `agent.max_turns` | `none` (ilimitado) | inteiro positivo para limitar custo por turno |
| `compression.threshold` / `threshold_tokens` | `0.50` / `null` | `threshold_tokens` fixa teto absoluto (ex.: `256000` em janela 1M) |
| `compression.hygiene_max_turn_hold_seconds` | `10` | subir se o transporte tolera espera; baixar em backend lento |
| `compression.idle_compact_after_seconds` | `0` | ex. `1800` para chats que voltam horas depois |
| `auxiliary.compression.provider` / `model` | `auto` / principal | modelo barato com janela ≥ principal |
| `database.journal_mode` | `wal` | `delete` em mount de rede |
| `updates.pre_update_backup` | `quick` | `full` zipa todo `HERMES_HOME` (pode levar minutos) |
| `max_concurrent_sessions` | `null` (ilimitado) | limitar sessões ativas (CLI+TUI+gateway) |
| `agent.session_stall_timeout` | `300` | só notifica; `0` desliga |
| `runtime.nofile_soft_limit` | `4096` | gateway com muitas conexões |
| `security.redact_secrets` | `true` | só desligar para debug |

### 5.4 Armadilhas
- Chave YAML duplicada sobrescreve a anterior em silêncio (ex.: dois `docker_volumes:`). O próprio exemplo de referência da doc repete `auxiliary.title_generation`. (doc: user-guide/configuration.md)
- Typo sob seção conhecida (`agent.max_turnz`) é GRAVADO com só um aviso "did-you-mean"; `hermes config get` mostra aviso no stderr. Prefixo errado de chave conhecida é recusado (`--force` força).
- `${VAR}` indefinida fica literal + warning. Tarefa auxiliar pode enviar o texto `${VAR}` como API key até `/reload`/restart.
- Modelo de resumo com janela menor que o principal → turnos do meio são descartados SEM resumo, em silêncio.
- Aumentar `restart_drain_timeout` sem `hermes gateway install` → systemd mata o gateway no meio do drain (launchd capa em 60 s).
- WAL nunca é rebaixado com o DB aberto; `journal_mode: delete` sozinho não converte DB existente.
- `updates.non_interactive_local_changes: discard` apaga edições locais do código em updates do gateway/`--yes`.
- Chaves renomeadas (migração automática): `compression.summary_model|summary_provider|summary_base_url` → `auxiliary.compression.*`; `display.tool_progress_overrides` → `display.platforms`; `clarify.timeout` → `agent.clarify_timeout`; `MESSAGING_CWD`/`TERMINAL_CWD` em `.env` → `terminal.cwd`.
- Removidas: `browser.backend`, `AGENT_BROWSER_*`, `tirith_*`, `AUXILIARY_WEB_EXTRACT_*`. A migração também desligou `agent.verify_on_stop`.
- Docs contradizem: `context_file_max_chars` dinâmico (piso 20K) vs "default 20,000"; `auxiliary.compression.timeout` `120` vs "mínimo 300s". Tirar a dúvida com `hermes config get <chave>`.

### 5.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Mudança no config sem efeito | Restart necessário, typo aceito ou chave duplicada | Corrigir; reiniciar gateway se a chave exigir | `hermes config get <chave>` (aviso em stderr), `hermes config check` |
| Chave nova não reconhecida por um processo | Processo leu `.env` só no start | `/reload` ou restart | — |
| Provider recebe `${VAR}` literal | Variável não definida no `.env` do perfil | Definir via `hermes config set VAR …` | warning no log |
| Gateway morto por SIGKILL no restart | `TimeoutStopSec` antigo | `hermes gateway install` | unit atualizado |
| Turno interrompido em update/restart | `restart_drain_timeout: 0` | Subir o valor | notice "Gateway restarting" |
| `<db> is in WAL mode despite database.journal_mode=delete` | DB ainda em WAL com processos abertos | Parar PIDs listados; `hermes sessions set-journal-mode delete` | `hermes doctor` |
| Contexto some após compressão | Janela do modelo de resumo menor | Trocar `auxiliary.compression.model` | — |
| Telegram parece congelar em sessão longa | Hygiene de compressão segura o turno | Ajustar `compression.hygiene_max_turn_hold_seconds` | log do gateway |
| Mensagem "Agent session appears stalled" | Sem atividade ≥ `session_stall_timeout` | `/new` ou `/stop` | WARNING no log |
| Hermes avisa em todo start que serve config antigo | `config.yaml` com YAML inválido | Corrigir o YAML | `hermes config` |

### 5.6 Onde está o detalhe
Anexo `anexos/01-configuration.md` §1 (precedência, tabela de restart), §3 (todas as chaves por seção), §4 (47 armadilhas), §7 (contradições). Doc oficial: `website/docs/user-guide/configuration.md`; `cli-config.yaml.example`.

## 6. Variáveis de ambiente e `.env`

### 6.1 Essencial
- Segredos (API keys, bot tokens, OAuth secrets) vão em `~/.hermes/.env` (`$HERMES_HOME/.env`). Comportamento vai em `config.yaml` sempre que existe chave equivalente.
- `HERMES_HOME`: default `~/.hermes`; na imagem Docker oficial, `/opt/data`.
- `hermes config set NOME_UPPER valor` grava no `.env`; `hermes config set a.b valor` grava no `config.yaml`. Nomes na denylist do writer (`HERMES_HOME`, `HERMES_YOLO_MODE`, `PATH`) são recusados.
- Precedência env × `config.yaml`: **docs contradizem**. `user-guide/configuration.md` lista CLI > `config.yaml` > `.env` > defaults; `user-guide/managed-scope.md` cita como regra usual que a variável de ambiente vence; o cabeçalho do `cli-config.yaml.example` diz que só as vars **secretas documentadas** vencem a chave equivalente. Na prática depende da chave (casos abaixo): não defina a mesma coisa nos dois lugares e confira com `hermes config get <chave>`.
- Platform YAML bridge (mention gating, reactions, allowlists de plataforma):
  - chave explícita no YAML vence valor herdado do processo (unit systemd, launcher, shell pai);
  - valor em `.env`, no `.env` gerenciado ou em `secrets:` ainda vence o YAML;
  - vars lidas direto pelo adapter (ex.: `WHATSAPP_REPLY_PREFIX`) preferem o env.

  O bridge marca o que escreveu em `HERMES_BRIDGED_<NAME>` (doc: reference/environment-variables.md).
- Casos em que o config vence o env:
  - `timeouts:` vence as vars legadas `HERMES_*`;
  - `providers.<id>.request_timeout_seconds` vence `HERMES_API_TIMEOUT`;
  - `providers.<id>.stale_timeout_seconds` vence `HERMES_API_CALL_STALE_TIMEOUT`.
- Casos em que o env vence explicitamente: `GATEWAY_ALLOW_ALL_USERS`, `DISCORD_ALLOWED_CHANNELS`, `HERMES_GATEWAY_PLATFORM_CONNECT_TIMEOUT`, `HERMES_DASHBOARD_*` (só se não-vazio), `HERMES_INFERENCE_MODEL`, `MALLOC_ARENA_MAX`.
- Managed scope (`/etc/hermes/config.yaml` e `/etc/hermes/.env`) vence usuário **e** shell, mas só nas chaves que fixa. O `/etc/hermes/.env` é `0644` (legível por todos): não use para segredo.
- Credencial de provider: `--api-key` > `key_cmd` > `api_key`/`key_env`. No YAML, referencie segredo com `${VAR}`, nunca literal.
- `secrets:` (Bitwarden, 1Password, `command`) roda uma vez por processo. Se falhar, só avisa e segue com o `.env`.
- Allowlist é deny por default: `GATEWAY_ALLOW_ALL_USERS=false`. As `*_ALLOW_ALL_USERS` são "dev only".
- Compressão, `fallback_providers` e `provider_routing` são config-only: não existe env para eles.

### 6.2 Caminho recomendado (homelab)
1. Criar o `.env` e restringir a permissão: `chmod 600 ~/.hermes/.env`. (a doc só cita isso no guia MS Graph e no desktop)
2. Gravar os segredos pela CLI, sem editar à mão: `hermes config set OPENROUTER_API_KEY …` (ou a key do seu provider). Verificar com `hermes config get` e `hermes doctor`.
3. Escolher modelo e backend no YAML, nunca no env: `hermes model` e `hermes config set terminal.backend docker`.
4. Configurar a plataforma de mensagens: `hermes gateway setup` (Discord, Telegram, …) ou `hermes whatsapp` (pareamento Baileys).
5. Se usar webhook do Telegram: `openssl rand -hex 32` → `TELEGRAM_WEBHOOK_SECRET`. (default sem URL: long polling).
6. Para segredo que expira durante a sessão: `providers.<nome>.key_cmd`. Para cofre externo: bloco `secrets:`; só o token bootstrap (`BWS_ACCESS_TOKEN` / `OP_SERVICE_ACCOUNT_TOKEN`) fica no `.env`.
7. `hermes gateway restart` e depois `hermes doctor`. Se mudar só o `.env` exige restart: **não documentado** (reinicie por segurança).

`.env` mínimo (só nomes; preencha conforme o caso):
```bash
# LLM: uma das opções
OPENROUTER_API_KEY=
# OPENAI_API_KEY= + OPENAI_BASE_URL=   # endpoint local OpenAI-compatível
# Mensageria (depende da plataforma)
TELEGRAM_BOT_TOKEN=
TELEGRAM_ALLOWED_USERS=
# TELEGRAM_HOME_CHANNEL=               # destino de cron
# TELEGRAM_WEBHOOK_URL= + TELEGRAM_WEBHOOK_SECRET=  # sempre juntos
# WHATSAPP_ENABLED=  WHATSAPP_ALLOWED_USERS=        # DDI sem '+'
# EMAIL_ADDRESS= EMAIL_PASSWORD= EMAIL_IMAP_HOST= EMAIL_SMTP_HOST=
# EMAIL_ALLOWED_USERS= EMAIL_AUTHSERV_ID=          # AUTHSERV obrigatório
# API_SERVER_ENABLED= + API_SERVER_KEY=            # sempre juntos
# VOICE_TOOLS_OPENAI_KEY=   GROQ_API_KEY=          # STT na nuvem (opcional)
# SUDO_PASSWORD=   # senha do BACKEND, nunca a do host
```

### 6.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `GATEWAY_ALLOW_ALL_USERS` | `false` | nunca em produção; prefira `<PLAT>_ALLOWED_USERS` ou `GATEWAY_ALLOWED_USERS` |
| `TELEGRAM_WEBHOOK_SECRET` | — | obrigatório junto com `TELEGRAM_WEBHOOK_URL` |
| `EMAIL_AUTHSERV_ID` | — | obrigatório, salvo `EMAIL_TRUST_FROM_HEADER=true` |
| `API_SERVER_KEY` | — | obrigatório se `API_SERVER_ENABLED`, mesmo em loopback |
| `API_SERVER_HOST` / `API_SERVER_PORT` | `127.0.0.1` / `8642` | expor na LAN (mantenha a key) |
| `WEBHOOK_PORT` / `WEBHOOK_SECRET` | `8644` / — | adapter de webhook; HMAC global |
| `WHATSAPP_GROUP_POLICY` | `pairing` (nada de grupos) | `allowlist` + `WHATSAPP_GROUP_ALLOWED_USERS` |
| `HERMES_WRITE_SAFE_ROOT` | unset (Docker: `/opt/data`) | sandbox de escrita; inclua `~/.hermes` na lista |
| `HERMES_API_TIMEOUT` | `1800` | LLM local lento; prefira `providers.<id>.request_timeout_seconds` |
| `HERMES_STARTUP_WATCHDOG_TIMEOUT_S` | `300` | startup legítimo mais longo; sai com código `75` |
| `HERMES_GATEWAY_PLATFORM_CONNECT_TIMEOUT` | `30` | plataforma lenta para conectar |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | aleatório por processo | fixe para não perder login a cada restart |
| `HERMES_CONFIG_BACKEND` | `file` | `remote` só em frota; homelab de um dono fica em `file` |

### 6.4 Armadilhas
- O `.env.example` erra ou omite vars obrigatórias:
  - chama `TELEGRAM_WEBHOOK_SECRET` de "recommended", mas é obrigatório e o gateway recusa iniciar sem ele;
  - não tem `EMAIL_AUTHSERV_ID`;
  - não tem nenhuma var `API_SERVER_*` nem `WEBHOOK_*`.
- Vars mortas que ainda aparecem nos exemplos: `LLM_MODEL`, `HERMES_HUMAN_DELAY_*` (→ `human_delay:`), `CONTEXT_COMPRESSION_*` (→ `compression:`), `AGENT_BROWSER_*` (→ `browser.*`), `HERMES_TOOL_PROGRESS` (→ `display.tool_progress`). Estão depreciadas: `TERMINAL_CWD`, `MESSAGING_CWD` (→ `terminal.cwd`).
- O `.env.example` traz **ativo** (descomentado) `TERMINAL_TIMEOUT=60`, enquanto o YAML de exemplo tem `terminal.timeout: 180`. Também traz `TERMINAL_MODAL_IMAGE=nikolaik/…`, enquanto o default documentado é `nousresearch/hermes-sandbox:desktop`. Qual vence: não documentado. Confira com `hermes config get terminal.timeout` e retire essas linhas.
- Algumas vars só funcionam no ambiente de lançamento (unit `Environment=`, imagem de container) e são ignoradas no `.env`: `HERMES_MANAGED_DIR`, `HERMES_INSTALL_STATE_DIR`, `HERMES_DATA_DIR_SUFFIX`. Já `HERMES_STARTUP_WATCHDOG` é env-only (não tem chave no YAML).
- Nunca coloque no `.env`: `HERMES_WHATSAPP_BRIDGE_TOKEN`, `HERMES_DISABLE_LAZY_INSTALLS`, `HERMES_SESSION_ID`, `AI_AGENT`, `HERMES_AGENT` (internas).
- Colisão de porta default: `LINE_PORT` e `MSGRAPH_WEBHOOK_PORT` são ambas `8646`; `WECOM_CALLBACK_PORT` e `BLUEBUBBLES_WEBHOOK_PORT` são ambas `8645`. O comportamento em conflito não está documentado: defina portas distintas.
- `HERMES_WRITE_SAFE_ROOT` apontando só para o projeto faz falhar escritas em `~/.hermes/cron/jobs.json` e `~/.hermes/skills/`.
- Divergência de base URL. Docs contradizem:
  - Kimi: `.env.example` `https://api.kimi.com/coding/v1` (default para keys `sk-kimi-`) vs doc `https://api.moonshot.ai/v1`;
  - MiniMax: `.env.example` `…/v1` vs doc `…/anthropic`.

  Fixe a URL explicitamente.

### 6.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Gateway não sobe com Telegram | webhook sem secret | setar `TELEGRAM_WEBHOOK_SECRET` ou remover a URL | gateway inicia |
| Bot ignora todo mundo | allowlist vazia (deny) | `TELEGRAM_ALLOWED_USERS` etc. | mensagem de teste |
| WhatsApp ignora grupos | `WHATSAPP_GROUP_POLICY=pairing` | `allowlist` + JIDs | mensagem no grupo |
| Mudar `LLM_MODEL` não tem efeito | var não lida | `hermes model` | `hermes config get model.default` |
| Pacing/compressão ignoram o env | config-only | `human_delay:` / `compression:` | `hermes config get compression.threshold` |
| `outside HERMES_WRITE_SAFE_ROOT` | sandbox de escrita ativo | listar `/projeto:~/.hermes` ou remover | repetir o `write_file` |
| `hermes config set` recusa a chave | chave fixada em `/etc/hermes` | alterar o managed | `hermes config` mostra a fonte |
| Exit `75` no startup | startup watchdog | ver `logs/gateway-startup-watchdog.log` | `hermes doctor` |
| Login do dashboard cai a cada restart | `HERMES_DASHBOARD_BASIC_AUTH_SECRET` vazio ou com `$(…)` | valor literal de 32+ bytes | login persiste |

### 6.6 Onde está o detalhe
- Anexo `anexos/02-env-e-exemplos.md`: §1.3 (precedência), §3.5 (mensageria completa), §3.11 (defaults do YAML), §4 (depreciadas e combinações), §7 (contradições).
- Docs: `website/docs/reference/environment-variables.md`, `website/docs/user-guide/managed-scope.md`, `website/docs/user-guide/remote-config.md`. Exemplos: `.env.example`, `cli-config.yaml.example`.

## 7. CLI, slash commands e perfis

### 7.1 Essencial
- Forma: `hermes [global-options] <command>`. Global útil: `-p/--profile <nome>` (pontual), `--yolo`, `--tui`/`--cli`, `-r/--resume`, `-c`.
- Mapa do operador: saúde `hermes doctor [--fix]` · visão geral `hermes status [--full|--deep]` · logs `hermes logs [agent|errors|gateway|mcp|update|list] -f --since 1h` · config `hermes config get|set|edit|check` · provedor/chave/OAuth `hermes model` · serviço `hermes gateway install|start|stop|restart|status|list|run` · sessões `hermes sessions …` · perfis `hermes profile …` · cópia `hermes backup` / `hermes import` · atualização `hermes update --check|--plan` · suporte `hermes dump`, `hermes debug share`.
- Não existe `hermes gateway logs`: use `hermes logs gateway -f`.
- A CLI clássica é **cliente do gateway**: `hermes chat` roda `hermes gateway ensure`, cria/retoma a sessão no gateway e conecta via WebSocket local. Fechar terminal ou cair SSH só desconecta; o turno continua. `/exit`, `/quit`, `/new`, Ctrl+D encerram.
- Flags como `--model`, `--toolsets`, `--yolo`, `--safe-mode` são congeladas na sessão ao criá-la; `--resume` não as muda.
- A TUI (`hermes --tui`, `HERMES_TUI=1` ou `display.interface: tui`) é a interface recomendada, com o registro completo de slash commands.
- `hermes model` (terminal, fora de sessão) adiciona provedores/chaves/OAuth; `/model` só alterna entre já configurados; `--global` persiste.
- Slash commands têm três superfícies: CLI, TUI e mensageria. Só mensageria: `/sethome`, `/restart`, `/approve`, `/deny`, `/mute`. Mensageria tem papéis admin/usuário via `allow_admin_from` + `user_allowed_commands` (sem `allow_admin_from` = todos rodam tudo).
- Perfil = outro `HERMES_HOME` (`~/.hermes/profiles/<nome>/`, alias `~/.local/bin/<nome>`): isola `config.yaml`, `.env`, `auth.json`, `SOUL.md`, memória, sessões, skills, cron, logs e estado do gateway. O default é o próprio `~/.hermes`.
- Perfil **não** é sandbox: no backend `local` o agente tem o acesso de arquivos do seu usuário. Subprocessos mantêm o `HOME` real (ssh, gh, git compartilhados) salvo `terminal.home_mode: profile`. Diretório de trabalho é `terminal.cwd`, independente do perfil.
- Nunca dois agentes no mesmo perfil (memórias se contaminam).

### 7.2 Caminho recomendado (homelab)
1. Configurar: `hermes setup` (ou `hermes setup --portal`); provedor extra: `hermes model`. Verificar: `hermes doctor` (exit `0` = ok) e `hermes status`.
2. Testar o modelo sem sujar sessões: `hermes chat --oneshot -q "ping"` ou `hermes -z "ping"` (`-z`: exit `0` ok, `2` falha/parcial, `1` resposta vazia).
3. Serviço: bare-metal `hermes gateway install` → `hermes gateway start`; Docker/WSL: `hermes gateway run` (foreground). Verificar: `hermes gateway status`, `hermes gateway list`, `hermes logs gateway -n 100`.
4. Config pontual: `hermes config set <chave> <valor>`. Nomes `UPPER_SNAKE` vão para `.env`. Verificar: `hermes config get <chave>` (mascara segredos) e `hermes config check`.
5. Segundo agente isolado: `hermes profile create <nome> --no-credentials` (ou `--isolated-auth`), depois `hermes -p <nome> setup`. **Não** instale serviço para o perfil: o gateway do perfil default já o atende (multiplexação) e `hermes -p <nome> gateway install` recusa com exit `78`. Verificar: `hermes profile show <nome>` e `hermes -p <nome> gateway status`.
6. Antes de mexer: `hermes backup --quick --label pre-change`; backup completo agendado: `hermes backup -k 5`. Verificar: exit `0` (`1` = incompleto).
7. Atualizar: `hermes update --plan` → `hermes update --backup`. Verificar: `hermes --version`, `hermes gateway status`. Docker/Nix: o update é externo; o `--plan` diz qual comando usar.
8. Suporte: `hermes dump`, `hermes debug share --local`.

### 7.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `-p <nome>` / `hermes profile use <nome>` | perfil `default` | `use` é sticky e afeta todos os comandos sem `-p`; em scripts e unidades prefira `-p` explícito |
| `--no-credentials` / `--isolated-auth` | sem flag: copia chaves de API + modelo e compartilha logins do default | isolar credenciais de um perfil novo |
| `--clone` / `--clone-all` | — | `--clone`: config, `.env`, `SOUL.md`, skills, memória. `--clone-all` copia tudo, menos sessões e cron |
| `--clone-channels` | bot tokens não são clonados | quase nunca: dois gateways com o mesmo token entram em conflito |
| `terminal.home_mode` | `HOME` real | `profile` para separar identidades de CLI por perfil |
| `approvals.destructive_slash_confirm` | `true` | `false` tira as confirmações de `/clear`, `/new`, `/undo`, `/quit --delete` (evite) |
| `HERMES_YOLO_MODE` / `--yolo` / `/yolo` | off | não use em produção: pula toda aprovação |
| `--external-supervisor` (`gateway run`) | — | quando um wrapper (`sudo`, `env -i`) supervisiona; o restart sai com `75` e o supervisor precisa relançar |

### 7.4 Armadilhas
- **Destrutivos:** `hermes profile delete` (apaga o diretório inteiro + serviço; `-y` pula a confirmação); `hermes profile rename` (remove o serviço do nome antigo; a doc de perfis manda reinstalar com `hermes -p <novo> gateway install`, o que só se aplica a gateway por perfil legado ou com `gateway.standalone: true`); `hermes import` sobrescreve o home (pare o gateway antes); `--keep-host` substitui, não mescla. Também `hermes sessions prune` (sem filtro: >90 dias), `/quit --delete`, `hermes uninstall --full|--data`.
- `hermes update`: "no" a "Keep these changes" apaga mudanças locais; `--force` interrompe turnos.
- **Bypass de aprovação:** `--yolo`, `/yolo`, `HERMES_YOLO_MODE`, `/approvals off`, `/approve always`. Em mensageria, `/yolo` exige admin em DM `[só main]`; na v0.23.6 a doc não traz essa restrição.
- **Revelam segredos:** `hermes config get --raw`, `hermes dump --show-keys`, `hermes egress status --show-tokens`, `hermes debug share --no-redact`. `hermes proxy start --host 0.0.0.0` expõe o proxy na LAN.
- OAuth com refresh de uso único (Anthropic, Codex, xAI) nunca é copiado: todos os perfis usam o `auth.json` raiz. Login próprio: `hermes -p <nome> auth add <provedor>`.
- `!cmd` (shell mode) roda no host do Hermes, não no `terminal.backend` docker/ssh.
- docs contradizem (CLI): cli.md diz que a CLI clássica recusa `-w`, `--image`, `-v` (exit 2) e aceita só ~10 slash commands; slash-commands.md e cli-commands.md listam muitos mais. Tire a dúvida com `hermes chat --help`; para a superfície completa, use `--tui`.
- docs contradizem (`busy_input_mode`): cli.md diz que o default é `interrupt`; tui.md diz que `queue` é "the TUI default". Confira com `hermes config get display.busy_input_mode`.
- docs contradizem (perfis):
  - `/export` / `/import` (doc de perfis) vs renomeados para `/backup export` / `/backup import` (slash-commands.md).
  - profiles.md diz "um gateway por perfil"; `hermes gateway migrate` diz que o gateway multiplexado é o único modo. Confira com `hermes gateway list`.
  - As flags de `hermes profile create` estão espalhadas por três docs. Confira com `hermes profile create --help`.
- Citados sem doc: `hermes backup restore --state pre-update`, `hermes snapshot list`, `hermes doctor --ack` — checar com `--help`.

### 7.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| `/model` não oferece o provedor | `/model` não adiciona provedores | sair e rodar `hermes model` | `hermes status` |
| `Unsupported gateway CLI options` (exit 2) | flag de agente in-process na CLI clássica | usar `hermes --tui` ou a chave de config indicada no erro | rodar de novo |
| Restart deixa o gateway parado | supervisor não relança após exit `75` | `Restart=on-failure`, sem `75` em `RestartPreventExitStatus` | `hermes gateway status` |
| Plugins/lista ignorados em silêncio | lista gravada como string | `hermes config set <chave> '<literal YAML>'` | `hermes doctor` |
| Sessões sumiram | schema do `state.db` danificado | `hermes sessions repair` (faz backup antes) | `hermes sessions list` |
| Chat "volta no tempo" após restart | sessão perdeu o roteamento | parar o gateway e rodar `hermes sessions repair-routing --apply` | conversar no chat |
| Rename/delete com aviso de identidade | gateway vivo recusou a migração | reiniciar o gateway, depois `hermes profile migrate-identity <old> <new>` ou `hermes profile purge-identity <nome>` | mensagem `✓` |
| CLI sai com código `3` | turno perdeu o dono com input na fila | retomar a sessão e usar `/discard <admission_id>`; não reenviar | `hermes --resume <id>` |

### 7.6 Onde está o detalhe
- Anexo `anexos/03-cli-e-perfis.md`: §3.1 (todos os subcomandos), §3.2 (slash por superfície), §3.3 (perfis e o que cada clone copia), §5.2 (diagnóstico), §7 (18 lacunas e contradições).
- Docs: `website/docs/reference/cli-commands.md`, `reference/slash-commands.md`, `reference/profile-commands.md`, `user-guide/cli.md`, `user-guide/tui.md`, `user-guide/profiles.md`.
- `[só main]`: `--ignore-user-config` restrito a comandos read-only, `hermes import --routines-paused`, remoção de `hermes mcp install|catalog|picker` (existem na v0.23.6), `hermes dashboard`/`serve` obsoletos.

## 8. Provedores e modelos

### 8.1 Essencial
- `~/.hermes/config.yaml` é a fonte de verdade de modelo/provedor/URL (`model.provider`, `model.default`, `model.base_url`, `model.api_mode`). Precedência: flag de CLI > `config.yaml` > env > defaults. `LLM_MODEL` no `.env` foi removido; `OPENAI_BASE_URL` só vale para `openai-api`.
- Chaves de API ficam em `~/.hermes/.env`; tokens OAuth (Nous, Codex, xAI, MiniMax) e o credential pool ficam em `~/.hermes/auth.json` **do usuário Linux que rodou** `hermes auth add`.
- `hermes model` (no terminal) adiciona provedores, faz OAuth e pede chaves. `/model` (dentro do chat) só troca entre provedores já configurados. `--global` persiste a troca; `--once` vale só para o próximo turno.
- Um modelo novo no config só vale para sessões **novas**: o gateway mantém as sessões abertas até `hermes gateway restart`.
- **Contexto mínimo de 64.000 tokens**; uma janela menor é recusada no startup.
- Resolução do contexto: `model.context_length` (um pin, descartado ao trocar modelo, provedor ou URL) → `providers.<n>.models.<id>.context_length` → cache → `/models` do endpoint → Anthropic/OpenRouter/Portal → models.dev → 128K por família. A janela em uso aparece no startup como "Context limit: X tokens".
- O Hermes **não tem cap de tokens de saída**: `model.max_tokens` e `HERMES_MAX_TOKENS` são ignorados. Em endpoint custom vale o default do servidor. Um loop de repetição é cortado em ~130.000 caracteres com o aviso "Repetition Detected".
- Tarefas auxiliares (`auxiliary.vision`, `compression`, `title_generation`, `approval`, `mcp`, `review`…) usam `provider: auto`, que é o modelo principal. Se o principal falhar, seguem `auxiliary.<task>.fallback_chain` → `fallback_providers` → **pulam a tarefa com warning**. Elas não cobram de outra conta logada.
- Fallback principal (`fallback_providers`): dispara em 429/5xx depois dos retries, e na hora em 401/403/404 e em respostas vazias/inválidas. Re-resolve o reasoning effort e mantém o histórico. As camadas são: credential pool (mesmo provedor) → fallback → auxiliares.
- **Toda troca de modelo zera o prompt cache**: `/model`, `--once` (zera duas vezes), fallback, volta ao primário e rotação do pool. A mensagem seguinte paga o histórico inteiro sem desconto de cache.

### 8.2 Caminho recomendado (homelab)
1. Autentique **como o usuário do serviço**: `sudo -u hermes -i` e depois `hermes model`. Num servidor headless:
   - xAI: `hermes auth add xai-oauth --no-browser`; MiniMax: `hermes auth add minimax-oauth --no-browser`.
   - Anthropic: fluxo de colar o código (sem flag).
   - Codex: device code é o default; com `auth.codex_login_flow: browser` o callback exige `ssh -N -L 1455:127.0.0.1:1455 user@host`.
   - Nous: `hermes auth add nous --type oauth`.

   Verifique com `hermes doctor` e `hermes portal info` (Nous).
2. Modelo local (Ollama): `OLLAMA_CONTEXT_LENGTH=64000 ollama serve`; no systemd, `sudo systemctl edit ollama.service` com `Environment="OLLAMA_CONTEXT_LENGTH=64000"` e `OLLAMA_KEEP_ALIVE=24h`. Verifique com `ollama ps` (coluna CONTEXT).
3. Aponte o Hermes para o servidor local: `model.provider: custom`, `model.base_url: http://localhost:11434/v1`, `model.context_length: 64000`. Verifique com `hermes config get model --json` e com o "Context limit" no startup.
4. Flags obrigatórias por servidor:
   - llama.cpp: `llama-server --jinja -c 64000 ...`. Verifique com `curl http://localhost:8080/props` (campo `chat_template`).
   - vLLM: `--enable-auto-tool-choice --tool-call-parser hermes --max-model-len 65536`.
   - SGLang: `--tool-call-parser qwen --context-length 65536`.
   - LM Studio: `lms load <m> --context-length 64000` (versão ≥0.3.6).
5. Configure o fallback com `hermes fallback` (ou `fallback_providers:` no YAML, com `provider` **e** `model` em cada entrada). Teste com `hermes fallback check --live` (sai com 1 se alguma entrada falhar; `--json` serve para cron/CI).
6. Mande as tarefas auxiliares caras para um modelo barato: `auxiliary.compression.provider`/`.model`, com `fallback_chain` se quiser. Verifique: warnings em `agent.log`.
7. Em hardware lento, aumente os timeouts no `.env`: `HERMES_API_TIMEOUT=1800`, `HERMES_STREAM_READ_TIMEOUT=1800`. Meça o prompt fixo com `hermes prompt-size`.

### 8.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `model.context_length` | auto | O servidor reporta uma janela errada ou nenhuma (ex.: proxy sem `/models`) |
| `model.ollama_num_ctx` | auto (`/api/show`) | Informar a janela que o endpoint local realmente serve (≥64K) |
| `OLLAMA_CONTEXT_LENGTH` / Modelfile `num_ctx` | depende da VRAM (docs contradizem) | Sempre em Ollama; a API OpenAI-compat não muda isso |
| `fallback_providers` | vazio | Resiliência; `fallback_model` é o formato legado |
| `fallback.min_switch_reset_seconds` | `0` | Não trocar de provedor se o rate limit reabre em breve |
| `auxiliary.<task>.provider` / `.model` / `.fallback_chain` | `auto` / `''` | Visão (quando o principal não tem), compressão barata |
| `HERMES_STREAM_READ_TIMEOUT` | 120s (1800s em endpoint local) | Prefill longo em hardware lento |
| `HERMES_API_TIMEOUT` | 1800s | Só pela env var; não existe no `config.yaml` |
| `providers.<n>.request_timeout_seconds` | — | Timeout por provedor (também usado pelo `fallback check --live`) |
| `providers.<n>.key_cmd` | — | Gateway com token curto (SSO/IAM); vence `api_key`/`key_env` |

### 8.4 Armadilhas
- Um token gravado em outro usuário: o serviço não acha credencial. Rode `hermes auth add` como o usuário do systemd/container (doc: guides/oauth-over-ssh.md).
- Ollama ignora contexto pedido via API: sem `OLLAMA_CONTEXT_LENGTH`/`num_ctx`, o startup recusa ou o servidor **descarta mensagens antigas sem avisar**. Docs contradizem sobre o default: tabela por VRAM (4.096 abaixo de 24 GB) vs "2048". Tira a dúvida: `ollama ps`.
- O llama.cpp com `-c 0` lê a janela do GGUF e pode dar OOM. Com `-np 4 -c 64000`, cada slot fica com 16k, abaixo do mínimo.
- O SGLang tem default de 128 tokens de saída, o que trunca respostas; corrija com `--default-max-tokens` no servidor.
- Um 429 transitório num auxiliar com provedor explícito **não** aciona o fallback; só cota esgotada, 402 e falha de conexão.
- Um job de cron ou subagente com `provider`/`model` próprio **não** herda a cadeia de fallback. Para manter o fallback, use `cron.model`/`cron.model_provider`.
- Docs contradizem:
  - Fallback "one-shot per session" (providers.md) vs "por turno, primário restaurado a cada mensagem" (fallback-providers.md).
  - Auxiliar sem credencial "cai no openrouter" vs "é pulado".
  - Nous no SSH: `ssh -L 8642` vs device code sem túnel.

  Tira a dúvida: `hermes fallback check --live` e `agent.log`.
- O `hermes proxy start --host 0.0.0.0` expõe sua assinatura a qualquer bearer da rede: o proxy não tem auth própria.

### 8.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Recusa no startup / "Context limit: 2048 tokens" | O servidor serve janela pequena ou não reporta | Aumentar o contexto no servidor; usar `model.context_length`/`model.ollama_num_ctx` | Startup; `ollama ps`; `/props` (`n_ctx`) |
| Tool call sai como JSON em texto | Tool calling desligado no servidor | `--jinja`, `--enable-auto-tool-choice --tool-call-parser hermes`, `--tool-call-parser qwen` | `/props` com `chat_template`; `ollama show <m>` |
| Resposta cortada no meio | Cap de saída do servidor ou contexto esgotado | `--default-max-tokens`; `context_length`/compressão | Log do servidor |
| Aviso "Repetition Detected" | Modelo em loop | Trocar o modelo ou o servidor | Notificação no chat |
| Resposta vazia (tudo em `reasoning`) | Reasoning parser do servidor | `extra_body.chat_template_kwargs.enable_thinking: false` ou `answer_in_reasoning: true` | Repetir o turno |
| Primeiro turno mudo por minutos | Prefill em CPU | `OLLAMA_KEEP_ALIVE=24h`, timeouts de 1800, `hermes prompt-size` | `ollama ps` (camadas na GPU) |
| 401/"re-authentication required" | Refresh token revogado e posto em quarentena | `hermes auth add <prov>` (ex.: `nous`, `xai-oauth`) | `hermes doctor`, `hermes auth status nous` |
| 403 depois de login xAI que deu certo | xAI bloqueia esse tier no OAuth | `XAI_API_KEY` + `hermes config set model.provider xai` | Testar a inferência |
| Fallback não dispara | Entrada sem `model`, job pinado, 429 em auxiliar explícito | Corrigir o YAML | `hermes fallback check --live --json` |

### 8.6 Onde está o detalhe
Anexo `anexos/07-provedores-e-modelos.md`: §1.5 (contexto), §2.7–2.10 (locais, fallback, OAuth SSH), §3.1 (tabela de provedores), §5 (diagnóstico completo), §7 (contradições).
Docs: `integrations/providers.md`, `user-guide/features/fallback-providers.md`, `user-guide/configuring-models.md`, `guides/oauth-over-ssh.md`, `guides/local-ollama-setup.md`.

## 9. Gateway e mensageria (Telegram, WhatsApp, e-mail, webhooks)

### 9.1 Essencial
- O gateway é **um único processo**: conecta todas as plataformas, roda o cron (tick de 60 s) e guarda as sessões; agentes são threads dentro dele.
- Cada chat tem a sua sessão, e cada tópico do Telegram é uma sessão separada. **Não existe mais reset automático** por inatividade nem diário: o core ignora o bloco `session_reset` (`hermes doctor` avisa). Para nova conversa, use `/new` ou `/reset`. Para reset por tempo, instale o plugin `hermes plugins install hermes-session-reset-policy` (doc: user-guide/messaging/index.md).
- **Deny por padrão.** Só entra quem está na allowlist (`<PLATAFORMA>_ALLOWED_USERS`, `GATEWAY_ALLOWED_USERS`), quem foi pareado, ou quando um switch "allow all" está ligado (`GATEWAY_ALLOW_ALL_USERS`, `*_ALLOW_ALL_USERS`, `*` na lista).
- Pareamento: desconhecido recebe código (1 h); aprove com `hermes pairing approve <plataforma> <CODE>`, sem restart. `unauthorized_dm_behavior`: `pair` (default), `ignore`, `decline` (só e-mail, onde pareamento é opt-in).
- Admin/usuário gateia só slash commands; fica **desligado** sem `allow_admin_from` no escopo (DM ou grupo).
- `platforms.<p>.enabled: false` vence credenciais no `.env`; sem a chave, credencial presente = adapter sobe.
- Mensagem com agente ocupado **redireciona** o turno (`interrupt`); alternativas `queue`/`steer`; `/stop` é parada dura.
- Circuit breaker: falhas repetidas auto-pausam a plataforma; **não retoma sozinho** → `/platform resume <name>`.
- Watchdog interno: se o event loop travar, o gateway sai com código `75` para o supervisor reiniciar. `kill -USR2 <pid>` grava as stacks em `~/.hermes/logs/gateway_faulthandler.log`.

### 9.2 Caminho recomendado (homelab)
1. Configure: `hermes gateway setup` (ou `~/.hermes/.env`).
2. Teste em foreground: `hermes gateway` (log `[Gateway] Telegram adapter connected`).
3. Instale o serviço. Há três casos:
   - **Bare-metal, user service:** `hermes gateway install` e depois `sudo loginctl enable-linger $USER`. Sem linger, o serviço morre no logout. Com linger, `hermes update` consegue reiniciar o gateway sem root.
   - **Bare-metal, serviço de sistema (sobe no boot):** `sudo hermes gateway install --system`. Cada restart passa a exigir sudo.
   - **Docker:** user service é recusado. Rode `hermes gateway run` como processo principal do contêiner, com restart policy. Se o contêiner tiver systemd como PID 1, use `sudo hermes gateway install --system --run-as-user <user>`.
4. Verifique: `hermes gateway status [--system]`; `journalctl --user -u hermes-gateway -f` (sistema: sem `--user`).
5. **Telegram:**
   - No @BotFather: `/newbot` e guarde o token.
   - Para grupos: `/mybots` → Bot Settings → Group Privacy → **Turn off**, depois **remova e re-adicione** o bot em cada grupo. A alternativa é promover o bot a admin.
   - Pegue seu ID numérico com @userinfobot.
   - No `.env`: `TELEGRAM_BOT_TOKEN=…` e `TELEGRAM_ALLOWED_USERS=<id>`. Em seguida, `hermes gateway restart`.
   - Grupos: autorize o chat com `TELEGRAM_GROUP_ALLOWED_CHATS=-100…` e use `telegram.require_mention: true`.
   - Verifique com `/whoami` no chat.
6. **Telegram, polling ou webhook:** o polling é o default e não precisa de porta aberta. O webhook só se justifica em nuvem com auto-wake e exige `TELEGRAM_WEBHOOK_URL` + `TELEGRAM_WEBHOOK_SECRET` (sem o secret o gateway não inicia). A porta local é `TELEGRAM_WEBHOOK_PORT` (`8443`).
7. **Telegram, arquivos acima de 20 MB:**
   - Suba o servidor Bot API local (`aiogram/telegram-bot-api` com `TELEGRAM_LOCAL=1`) em `127.0.0.1:8081`.
   - Rode uma única vez `curl "https://api.telegram.org/bot<TOKEN>/logOut"`.
   - Em `platforms.telegram.extra`, defina `base_url`, `base_file_url` e `local_mode: true`.
   - Verifique com `grep -E "Using custom Telegram base_url|Using Telegram local_mode" ~/.hermes/logs/gateway.log`.
8. **WhatsApp pela bridge Baileys** (precisa de Node v20+ e de um número dedicado):
   - Pareie com `hermes whatsapp` (QR em Linked Devices).
   - No `.env`: `WHATSAPP_ENABLED=true`, `WHATSAPP_MODE=bot` e `WHATSAPP_ALLOWED_USERS=5511…` (sem `+`).
   - Grupos dependem de `whatsapp.group_policy` (default `pairing`, que não deixa passar nada de grupo).
9. **WhatsApp pela Cloud API** (precisa de conta Meta Business e de HTTPS público):
   - Configure com `hermes whatsapp-cloud`.
   - Exponha o webhook com `cloudflared tunnel --url http://localhost:8090`.
   - No painel da Meta, a callback é `https://…/whatsapp/webhook` e é preciso assinar o campo `messages`.
   - Verifique com `curl "$TUNNEL/health"`.
10. **E-mail:**
    - Use uma conta dedicada com app password.
    - No `.env`: `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, `EMAIL_IMAP_HOST`, `EMAIL_SMTP_HOST`, `EMAIL_ALLOWED_USERS` e `EMAIL_AUTHSERV_ID` (ex.: `mx.google.com`). O valor é o token antes do primeiro `;` do header `Authentication-Results` mais alto.
11. **Webhooks:**
    - No `.env`: `WEBHOOK_ENABLED=true` e `WEBHOOK_SECRET=…`.
    - Crie a rota com `hermes webhook subscribe <rota> --signature github …`. Não precisa de restart.
    - Verifique com `curl http://localhost:8644/health` e depois `hermes webhook test <rota>`.

### 9.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `TELEGRAM_ALLOWED_USERS` / `TELEGRAM_GROUP_ALLOWED_CHATS` | vazio = nega | sempre; grupo só pelo ID `-100…` |
| `telegram.require_mention` | unset = responde a tudo que vê | grupos compartilhados |
| `TELEGRAM_WEBHOOK_SECRET` | — | obrigatório se `TELEGRAM_WEBHOOK_URL` estiver definido |
| `platforms.telegram.extra.drop_pending_on_cold_boot` | `false` (responde à fila de até 24 h) | servidor que deve "começar limpo" |
| `allow_admin_from` / `user_allowed_commands` (em `…extra`) | unset = sem gating | bot com vários usuários ou clientes |
| `whatsapp.unauthorized_dm_behavior` | `pair` | `ignore` para número privado |
| `platforms.whatsapp.extra.bridge_port` | `3000` | vários profiles ou conflito de porta |
| `whatsapp.web_version` | automático | só em emergência, num loop de 405; remova depois |
| `WHATSAPP_CLOUD_APP_SECRET` | — | sem ele, todo inbound recebe 503 |
| `EMAIL_AUTHSERV_ID` | — | sem ele, todo e-mail que exige `From:` autenticado é descartado |
| `signature` (rota de webhook) | unset = aceita qualquer esquema | sempre fixe `github`/`gitlab`/`linear`/`generic` |
| `display.busy_input_mode` | `interrupt` | `queue` para não interromper turnos |
| `gateway.systemd_watchdog_seconds` | `0` | `120` + `hermes gateway install --force` |

### 9.4 Armadilhas
- **Um token de bot por gateway em execução.** Com dois pollers no mesmo token aparece o erro 409. Entre profiles do mesmo host aparece `duplicate_credential` ou `telegram-bot-token_lock`.
- Privacy mode do Telegram: Telegram guarda a configuração que valia quando o bot entrou no grupo. Sem remover e re-adicionar o bot, ele continua surdo no grupo.
- Nunca adicione um drop-in `ExecStopPost=/bin/kill -9 $MAINPID`: ele causa loop infinito de restart, com flood de avisos no Telegram (doc: user-guide/messaging/index.md). `systemctl reload` não recarrega config; ele drena o gateway e o reinicia.
- Não mantenha user service e `--system` instalados ao mesmo tempo. Em contêiner com o home bind-montado, uma user unit faz um segundo gateway subir no mesmo token.
- Colisões de porta: as docs não avisam, mas os defaults documentados colidem. O signal-cli usa `127.0.0.1:8080` e o webhook de SMS também usa `8080`. O Open WebUI publica `3000` no host e a bridge do WhatsApp também usa `3000`. Portas das demais plataformas: API `8642`, webhooks `8644`, WhatsApp Cloud `8090`, Bot API local `8081` (nunca exponha publicamente).
- Baileys é uma API não oficial e pode levar a ban do número. **O erro 405 não é logout**: não re-pareie; rode `hermes update` ou fixe `whatsapp.web_version`. A pasta `~/.hermes/platforms/whatsapp/session` dá acesso total à conta.
- WhatsApp Cloud: token temporário vale 24 h (use System User); fora da janela de 24 h → `131047`; só DMs.
- Terminal em Docker: `MEDIA:/path` precisa existir no **host** do gateway (monte em `terminal.docker_volumes`).
- `.env` só vale após restart; pareamento, allowlists do Telegram no `config.yaml` e subscriptions de webhook valem sem restart. Docs contradizem para allowlist no `.env` (tutorial: reiniciar · telegram.md: só fala de `config.yaml`); teste com `/whoami`.

### 9.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Bot responde "unauthorized" | ID fora da allowlist | adicionar o ID ou parear | `/whoami`; `hermes pairing list` |
| Funciona em DM mas não no grupo | privacy mode, falta de rejoin, chat não autorizado ou `require_mention` | conferir esses quatro pontos em ordem | mandar mensagem com `@bot` no grupo |
| `Telegram polling conflict` (409) | outro processo usa o mesmo token | parar o outro; `hermes gateway restart` | `hermes status` (`token_in_use_elsewhere`) |
| Serviço some após o logout | user service sem linger | `sudo loginctl enable-linger $USER` | `hermes gateway status` |
| Plataforma em `paused-by-breaker` | upstream instável | esperar o upstream voltar; `/platform resume <name>` | `/platform list`; procurar `circuit breaker` no log |
| `⚠ Gateway heartbeat stale` / `degraded` | event loop travado | `hermes gateway restart` | `kill -USR2 <pid>` e ler o dump |
| `bridge.log` repete 405 | WhatsApp recusou a build do WhatsApp Web | `hermes update` ou `whatsapp.web_version` | `/health` da bridge (`versionRefusals`) |
| WhatsApp "Bad MAC" `[só main]` | sessão não decripta mais | `hermes whatsapp` (re-parear) | `/health` mostra `healthy: false` |
| Webhook devolve 404 | rota inexistente **ou** assinatura inválida/não fixada | conferir o secret e o header | procurar `Invalid signature` / `is pinned to signature` no log |
| E-mail ignorado | `EMAIL_AUTHSERV_ID` ausente ou errado | fixar o id do header mais alto | procurar `authserv-id is not configured` no log |

### 9.6 Onde está o detalhe
- Anexo `anexos/08-gateway-e-mensageria.md`: §1 (modelo mental), §2 (procedimentos por plataforma), §3 (tabelas completas e portas), §5 (diagnóstico), §7 (contradições).
- Docs: `website/docs/user-guide/messaging/{index,telegram,whatsapp,whatsapp-cloud,webhooks,email,signal,sms,ntfy,homeassistant,open-webui}.md`, `website/docs/guides/team-telegram-assistant.md`.

## 10. Operação do gateway (multiplexação, restart, recuperação, monitoramento)

### 10.1 Essencial
- **Um gateway por host.** `gateway.multiplex_profiles` vem ligado por padrão. O gateway do perfil default atende todos os perfis de `profiles/` (cada um com seu `.env`, config e allowlists). `false` foi aposentado.
- Chave não definida: preflight no boot (≥2 perfis, sem gateway próprio em secundário, sem token duplicado). Se falhar, serve só o default e avisa em `hermes gateway status`.
- **Perfil nomeado não ganha gateway próprio:** `hermes -p X gateway install|start|run` recusa com **exit 78**. Saídas: `gateway.standalone: true` (temporário) ou `--force` (só frota em usuários UNIX distintos ou `HERMES_HOME` fora de `profiles/`).
- **Códigos de saída e o supervisor:**
  - `75` (`EX_TEMPFAIL`): outro processo já atende o perfil. O supervisor reinicia após atraso e assume quando o host sair (loop esperado).
  - `78` (`EX_CONFIG`): erro permanente (ex.: lock de token de outro processo vivo, nenhum adapter conectado). O unit gerado tem `RestartPreventExitStatus=78`: não reiniciar.
- Sob multiplexação, `hermes -p X gateway stop` estaciona o perfil (grava `gateway.parked`) e `start` o volta a atender. O host re-escaneia `profiles/` a cada 30 s. `hermes gateway stop` no default derruba todos os perfis.
- HTTP de secundários entra no listener do default via `/p/<profile>/...`, com o `API_SERVER_KEY` do perfil.
- **Restart/drain:** turnos que estouram o drain ficam marcados `resume_pending` e retomam sozinhos no boot. O marcador `.clean_shutdown` evita a recuperação de crash. O valor do timeout de drain não está documentado.
- **Crash:**
  - Resposta já gravada mas não entregue: sai uma vez, como "Recovered reply".
  - Turno sem resposta: `resume_pending`, com retomada única.
  - Na fila durável, um turno `started` vira `unknown`, não é reexecutado e **pausa a fila da sessão** até `/discard <admission_id>` ou `/reset`.
  - Sessão ativa em 3 ou mais restarts seguidos é suspensa e começa limpa (`{HERMES_HOME}/restart_counts.json`).
- Conversas **não expiram** por ociosidade/horário; só `/new`, `/reset`, `/stop`.
- **Cache de agentes:** LRU por sessão, com 128 entradas e TTL ocioso de 1 h. Acima de `memory_high_mb` (memória anônima/cgroup), descarta LRU + `malloc_trim`, poupando turno ativo e MRU. Descarte não encerra a conversa: o próximo turno recarrega a transcrição.
- Logs: `~/.hermes/logs/gateway.log` e `gateway.error.log`; perfil nomeado em `~/.hermes/profiles/<n>/logs/`.
- Autorização: sem allowlist e sem allow-all, **todos são negados** (o bot conecta e fica mudo).

### 10.2 Caminho recomendado (homelab)
1. Instale e inicie **só o host**, a partir do perfil default: `hermes gateway install` (systemd user) ou `sudo hermes gateway install --system`. Verifique com `hermes gateway status`.
2. No systemd user, mantenha os serviços vivos após logout: `sudo loginctl enable-linger "$USER"`.
3. Fixe a multiplexação: `hermes config set gateway.multiplex_profiles true && hermes gateway restart`. Verifique com `hermes status --full` (deve mostrar `Serves: ...`) e `hermes -p <n> gateway status` ("running via the default-profile multiplexer").
4. Dê a cada perfil **seu próprio** token de bot, no `.env` do perfil. Para auditar duplicatas: `grep -H 'TELEGRAM_BOT_TOKEN\|DISCORD_BOT_TOKEN' ~/.hermes/.env ~/.hermes/profiles/*/.env`.
5. Frota antiga com um gateway por perfil: `hermes gateway migrate --multiplex --dry-run`, depois `hermes gateway migrate --multiplex`. Transacional; rodar de novo retoma.
6. Depois de editar `.env` ou `config.yaml`: `hermes gateway restart`.
7. Saúde: `hermes doctor` (`hermes -p <n> doctor` para um perfil), `hermes logs -f` e `hermes -p <n> cron status`.
8. Monitoramento OTLP (opcional): `monitoring.gateway_health_export.enabled: true` e `monitoring.export.otlp.{enabled,endpoint}`. Verifique com `hermes monitoring status`. Se o coletor cair, o gateway segue normal.

### 10.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `gateway.multiplex_profiles` / `GATEWAY_MULTIPLEX_PROFILES` | não definido (ligado no boot se o preflight passar) | Fixe `true` para tirar o preflight do caminho |
| `gateway.standalone` | — | Ponte temporária p/ perfil com processo próprio |
| `gateway.auto_multiplex_migration` | `true` | `false` impede o `hermes update` de juntar a frota sozinho |
| `agent.gateway_timeout` | `1800` | Turnos longos (ferramentas pesadas) |
| `agent.agent_cache.memory_high_mb` | `auto` | Fixe um número em host sem cgroup; `0`/`off` desliga |
| `agent.agent_cache.max_size` / `idle_ttl_secs` | `128` / `3600` | Reduza quando a RAM aperta |
| `agent.agent_cache.protect_recent` | `8` | Número de sessões MRU que o passe de pressão nunca descarta |
| `group_sessions_per_user` / `thread_sessions_per_user` | `true` / `false` | Contexto compartilhado em grupo/thread |
| `session_store_max_age_days` | `90` | Poda de entradas de roteamento (não apaga transcrição) |
| `API_SERVER_PORT` | `8642` | Só para gateway standalone com API própria (evita conflito de porta) |
| `discord.websocket_event_max_silence_seconds` | `14400` | `0` desliga só esta checagem |
| `MATRIX_E2EE_MODE` | `off` | `optional`/`required` |

### 10.4 Armadilhas
- Mesmo token em dois perfis: o adapter do secundário fica `fatal / duplicate_credential` e só aquele bot fica mudo, sem derrubar o gateway.
- Um unit por perfil instalado num host multiplexado entra em loop de exit 75, sem erro visível. Remova com `hermes gateway migrate --multiplex`.
- Docs contradizem:
  - Quick start de `multi-profile-gateways.md` (um serviço por perfil) vs "No new per-profile gateways" (exit 78).
  - `stop` num secundário: estaciona (`multi-profile-gateways.md`) vs exit 78 (`gateway-internals.md`). Teste: `hermes -p <n> gateway stop` + `hermes -p <n> gateway status`.
- Diagrama de `gateway-session-lifecycle.md` ainda mostra reset idle/daily (removido, segundo o texto).
- Sem `memory_high_mb` adequado, o RSS cresce até o cgroup estrangular e o SIGTERM não grava a tempo (doc: developer-guide/gateway-session-lifecycle.md).
- Discord: sem **Message Content Intent**, o Discord recusa a conexão e o bot fica offline. Sem `DISCORD_ALLOWED_USERS` (ou `_ROLES` / `_CHANNELS`), conecta e nega todos.
- Slack: sem os eventos `message.channels`/`message.groups` só funciona em DM. Sem a Messages Tab, DMs ficam bloqueadas. Qualquer mudança de escopo ou evento exige **reinstalar** o app.
- Matrix: relógio adiantado descarta toda mensagem. Apagar `crypto.db` quebra a identidade E2EE (solução: novo access token).
- Docs contradizem: Matrix sem `MATRIX_ALLOWED_USERS` aceitaria qualquer remetente (`matrix.md`) vs negar por padrão (`gateway-internals.md`). Defina sempre a allowlist.

### 10.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| "Profile 'X' does not get a gateway of its own" (78) | multiplexação | Use o host default; `gateway.standalone: true` ou `--force` só em caso de fronteira real | `hermes -p X gateway status` |
| Gateway sai 78 e o systemd não reinicia | lock de token preso por outro processo | Parar o outro processo ou remover o token duplicado | `hermes gateway status` |
| Um bot mudo, os outros OK | `duplicate_credential` | Token próprio por perfil ou `gateway.profile_routes` | status do adapter |
| Sessão não responde após crash | turno `unknown` pausou a fila | `/discard <admission_id>` ou `/reset` | usuário recebe aviso de pausa |
| Sessão "esquecida" após vários restarts | suspensão por stuck-loop (3+) | Investigar o crash loop | `restart_counts.json` |
| `status` diz `not running` mas o processo está vivo | PID velho | `kill -TERM $(cat ~/.hermes/profiles/<p>/gateway.pid)`, depois `start` | `hermes gateway status` |
| RSS sobe sem parar | transcrições quentes no cache | Ajustar `memory_high_mb` / `max_size` | métrica `hermes.gateway.memory_pressure` |
| Bot Discord offline, log cita intents | Message Content Intent desligado | Ligar no Portal + `hermes gateway restart` | `gateway.log` |
| Matrix "could not decrypt event" | identidade/libolm | Novo token, apagar `crypto.db`, `MATRIX_RECOVERY_KEY` | log `cross-signing verified via recovery key` |
| Proxy mode não alcança o host | API server inacessível | `API_SERVER_HOST`/`KEY` | `curl http://<host>:8642/health` |

### 10.6 Onde está o detalhe
- Anexo `anexos/09-gateway-operacao.md`: §1.7–1.8 (restart e arquivos de estado), §3 (tabelas completas Discord/Slack/Matrix e demais plataformas), §7 (contradições).
- Docs: `user-guide/multi-profile-gateways.md`, `developer-guide/gateway-session-lifecycle.md`, `developer-guide/gateway-monitoring.md`, `developer-guide/gateway-internals.md`, `user-guide/messaging/{discord,slack,matrix}.md`.
- `/health` é do API server (`8642`); endpoint de scrape de métricas do gateway: não documentado (só push OTLP).

## 11. Sessões, memória e contexto

### 11.1 Essencial
- Cada perfil tem um SQLite único: `$HERMES_HOME/state.db` (`~/.hermes/state.db`; perfil nomeado `~/.hermes/profiles/<name>/state.db`) em WAL, com `state.db-wal` e `state.db-shm` ao lado. **Os três são uma imagem só.** O gateway do perfil é o único escritor canônico; CLI, TUI, Desktop, cron e API são clientes via `/api/ws`.
- `~/.hermes/sessions/sessions.json` é só espelho legado do roteamento (`gateway.write_sessions_json`); a lista real é o `state.db`.
- Sessões do gateway **nunca expiram** sozinhas (nem por restart/reboot); só `/new` ou `/reset`. `session_reset.*` é ignorado (vira plugin `hermes-session-reset-policy`).
- System prompt = tiers `stable` (SOUL.md, guidance) → `context` (`.hermes.md`/`AGENTS.md`/`CLAUDE.md`/`.cursorrules`, 1º que existir) → `volatile` (memória, `USER.md`, provider externo, timestamp, cwd). A sessão reenvia **os mesmos bytes do 1º turno** (cache): mudar `SOUL.md`, skills ou `AGENTS.md` não afeta sessões abertas, nem com restart do gateway.
- Memória embutida: `~/.hermes/memories/MEMORY.md` (2.200 chars) e `USER.md` (1.375 chars). Snapshot congelado no início da sessão; escrita vai ao disco na hora mas só entra no prompt na próxima sessão/reconstrução. Sem auto-compactação: estouro = erro da tool `memory`.
- Memória só "paga" em fronteiras de sessão; chat de gateway eterno quase nunca relê memória nem usa `session_search`.
- Provider externo (Honcho, Hindsight, Mem0, Supermemory, OpenViking, Holographic…): **só um** ativo, escolhido por `memory.provider`; é aditivo à memória embutida. `plugins.enabled` não ativa provider.
- Compressão em duas camadas: compressor do agente (default `threshold: 0.50` da janela do modelo **principal**; docs: piso 0,75 abaixo de 512K) e *session hygiene* do gateway (fixo 85%, pré-agente). Default `in_place: true`: mesmo session id, linhas antigas viram `active=0` (não apagadas).
- `state.db` guarda transcrição, tool output e raciocínio em texto claro; compressão **não** é delete de privacidade. `session_search` lê todo o store do perfil, sem separar usuários.

### 11.2 Caminho recomendado (homelab)
1. Confirmar store e perfil: `hermes sessions stats` (mostra tamanho do DB).
2. Não pôr `state.db` em virtiofs/9p (WAL é recusado lá) nem compartilhar o volume com outro container/VM: a detecção de processos é local. (doc: user-guide/sessions.md)
3. Backup: nunca `cp state.db` sozinho. Use `hermes backup` (snapshots em `state-snapshots/`) com tudo parado, ou `hermes sessions export backup.jsonl --redact` para exportação lógica. Detalhes de `hermes backup`: não documentado aqui.
4. Retenção (off por default): `hermes config set sessions.auto_prune true` (+ `sessions.retention_days`, default 90). Disco já cheio: `hermes sessions prune --older-than 30 --dry-run`, depois `hermes sessions optimize` (devolve espaço; recusa com outro processo segurando o DB).
5. Após editar `SOUL.md`/skills/`AGENTS.md`: `hermes sessions refresh-prompts` (`--session <id>` para uma); custa um cache miss, sem restart.
6. Recuperar "another Hermes process still holds an old copy of the session database's write-ahead log": `hermes gateway stop`, fechar Desktop/`hermes dashboard --stop`/cron → `hermes doctor` até não listar `PID N (command)` → subir um processo só.
7. Corrupção (`database disk image is malformed`): `hermes gateway stop` → `hermes sessions recover --source ~/.hermes/state.db --inspect-only` → se recuperável `hermes sessions recover --source ~/.hermes/state.db --output ~/recovered-state.db`, ou restaurar o snapshot mais novo de `state-snapshots/`.
8. FTS/estrutura: `hermes sessions repair --check-only` → `hermes sessions repair` (cria backup). Verificar: `sqlite3 ~/.hermes/state.db "SELECT key,value FROM state_meta WHERE key='fts_stale';"` vazio e `SELECT COUNT(*)` de `sessions`/`messages` sem queda.
9. Memória: `cat ~/.hermes/memories/MEMORY.md` após pedir "use a tool `memory` para salvar…". Em bot compartilhado/família, considere `memory.write_approval: true` (revisão via `/memory pending`, `/memory approve all`).
10. Provider externo: `hermes plugins install <nome>` → `hermes memory setup` → verificar `hermes memory status` e `hermes plugins list`.
11. Modelo de resumo: em `auxiliary.compression` use modelo com janela ≥ à do principal.

### 11.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `sessions.auto_prune` / `sessions.retention_days` | `false` / `90` | Ligar em gateway+cron 24/7 (DB cresce sem limite; multi-GB relatado) |
| `sessions.max_resume_messages` | `20000` | Resume recusado com erro `4130` |
| `database.journal_mode` | WAL | Só vale para DB novo; converter com `hermes sessions set-journal-mode` (tudo parado) |
| `group_sessions_per_user` | `true` | `false` = um contexto compartilhado por sala |
| `memory.memory_char_limit` / `memory.user_char_limit` | `2200` / `1375` | Memória vive cheia |
| `memory.write_approval` | `false` | Evitar que review em background grave suposições |
| `memory.provider` | (nenhum) | Ativar provider externo (um só) |
| `compression.threshold` / `compression.threshold_tokens` | `0.50` / `null` | Modelos locais de janela pequena ou overflow |
| `compression.in_place` | `true` | `false` = legado com `parent_session_id` e títulos `#N` |
| `compression.micro_compact` | `false` | Opt-in; quebra o cache a cada passada |
| `auxiliary.compression.model` / `provider` | `null` / `auto` | Resumo ruim ou lento |
| `context_file_max_chars` | dinâmico (20.000–500.000) | `AGENTS.md` truncado |

### 11.4 Armadilhas
- **Nunca** apagar `state.db-wal`/`state.db-shm` (contém conversas confirmadas) nem rodar `hermes doctor --fix` com processos de pé; não pedir ao agente para consertar o DB. (doc: user-guide/session-storage-recovery.md)
- Docs contradizem: `user-guide/sessions.md` sugere `cp ~/.hermes/state.db ~/.hermes/state.db.bak` antes de `repair-routing`; `session-storage-recovery.md` proíbe copiar `state.db` sozinho. Prefira `hermes backup` com tudo parado.
- Modelo de resumo com janela **menor** que o principal: erro de contexto engolido, meio da conversa descartado **sem resumo** (causa nº 1 de compaction ruim). (doc: developer-guide/context-compression-and-caching.md)
- `hermes sessions prune` com **qualquer** filtro perde o default de 90 dias (`--source cron` = todas as idades). Use `--dry-run`.
- `/model`, fallback ou rotação de credencial zeram o cache; diferenças de config ao retomar sessão também.
- Docs contradizem: `use-soul-with-hermes.md` diz "restart Hermes"; `sessions.md` diz que restart não muda sessão aberta → use `refresh-prompts` ou `/new`.
- Docs contradizem sobre o piso de 0,75 (tabela) vs exemplos calculados a 50%. Verifique `tokens_before` na linha `context compression attempt telemetry` do log.
- `session_search` deixa qualquer usuário permitido do bot ler conversas de outros; perfis no mesmo host não são isolados. Privacidade real = instância separada (outro usuário do SO/container). (doc: user-guide/sessions.md)

### 11.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| "Disse que salvou" e esqueceu | Tool `memory` não chamada (modelo pequeno), staging, perfil errado, snapshot congelado | Pedir explícito; `/memory approve all`; conferir `-p`; `/new` | `cat ~/.hermes/memories/MEMORY.md` |
| Mudança em SOUL/AGENTS.md ignorada | Prompt armazenado por sessão | `hermes sessions refresh-prompts` | Próximo turno reconstrói |
| Erro da tool `memory` ao gravar | Limite de chars / substring ambígua / `target` ausente | Batch `operations` removendo + adicionando | `usage` e `closest_entries` no erro |
| `database is locked`, turno `session_persistence_failed:locked` | Outro processo com lock de escrita | Parar o processo | `~/.hermes/logs/errors.log`: `holds WAL write lock` |
| Mensagem "old copy of … write-ahead log" | Store reescrito sob escritor vivo | Passo 6 | `hermes doctor` sem holders |
| `malformed` / `file is not a database` | Corrupção; handle em quarentena (`StoreQuarantined`) | Passo 7 | `--inspect-only` |
| Overflow / compressão em loop | Cooldown armado, overload do resumidor, tail ≥ gatilho | `/compress`; trocar `auxiliary.compression`; ajustar `threshold_tokens` | `commit_status`/`failure_class` na telemetria |
| Sessão não retoma após crash | Turno `unknown` bloqueando | `hermes sessions discard <id> --yes` | `hermes chat --resume <id>` |

### 11.6 Onde está o detalhe
Anexo `anexos/10-sessoes-memoria-contexto.md` §1, §2.6 (recuperação), §3 (tabelas), §6 (segurança), §7 (contradições).
Docs (`website/docs/`): `user-guide/sessions.md`, `user-guide/session-storage-recovery.md`, `developer-guide/state-db-recovery.md`, `developer-guide/context-compression-and-caching.md`, `user-guide/features/memory.md`, `user-guide/features/memory-providers.md`.

## 12. Tools, MCP, skills e Google Workspace

### 12.1 Essencial
- Cada tool pertence a um único toolset. Plataforma = preset (`hermes-cli`, `hermes-telegram`, `hermes-whatsapp`…). Telegram, WhatsApp, Slack, Signal, Matrix, e-mail e cron usam o **mesmo** conjunto do `hermes-cli`. `hermes-webhook` só tem `web_search`, `web_extract`, `vision_analyze` e `clarify`.
- Tool sem credencial (`check_fn`) some em silêncio: `web_*` precisa de `EXA_API_KEY`/`FIRECRAWL_API_KEY`/… ou `web.backend: nous`; `x_search` precisa de `XAI_API_KEY`. `video`, `video_gen`, `x_search` e `kanban` são opt-in; `all`/`*` não liga `kanban`.
- O conjunto de tools fica congelado na sessão. Credencial nova só vale após `/reload mcp`, `/new` ou compactação.
- Depois que `hermes tools` grava o provider (`web.backend`, `image_gen.provider`…), é ele que decide a rota: pôr uma key no `.env` não muda nada.
- Tool Search vem ligado por default (`enabled: auto`). Com qualquer tool deferida (MCP, plugin ou a lista curada `defer`), os schemas viram `tool_search`/`tool_describe`/`tool_call`. Custa um round trip extra e depende do modelo saber buscar; `off` com poucos tools ou modelo fraco.
- MCP é configurado em `mcp_servers` do `config.yaml`. stdio usa `command`/`args`/`env` e recebe só o `env` explícito mais um baseline seguro. HTTP usa `url`/`headers` ou `auth: oauth`. Cada servidor vira o toolset `mcp-<server>`.
- Prefixo das tools MCP — docs contradizem: `mcp_<srv>_<tool>` (mcp.md) vs `mcp__<srv>__<tool>` (mcp-config-reference). Confira na máquina com `hermes mcp test <srv>`. Em `include`/`exclude`, use sempre o nome **original** da tool.
- Tokens OAuth de MCP ficam em `~/.hermes/mcp-tokens/<server>.json` (0600); num perfil nomeado, em `~/.hermes/profiles/<name>/mcp-tokens/`. Bearer de `hermes mcp add` vai para `~/.hermes/.env` como `MCP_<NAME>_API_KEY`, e o `config.yaml` guarda só `${VAR}`.
- Servidor que falha fica **parked**: as tools somem, há uma nova tentativa após 5 min e o intervalo dobra até 1 h.
  - Header 401/403 não é re-tentado até o token mudar.
  - O gateway relê o `config.yaml` em cerca de 1 min.
- Na v0.23.6 existe catálogo MCP (`hermes mcp`, `hermes mcp catalog`, `hermes mcp install <name>`, que rodam manifestos). No main o catálogo foi removido e ficam só os servidores via `hermes mcp add`.
- Skills ficam em `~/.hermes/skills/<cat>/<skill>/SKILL.md` e carregam em 3 níveis: `skills_list` → `skill_view` → arquivos de referência. Toda skill vira `/nome`.
  - Precedência entre diretórios: project → local → `skills.create_dir` → `skills.external_dirs`.
  - O agente cria e edita skills com `skill_manage`.
- Instalação pelo hub passa por scanner com níveis `builtin` > `official` > `trusted` > `community`. `--force` nunca passa um veredito `dangerous`.
- Google Workspace é uma skill bundled, não MCP: OAuth próprio, cliente Desktop, token por perfil em `$HERMES_HOME`. Se o `gws` estiver instalado, a skill usa o mesmo token.

### 12.2 Caminho recomendado (homelab)
1. Revisar tools por plataforma: `hermes tools` (TUI, grava no `config.yaml`). Na sessão: `/tools list` e `/tools disable browser`. Desligar um toolset inteiro: `agent.disabled_toolsets: [browser]`. Verificar com `hermes status --full` (rotas do Tool Gateway) e `/tools list`.
2. MCP HTTP com bearer: `hermes mcp add <srv> --url https://host/mcp --auth header`, ou sem `--auth` e responder "sim" à pergunta. O token é salvo como `MCP_<SRV>_API_KEY`.
3. MCP stdio: `hermes mcp add <srv> --command npx --env KEY=VAL --args -y <pkg> <dir>`. O `--args` tem de ser a **última** opção.
4. Filtrar já: responda `select` à pergunta `Enable all N tools? [Y/n/select]`, ou use depois `hermes mcp configure <srv>`. Para APIs enormes: `tools.exclude: ["*_radar_*"]`.
5. Testar: `hermes mcp test <srv>`. Exit `0` = ok, `1` = falhou, `3` = não está no config. Depois `/reload mcp`. Resumo em `agent.log`.
6. OAuth headless:
   - `hermes mcp login <srv>` num terminal novo; espera 5 min, ajustável com `oauth.timeout`.
   - Saídas para o callback: colar a URL de redirect (paste-back), `--flow device`, `ssh -N -L <port>:127.0.0.1:<port> user@host`, ou `oauth.redirect_uri` atrás de proxy/Funnel com `oauth.redirect_port` fixo.
   - Re-autorizar: `hermes mcp reauth <srv>` ou `reauth --all`. No main virou alias de `login`.
7. Skills:
   - `hermes skills search <q>` e `hermes skills inspect <id>` antes de `hermes skills install <id>`.
   - Atualizações: `hermes skills check`, `hermes skills update`. Auditoria: `hermes skills audit`.
   - Habilitar/desabilitar por plataforma: `hermes skills`. Repo local: `hermes skills trust`.
   - Verificar: `hermes skills list`.
8. Google Workspace, sempre com o Python do Hermes: `GSETUP="python ${HERMES_HOME:-$HOME/.hermes}/skills/productivity/google-workspace/scripts/setup.py"`.
   1. No Console: habilitar as APIs Gmail, Calendar, Drive, Sheets, Docs e People. Criar *OAuth 2.0 Client ID* tipo **Desktop app**. Com o app em Testing, adicionar a conta em *Audience → Test users*.
   2. `$GSETUP --client-secret ~/client_secret.json` → grava `google_client_secret.json`.
   3. `$GSETUP --auth-url` → imprime a URL. O redirect é `http://localhost:1` e vai "falhar" no browser; copie a URL inteira da barra de endereço.
   4. `$GSETUP --auth-code "<URL colada>"` → grava `google_token.json` (0600) e apaga `google_oauth_pending.json`.
   5. Verificar: `$GSETUP --check` (espera `AUTHENTICATED`) e `$GSETUP --check-live` (faz uma chamada real).
   6. Re-autorizar: `$GSETUP --revoke` e repetir os passos 3–4. Dependências faltando: `$GSETUP --install-deps` e reiniciar o Hermes.

### 12.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `tools.tool_search.enabled` | `auto` (= `on`) | `off` para modelo local fraco ou poucos tools |
| `tools.tool_search.defer` | lista curada | `[]` deixa tudo eager |
| `agent.disabled_toolsets` | — | cortar `browser`, `catalog` etc. |
| `platform_toolsets.<plat>` | preset `hermes-<plat>` | restringir MCP por plataforma (`no_mcp`, lista vazia) |
| `mcp_servers.<s>.tools.include` / `.exclude` | — | sempre em servidores sensíveis ou enormes; `include` vence |
| `mcp_servers.<s>.timeout` / `connect_timeout` | `300` / `60` s | servidor lento |
| `mcp_servers.<s>.enabled` | `true` | `false` desativa sem apagar |
| `mcp_servers.<s>.trust` | `full` | `untrusted` → v0.23.6: aprova só tools sem `readOnlyHint` · main: aprova toda chamada |
| `mcp_servers.<s>.sampling.enabled` | `true` | `false` em servidor não confiável |
| `mcp_servers.<s>.oauth.redirect_port` / `redirect_uri` / `flow` | aleatória / — / browser | headless e cliente sem DCR |
| `mcp.discovery_concurrency` | `4` | muitos servidores stdio |
| `terminal.env_passthrough` | — | `execute_code`/`terminal` precisam de uma env (por default são removidas as com KEY/TOKEN/SECRET…) |
| `skills.write_approval` | `false` | `true` para revisar o que o agente grava em skills |
| `skills.external_dirs` / `create_dir` | — / `~/.hermes/skills` | skills compartilhadas; dir externo **não** é read-only |

### 12.4 Armadilhas
- `SKILL.md` do Google vs `setup.py` (igual na v0.23.6 e no main): o `SKILL.md` manda usar `--services …`, `--format json`, `auth_url`, `fresh_auth_url` e `google_oauth_last_url.txt`, mas o script **não tem** nada disso e o argparse rejeita os flags. O script sempre pede os 8 escopos. Flags reais: `--check`, `--check-live`, `--client-secret`, `--auth-url`, `--auth-code`, `--revoke`, `--install-deps`.
- Google: os arquivos ficam no `$HERMES_HOME` **do perfil**. Rodar o setup em outro perfil ou com outro `HERMES_HOME` (ex.: dentro do container) gera outro token. Expiração do token com o app em "Testing": não documentada.
- Desmarcar escopos no consentimento dá `AUTHENTICATED (partial)`. Escopos de escrita novos exigem `--revoke` e nova autorização.
- Não edite o `config.yaml` para OAuth MCP com uma sessão aberta: o auto-reload espera só 30 s, curto demais para um login OAuth.
- Drive/Atlassian MCP rejeitam DCR: `tools/list` funciona, mas toda chamada dá timeout. Precisa de `oauth.client_id`/`client_secret` próprios.
- `${VAR}` ausente em `url`/`headers` faz o connect falhar de propósito. Num `env` stdio, a entrada é omitida.
- v0.23.6: `hermes mcp install` executa `bootstrap` do manifesto (git clone, `pip`/`npm install`), então leia o manifesto antes. No main o comando só imprime o `hermes mcp add` equivalente.
- Os comandos `/mcp`, `hermes mcp get`, `logout`, `enable` e `disable` são `[só main]`. Na v0.23.6 existem `test`, `login`, `reauth`, `configure`, `list` e `remove`.
- Na v0.23.6, marcar todas as tools no `select` não grava filtro. No main grava `tools.include` com tudo, e tools novas do servidor ficam fora.

### 12.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Tool built-in sumiu | sem key, `hermes tools` desligou ou é opt-in | configurar env/provider, `/reload mcp` | `/tools list`, `hermes status --full` |
| MCP não conecta | `npx`/`uvx` ausente, URL errada, auth | corrigir; `transport: sse` se der 400/405 | `hermes mcp test <s>`, `agent.log` |
| MCP parou após dias | refresh token morto (parked) | `hermes mcp login <s>` | `gateway.log`; tools voltam no próximo probe |
| Tools MCP faltando | filtro, `resources/prompts: false`, `enabled: false` | `hermes mcp configure <s>` | `hermes mcp test <s>` lista as tools |
| Skill não aparece | `platforms`, `requires_*`, sem trust, quarantine, nome ambíguo | `hermes skills trust`, path relativo | `hermes skills list` |
| Google `NOT_AUTHENTICATED` | sem token neste perfil | passos 2–4 | `$GSETUP --check` |
| `REFRESH_FAILED`/`TOKEN_REVOKED` | grant revogado ou expirado | `--auth-url` + `--auth-code` | `--check` |
| `OAUTH_CLIENT_DISABLED` | cliente ou conta desabilitados | novo cliente; não insistir | `--check-live` |
| `403 access_denied` / `Access Not Configured` | sem test user / API desligada | Audience → Test users / habilitar a API | refazer `--auth-url` |

### 12.6 Onde está o detalhe
Anexo `anexos/11-tools-mcp-skills.md`: §2.2–2.5 (MCP), §2.8 (Google), §3.2 (todas as chaves MCP), §7 (contradições).
Docs: `website/docs/user-guide/features/{mcp,tool-search,skills,code-execution}.md`, `website/docs/reference/{mcp-config-reference,toolsets-reference,tools-reference}.md`, `skills/productivity/google-workspace/SKILL.md` + `scripts/setup.py`.

## 13. Cron, delegação e hooks

### 13.1 Essencial
- **Quem dispara o cron é o gateway**: um ticker interno a cada 60 s carrega `~/.hermes/cron/jobs.json` e roda os jobs devidos. Um chat de CLI não dispara nada. `hermes cron tick` sem gateway no ar só roda jobs `--no-agent`; os jobs com agente ficam esperando o próximo tick depois de `hermes gateway start`.
- **Cada run é uma sessão `AIAgent` nova**: sem histórico (MEMORY.md carrega); o prompt precisa ser autocontido. O cwd é o do gateway, a menos que se use `--workdir`.
- **Modelo do job**: pin do job (`--model/--provider` ou `--pin`) → `cron.model` → modelo principal **no momento do disparo**. Um job fixado (pinado) **nunca** usa `fallback_providers`: se a rota cai, o run falha.
- **Toolsets**: plataforma `cron` em `hermes tools`, ou `enabled_toolsets` por job. Gerenciar cron de dentro do cron fica desligado (`cron.allow_agent_scheduling`).
- **Entrega**: o agente não envia mensagens; a resposta final vai para `deliver`. O default é `origin` em messaging, `local` na CLI e `inbox` em chat Desktop/Web. Um `telegram` nu usa `TELEGRAM_HOME_CHANNEL`; `telegram:<chat>:<thread>` vai para um tópico. Status de entrega é separado do run: `delivery_failed` vs `error`/`blocked_config`.
- **Garantias**: no máximo uma execução por ocorrência (registrada em `executions.db`), **sem** exactly-once de efeitos colaterais. Run interrompido vira `unknown` e nunca é re-executado. Ocorrência perdida dentro da graça (metade do período, entre 2 min e 2 h) roda atrasada (`late`); fora dela, o backlog vira **um** catch-up ou é pulado (`catch_up_missed: false`). One-shot com mais de 120 s de atraso é descartado.
- **Restart-safe**: sob systemd, cada job roda num `systemd-run --user --scope`. Sem sessão systemd de usuário (Docker, LXC, usuário sem linger), o cron **degrada em silêncio**: um restart do gateway mata o job em curso.
- **Aprovações**: em cron ninguém responde. `approvals.cron_mode` (default `deny`) bloqueia o comando perigoso e o agente precisa achar outro caminho; `approve` aprova tudo. Exceção pontual: adicionar o rule key em `command_allowlist` (doc: user-guide/security.md).
- **Delegação**: `delegate_task` cria filhos isolados (só recebem `goal` + `context`) que herdam toolsets, API key e credential pool do pai. Folhas não usam `delegate_task`, `clarify`, `memory`, `send_message` nem `cronjob_manage`. Não é durável: um restart deixa o filho `unknown`.
- **Stall monitor**: sempre ativo. Interrompe um filho sem progresso por 450 s (1200 s dentro de ferramenta) e devolve `status: "timeout"` ou `stalled`.
- **Hooks, 4 sistemas**: (1) **gateway** em `~/.hermes/hooks/<n>/HOOK.yaml`+`handler.py`, confiável só por estar no diretório, in-process, sem sandbox, ignora `HERMES_SAFE_MODE`, roda **só** no gateway (nunca em CLI nem cron); (2) **plugin** via `ctx.register_hook()`, exige `plugins.enabled`; (3) **shell** no `hooks:` do `config.yaml`, exige consentimento por `(event, command)`; (4) **outbound** em `hooks.outbound`, só notifica e não roda código local.

### 13.2 Caminho recomendado (homelab)
1. Gateway como serviço: `sudo hermes gateway install --system` (ou `hermes gateway install`). Verificar: `hermes cron status` (heartbeat, último tick).
2. Se for systemd sem linger: `sudo loginctl enable-linger <gateway-user>` e reiniciar o gateway. Em Docker/LXC sem sessão de usuário, decidir: aceitar a degradação ou `hermes config set cron.require_restart_safe_scope true` (aí o job é pulado e o erro registrado).
3. Fixar o modelo da frota: `hermes config set cron.model <modelo>` (jobs não-pinados mantêm o fallback).
4. Criar um canário pausado: `hermes cron create "0 7 * * *" "<prompt autocontido>" --name brief --deliver telegram --timezone <IANA> --paused`. Verificar: `hermes cron list`.
5. Testar: `hermes cron run brief`. Depois `hermes cron runs brief --limit 5` e `cat ~/.hermes/cron/output/<job_id>/*.md`. Ligar com `hermes cron resume brief`.
6. Saúde da frota: `hermes cron doctor` (exit `1` se houver achados) e `hermes cron incidents`. Parada global: `hermes pause` / `hermes resume`.
7. Delegação: em `config.yaml`, `delegation.model`/`delegation.provider` (modelo barato para os filhos), `delegation.child_timeout_seconds: 1800` para uso desassistido. Ao vivo: `tail -f ~/.hermes/cache/delegation/live/<id>/task-0.log`.
8. Shell hooks para gateway/cron: adicionar em `hooks:` e aprovar via `~/.hermes/shell-hooks-allowlist.json`, `HERMES_ACCEPT_HOOKS=1` ou `hooks_auto_accept: true`. Verificar: `hermes hooks list`, `hermes hooks test pre_tool_call --for-tool terminal`, `hermes hooks doctor`.

### 13.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `approvals.cron_mode` | `deny` | `approve` só se o job precisa de comando perigoso; prefira `command_allowlist` |
| `cron.model` / `cron.model_provider` | (não definido) | Desacoplar a frota do modelo do chat |
| `cron.catch_up_missed` | `true` | `false` para não rodar backlog depois de parada planejada; por job: `--catch-up`, `--grace-minutes` |
| `cron.require_restart_safe_scope` | degrada (não documentado como chave default) | `true` para falhar fechado sem scope systemd |
| `HERMES_CRON_TIMEOUT` | `600` s de inatividade (`0` = ilimitado) | Jobs com longos silêncios |
| `TELEGRAM_CRON_THREAD_ID` | — | Mandar todo o cron para um tópico do Telegram |
| `delegation.max_concurrent_children` | `10` | Batch maior que isso dá erro (não trunca) |
| `delegation.max_spawn_depth` | `1` | `2`+ multiplica agentes e custo |
| `delegation.max_iterations` | v0.23.6: `250` · main: `null` (ilimitado) | Cap de custo por filho |
| `delegation.child_timeout_seconds` | `0` (sem cap) | Cap de inatividade em delegação desassistida |
| `plugins.hook_callback_timeout` | `30` s | `pre_tool_call` que estoura falha **fechado** |
| `hooks_auto_accept` / `HERMES_ACCEPT_HOOKS` | `false` | Sem isso, gateway e cron não registram shell hooks novos |

### 13.4 Armadilhas
- Gateway parado = nenhum job com agente roda; `cron status` mostra `OVERDUE`. Para alertar *sobre* o próprio Hermes, use o cron do SO + `curl` para um webhook.
- Docker/service unit com outro `HOME`/`HERMES_HOME` lê outro `auth.json`/`.env` → `blocked_config` "provider credential missing", embora no shell funcione.
- Job pinado + provider fora do ar = falha (sem fallback). Despinar com `hermes cron edit <id> --unpin`.
- `[SILENT]` só silencia runs bem-sucedidos; uma resposta com outras palavras junto é entregue.
- Gateway hooks não veem cron nem CLI; shell hooks em gateway/cron nunca perguntam e ficam **não registrados** sem allowlist. A edição do script de shell hook não invalida o consentimento (a chave é a string do comando).
- `pre_gateway_dispatch` não tem timeout (callback travado retém a mensagem); um `fail_closed: true` quebrado bloqueia toda ferramenta que casa com o matcher.
- Cron não faz merge nem push para `main`/`master` com `cron_mode: deny` `[só main]` (seção ausente em v0.23.6; conferir com `hermes config get approvals.cron_mode`).
- Docs contradizem: `30m` é recorrente (cron.md) vs one-shot (cron-troubleshooting/cron-internals); "linguagem natural não suportada" (automate-with-cron) vs `daily at 7am` (cron.md); ISO "UTC" vs fuso do perfil. Tirar a dúvida: `hermes cron create … --paused` e conferir `hermes cron list`.

### 13.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Job nunca dispara | Gateway parado, código stale ou job pausado | `hermes gateway restart`; `hermes cron resume` | `hermes cron status`, `hermes cron doctor` |
| `blocked_config` | Chave, skill, alvo ou MCP faltando | Corrigir o config (o run seguinte limpa) | `hermes cron list` |
| Roda, nada chega | `[SILENT]`, alvo errado, bot sem admin no grupo | Corrigir `--deliver` / token | `delivery_failed: <reason>` em `hermes cron list` |
| Rodou 2× | Run manual é extra, catch-up, gateways duplicados | `--catch-up off`; matar duplicata | `hermes cron runs <id>` (`late`, `missed ×N`) |
| Horário errado | `timezone:` do perfil / relógio | `--timezone <IANA>` | `date`; `hermes cron list` |
| Comando negado no cron | `cron_mode: deny` | `command_allowlist` ou `approve` | saída em `~/.hermes/cron/output/<id>/` |
| Subagente timeout/stalled | Sem progresso por 450 s ou provider inacessível | Reduzir a tarefa; checar o provider | `/agents`; `~/.hermes/logs/subagent-timeout-*.log` |
| Hook não dispara | Arquivo faltando, sem restart, sem consentimento | Corrigir; `hermes gateway restart`; allowlist | log `[hooks] Skipping`; `hermes hooks doctor` |

### 13.6 Onde está o detalhe
Anexo `anexos/12-cron-delegacao-hooks.md` §1–§7.
Docs: `user-guide/features/cron.md`, `guides/cron-troubleshooting.md`, `guides/cron-script-only.md`, `developer-guide/cron-internals.md`, `user-guide/features/delegation.md`, `user-guide/features/hooks.md`, `user-guide/security.md` (`cron_mode`).

## 14. API server, dashboard/Webapp e plugins

### 14.1 Essencial
- O API server OpenAI-compatível roda **dentro do gateway** (`hermes gateway`), em `127.0.0.1:8642`, desligado até `API_SERVER_ENABLED=true`.
- `API_SERVER_KEY` é exigida até em loopback. Quem a tem usa o **toolset completo, incluindo terminal** = execução remota de código no host; também gerencia jobs, lê/apaga sessões e escolhe modelo/provider. (doc: user-guide/features/api-server.md)
- Endpoints: `/v1/chat/completions`, `/v1/responses`, `/v1/models` (nome do profile ou `hermes-agent`); próprios: `/v1/runs` (+`/events`, `/approval`, `/clarify`, `/steer`, `/stop`), `/api/sessions/*`, `/api/jobs/*`, `/v1/toolsets`, `/v1/capabilities`.
- Tools rodam **no servidor**; a resposta só relata tool calls já executadas. `system`/`instructions` do cliente somam-se ao prompt do Hermes.
- Continuidade: `X-Hermes-Session-Id` (transcript), `X-Hermes-Session-Key` (memória longa), `Idempotency-Key` (retry). Sem session id, Chat Completions deriva a sessão do system prompt + 1ª mensagem. Sessão de CLI/Telegram/ACP → 409 `permission_denied`.
- Aprovações: só Runs documenta: `pending_controls` em `GET /v1/runs/{id}` → `POST /v1/runs/{id}/approval`. Em chat completions/responses: **não documentado**.
- Dashboard (`hermes dashboard`, `127.0.0.1:9119`) gerencia `.env`, config, sessões, cron, canais, MCP e embute o TUI. v0.23.6: sem aviso de deprecação · main: deprecado em favor do Webapp (`hermes webapp`)/Desktop, migração `hermes gateway migrate --backends`.
- `dashboard.sessions` `[só main]`: default `gateway` = subir o dashboard sobe o gateway do profile (cron, canais); `legacy` mantém chats no dashboard.
- Bind não-loopback (ou `dashboard.public_url` não-loopback) exige provider de auth (`basic`, `nous`, OIDC `self-hosted`, `session-token`); sem provider **recusa subir**; `--insecure` é no-op.
- Todo login **age como o dono**. Profiles e `--isolated` não isolam pessoas: use outro usuário de SO/container/VM.
- Plugins gerais vêm desligados: só carregam se em `plugins.enabled`; `plugins.disabled` sempre vence.
- Plugin é Python **dentro do gateway** (tools, hooks, comandos, providers, injetar mensagens, MCP). Capabilities = consentimento/auditoria, **não sandbox**. `plugins.isolation: host` = processo separado por profile.
- Catálogo fixa repo num **SHA de 40 hex revisado**; install/update rodam scan: `dangerous` bloqueia sempre, `caution` pede confirmação/`--force`. "Catalogado ≠ auditado".

### 14.2 Caminho recomendado (homelab)
1. `.env` do profile: `API_SERVER_ENABLED=true`, `API_SERVER_KEY=<segredo longo>`; mantenha `API_SERVER_HOST=127.0.0.1`. Fora do loopback: `user-guide/docker.md` documenta `API_SERVER_HOST=0.0.0.0` junto com `API_SERVER_KEY`; proxy reverso/TLS na frente do API server: **não documentado**.
2. `hermes gateway`; verifique `curl http://127.0.0.1:8642/health` → `{"status": "ok"}` e `curl -H "Authorization: Bearer $API_SERVER_KEY" http://127.0.0.1:8642/v1/capabilities`.
3. Cliente (Langflow **não citado nas docs**; padrão Open WebUI/SDK `OpenAI(base_url=...)`): base URL `http://<host>:8642/v1`, API key = `API_SERVER_KEY`, model `hermes-agent`, sem CORS.
4. Teste: `curl http://127.0.0.1:8642/v1/chat/completions -H "Authorization: Bearer $API_SERVER_KEY" -H "Content-Type: application/json" -H "X-Hermes-Session-Id: langflow-1" -d '{"model":"hermes-agent","messages":[{"role":"user","content":"ping"}]}'`; confira o alcance em `/v1/toolsets`.
5. UI fora do loopback: `hermes dashboard password --username admin --password-stdin < arquivo`; fixe `HERMES_DASHBOARD_BASIC_AUTH_SECRET` (`openssl rand -base64 32`); backend `--host 127.0.0.1 --port 9119 --no-open` atrás de proxy TLS com `dashboard.public_url` e `dashboard.trusted_proxies` (Webapp: `webapp.public_url`). Verifique `curl -s <url>/api/status | jq '.auth_required, .auth_providers'` → `true`, `["basic"]`.
6. Plugins: `hermes plugins install <nome>` ou `owner/repo --ref <SHA40>`; `hermes plugins enable <nome>`; reinicie o gateway; verifique `hermes plugins list` e `hermes plugins capabilities <nome>`. Atualize: `hermes plugins check-updates` → `hermes plugins update <nome>`.

### 14.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `API_SERVER_KEY` | obrigatório | Sempre; rotacione se vazar |
| `API_SERVER_HOST` / `API_SERVER_PORT` | `127.0.0.1` / `8642` | Cliente em outro host/container |
| `API_SERVER_MODEL_NAME` | nome do profile | Nome estável em `/v1/models` |
| `gateway.api_server.max_concurrent_runs` | `10` (`0` = ilimitado) | 429 em fluxos paralelos |
| `gateway.platforms.api_server.direct_model_requests` | off | `model` do cliente valer sem `provider` |
| `gateway.platforms.api_server.tool_progress_events` | `true` | Cliente estrito quebra com `hermes.tool.progress` |
| `API_SERVER_CORS_ORIGINS` | vazio | Só se navegador chamar direto |
| `dashboard.sessions` `[só main]` | `gateway` | `legacy` para não subir o gateway |
| `dashboard.public_url` / `dashboard.trusted_proxies` | vazio / loopback | Reverse proxy; não-loopback liga auth |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | aleatório por processo | Fixar, senão logout a cada restart |
| `HERMES_DASHBOARD_OIDC_ISSUER` | — | IdP próprio (PKCE, restrito a você) |
| `plugins.enabled` / `plugins.disabled` | vazio | Governança; disabled vence |
| `plugins.isolation` | `in_process` | `host` para conter crash/memória |
| `plugins.scan_on_install` | ligado | Não desligue |
| `plugins.auto_apply` | off | Auto-update (nunca aceita capability nova/caution) |

### 14.4 Armadilhas
- `model` **sem `provider`** é ignorado em chat completions/responses (cai no default). Docs contradizem: programmatic-integration "include a `model` field" vs api-server (`direct_model_requests`). Tire a dúvida em `GET /v1/runs/{id}` → `runtime.route_source`.
- Erro em streaming vem com **HTTP 200** no último chunk (`finish_reason: "error"`); `"length"` + `iteration_budget_exhausted` = resposta incompleta.
- Parser SSE próprio deve ignorar linhas `:` (keepalive 10 s).
- Delegação em background só volta com `X-Hermes-Session-Id` explícito/Runs com sessão; senão roda síncrona.
- Após restart, run `unknown` bloqueia a sessão até `POST /v1/runs/{id}/resolve-unknown`.
- Heredoc com aspas grava literalmente `$(openssl rand -base64 32)` como secret; credenciais só no serviço do dashboard não chegam ao gateway.
- `HERMES_ENABLE_PROJECT_PLUGINS`: docs contradizem (built-in-plugins "carrega" vs plugins.md "sem efeito no gateway"); confira `hermes plugins list`.
- Docs contradizem: bundled "nunca auto-habilitados" vs plataformas/backends bundled auto-carregados.
- Install sem TTY **não concede capabilities**; `config.yaml` inválido em qualquer profile quebra deps de todos.
- `isolation: host` não suporta adaptadores de plataforma, approval transports, backends de terminal, `ctx.post_message`.

### 14.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Refused em `:8642` | API off/gateway parado | `API_SERVER_ENABLED=true`, `hermes gateway` | Log `API server listening on ...` |
| 401 | Bearer errado/chave de outro profile | Chave do profile roteado | `/v1/capabilities` |
| 409 `permission_denied` | Session id de outra superfície | Session id próprio | Corpo do erro |
| 429 `Too many concurrent runs` | Cap atingido | Backoff ou `max_concurrent_runs` | Runs ativos |
| Run parado | Aprovação/clarify pendente | `POST .../approval` | `pending_controls` |
| Tools não executam | Toolset `api_server` (não documentado) | Revisar toolsets | `/v1/toolsets` |
| Dashboard não sobe em `0.0.0.0` | Sem provider de auth | Configurar `basic`/OIDC | "Refusing to bind dashboard..." |
| Logout a cada restart | Secret vazio | Fixar `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | `/api/status` |
| Plugin não carrega | Fora de `plugins.enabled`, timeout 10 s, `requires_hermes` | `hermes plugins enable`, restart | `hermes plugins validate <dir>` |
| Install bloqueado | Scan `dangerous` | Sem override; revise o código | Achados arquivo/linha |

### 14.6 Onde está o detalhe
- Anexo `anexos/13-api-dashboard-plugins.md`: §2 (curls de runs/responses/sessions, migração p/ Webapp), §3 (endpoints/chaves), §5–§7 (diagnóstico, segurança, contradições).
- `website/docs/user-guide/features/{api-server,web-dashboard,plugins,plugin-catalog,built-in-plugins}.md`, `website/docs/developer-guide/programmatic-integration.md`.

## 15. Browser, busca web, voz e demais features

### 15.1 Essencial
- **Seleção "grudenta" por feature:** `browser.cloud_provider`, `web.backend` (+ `web.search_backend`/`web.extract_backend`), `stt.provider`, `tts.provider` e `image_gen.provider` são gravados por `hermes tools`. Gravada a seleção, chave no `.env` é só credencial: mexer nela **não** troca provider; provider sem chave dá erro (não reroteia). Autodetecção só se nada foi gravado.
- **Browser:** `browser_exec` (Python do modelo via CDP). Default = Chromium headless do Hermes, um por sessão, perfil descartável. Funciona sem display; `browser.headed: true` é ignorado sem display.
- **`browser_exec` só aparece em sessões que também têm o toolset `terminal`**.
- **Qual Chromium:** `browser.executable_path` → Chromium do PM (instaladores e `hermes update` instalam) → `/etc/hermes/chromium-executable-path` (imagem Docker oficial) → `chromium` do sistema no `PATH`.
- **Risco de LAN:** com provider cloud, URLs privadas/loopback vão para um sidecar Chromium local (`browser.auto_local_for_private_urls`, ligado), que **não** obedece `security.allow_private_urls`. Com terminal local, o Chromium local também abre LAN/loopback. (doc: user-guide/features/browser.md)
- **Web:** `web_search` + `web_extract`. Sem chave já funciona ("keyless ring": free tiers Exa/Parallel/Firecrawl/Keenable). Prioridade: `web.search_backend`/`web.extract_backend` → `web.backend` → autodetecção. SearXNG, Brave, DDGS, xAI e OpenAI Native são só search.
- **Self-hosted documentado:** SearXNG (Docker, JSON precisa ser habilitado) e Firecrawl próprio (`FIRECRAWL_API_URL`, chave opcional).
- **Visão:** automático — modelo com visão recebe pixels; modelo só-texto recebe descrição do `vision_analyze`. Override: `agent.image_input_mode`.
- **STT:** voz recebida nas plataformas é transcrita. Default `stt.provider: "local"` (faster-whisper, `base` ~150 MB, baixado do `huggingface.co` no 1º uso). Seleção explícita é estrita: se não roda, falha (não troca de motor).
- **TTS:** default `edge` (grátis, sem chave, saída MP3). Locais: Piper, KittenTTS, NeuTTS. Telegram recebe voice bubble Opus; WhatsApp recebe **anexo MP3**.
- **Imagem:** `image_generate` gera e edita; `image_gen.provider` + `image_gen.model` (default `fal-ai/flux-2/klein/9b`).
- **Bot Screen/Computer Use:** desktop Xfce sobre TigerVNC por perfil num gateway Linux headless, para `computer_use` e browser visível; não é fronteira de segurança (porta DevTools visível a qualquer usuário local). (doc: user-guide/features/bot-screen.md)

### 15.2 Caminho recomendado (homelab)
1. Browser local: `hermes pm install chromium`; no Debian/Ubuntu, se faltar lib: `npx playwright install-deps chromium`. Verificar: `/browser status` e `hermes doctor`.
2. Decidir LAN: se o agente não deve alcançar a rede interna, use browser local só com terminal sandboxed ou, com cloud, `browser.auto_local_for_private_urls: false` (privadas passam a ser bloqueadas, salvo `security.allow_private_urls: true`).
3. Chrome próprio via CDP no gateway: `/browser connect` só funciona no CLI interativo; no gateway use `browser.cdp_url` ou `BROWSER_CDP_URL`. Verificar porta: `curl http://127.0.0.1:9222/json/version`.
4. Busca self-hosted: SearXNG em Docker com `search: formats: [html, json]` no `settings.yml`; `.env`: `SEARXNG_URL=http://localhost:8888`; `config.yaml`: `web.search_backend: "searxng"` e `web.extract_backend: "firecrawl"` (ou outro com extract). Verificar: `curl -s "http://localhost:8888/search?q=test&format=json"` (403 = JSON desligado) e `hermes setup` (linha `✅ Web Search & Extract (...)`).
5. Voz custo zero: extras `python -c "import pm; pm.sync_venv(['voice', 'messaging', 'tts-premium', 'edge-tts'], explicit=True)"`; `sudo apt install ffmpeg`; `stt.provider: "local"`, `stt.local.model: "base"`, `tts.provider: "edge"`. Atalho: `hermes setup tts`.
6. Ativar no chat: `/voice on` (fala só em resposta a voz) ou `/voice tts` (fala sempre); documentado para Telegram e Discord — WhatsApp: não documentado. Verificar: `/voice status` e `tail -f ~/.hermes/logs/gateway.log`.
7. Imagem: `hermes tools` → Image Generation (grava `image_gen.provider`/`image_gen.model`).
8. Bot Screen só se precisar de takeover humano (login/2FA/CAPTCHA): `hermes computer-use screen status`, `hermes computer-use screen install`, `hermes computer-use screen start`. Docker oficial: sem root/sudo → `docker exec -u 0 <container> apt-get install -y …` ou tag `:latest-desktop`. Verificar: `hermes computer-use doctor`.
9. Desligar o que não usa: `hermes tools disable browser --platform telegram` (não há chave de config para o browser).

### 15.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `browser.cloud_provider` | não gravado (autodetect) | trocar só via `hermes tools` |
| `browser.auto_local_for_private_urls` | ligado | `false` para impedir LAN/loopback via sidecar |
| `browser.user_data_dir` | `""` (perfil novo) | persistir logins entre sessões |
| `browser.executable_path` | `""` | Chromium do PM falha no sandbox (AppArmor) |
| `web.search_backend` / `web.extract_backend` | vazio → `web.backend` | SearXNG + extract separado |
| `web.keyless_fallback` | ligado | `false` para não usar free tiers de terceiros |
| `agent.image_input_mode` | `auto` | backend rejeita imagem nativa → `text` |
| `stt.provider` / `stt.local.model` | `local` / `base` | CPU fraca (`tiny`) ou cloud (`groq`) |
| `stt.language` | `"en"` | pt-BR: dica de idioma; `""` = autodetecta |
| `tts.provider` | `edge` | voz local (`piper`) ou premium |
| `image_gen.provider` | escolhido em `hermes tools` | trocar backend de imagem |
| `bot_desktop.auto_start` | off | deixar off em homelab |

### 15.4 Armadilhas
- Sem **ffmpeg**, áudio de Edge/MiniMax/xAI/NeuTTS/KittenTTS/Piper chega como arquivo, não voice bubble; também divide áudios longos para STT cloud.
- Docker: dependências de voz são "um subconjunto curado" e instalações on-demand ficam desligadas; quais engines vêm: não documentado; ffmpeg na imagem: não documentado.
- Modelos locais: faster-whisper excluído em Windows ARM64 e macOS Intel; KittenTTS indisponível nesses alvos; **NeuTTS não instala** (requer Python < 3.14, runtime é 3.14), embora as docs o recomendem. Rede sem acesso ao Hub: `HF_ENDPOINT` + `HF_HUB_DISABLE_XET=1` no serviço.
- Ubuntu 23.10+ não-root: Chromium do PM sai com `FATAL: No usable sandbox!` → `browser.executable_path: /usr/bin/chromium`.
- Bot Screen custa ~300 MB (gateway) + ~220 MB (Xvnc+Xfce) + 0,5–1 GB por browser aberto: ~1,1–1,5 GB por tela; ~930 MB de disco. Dispensável se o trabalho é só web.
- `computer_use` em cron/headless: ações destrutivas são recusadas (sem ninguém para aprovar), salvo `--yolo`.
- Docs contradizem na contagem de TTS (`tts.md` 11 vs `overview.md` 10): conferir em `hermes tools` → Voice & TTS.
- x_search com `XAI_API_KEY` + OAuth: docs contradizem (§ Authentication: chave vence; § Enabling: OAuth preferido). Conferir pelo campo `credential_source` no resultado.
- Seguro deixar desligado: Bot Screen/Computer Use, wake word (sem microfone no servidor), `browser.use_real_profile`, LSP fora de repositórios git (fica dormente sozinho), browser em plataformas sem uso, keyless ring se política proíbe terceiros.

### 15.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Chat do gateway sem browser | plataforma sem `terminal` ou toolset desligado | habilitar em `hermes tools` | ferramenta `browser_exec` aparece |
| Dica de Chromium ausente | `--skip-browser` ou download falhou | `hermes pm install chromium` | `hermes doctor` |
| `Blocked: URL targets a private or internal address` | sidecar desligado | reativar ou `security.allow_private_urls: true` | repetir a URL |
| Provider não troca após mudar chave | seleção gravada | `hermes tools` | `hermes config get web.backend` |
| `web_search` `{"success": false}` (SearXNG) | JSON off / container parado | `formats: [html, json]`; `docker ps` | `curl …&format=json` |
| Voz não transcrita | STT sem engine/chave ou HF bloqueado | instalar engine ou `GROQ_API_KEY`; mirror HF | `gateway.log` |
| Erro `stt is configured to use <provider> ...` | seleção explícita não roda | corrigir dep. ou trocar | `hermes tools` |
| Transcreve mas não fala | TTS sem chave/quota ou sem ffmpeg | checar provider; instalar ffmpeg | `gateway.log` |
| Screen não inicia | memória < `min_free_memory_mb` ou pacotes ausentes | liberar RAM / `screen install` | `hermes computer-use screen status` |

### 15.6 Onde está o detalhe
Anexo `anexos/14-features.md` §1–§7 (backends, chaves, limites, Kanban/MoA/LSP/Codex runtime).
Docs: `website/docs/user-guide/features/{browser,web-search,vision,voice-mode,tts,image-generation,bot-screen,computer-use}.md`, `website/docs/guides/use-voice-mode-with-hermes.md`.

## 16. Segurança e hardening

### 16.1 Essencial
- **A única fronteira real é o SO/contêiner.** Aprovação, redação, scanners de injection, Skills Guard e allowlists de ferramentas são heurísticas; burlá-las não conta como vulnerabilidade (doc: `SECURITY.md` §2.2, §3.2).
- Backend de terminal `docker`/`ssh` confina só shell e file tools. **Não** confina `execute_code`, subprocessos MCP, plugins, hooks, skills (rodam no processo Python). Com entrada não confiável (mensageria multiusuário, e-mail, web, MCP de terceiros) a postura suportada é o **Hermes inteiro** na imagem Docker/Compose oficial (ou OpenShell); `local` + entrada não confiável = fora da postura.
- Gateway nega por padrão: sem allowlist e sem allow-all, ninguém fala. Ordem: allow-all da plataforma → pareados → `<PLAT>_ALLOWED_USERS` → `GATEWAY_ALLOWED_USERS` → `GATEWAY_ALLOW_ALL_USERS` → nega. Dentro do conjunto autorizado todos têm a mesma confiança; profiles **não** são tenants.
- Ordem num comando: hardline blocklist (sem override) → `approvals.deny` (vale até sob `/yolo` e em contêiner) → backend contêiner pula a checagem de perigo → YOLO/`mode: off` → `command_allowlist` → `approvals.mode`.
- `approvals.mode: smart` (default) deixa um LLM auxiliar auto-aprovar baixo risco e auto-negar perigo; `manual` sempre pergunta; `off` = YOLO. Timeout 300 s → negado.
- Sem ninguém presente: `cron_mode`, `single_query_mode` (`hermes chat -q`), `unattended_mode` (webhook, api_server; no main também turnos que o próprio Hermes inicia) — default `deny` = bloqueio instantâneo, sem card.
- Segredos: `~/.hermes/.env` (ou Bitwarden/1Password/command helper resolvidos no startup). Filhos (`terminal`, `execute_code`, cron) recebem env sanitizado; só passa o declarado em `terminal.env_passthrough`/skill. MCP stdio recebe só `PATH, HOME, USER, LANG, LC_ALL, TERM, SHELL, TMPDIR`, `XDG_*` e o `env` do servidor. `security.redact_secrets` (default on) redige saída de ferramentas — heurística.
- Superfícies de rede: dashboard/`hermes serve` em `127.0.0.1:9119`; Webapp do gateway em `127.0.0.1:9120`; API server `API_SERVER_HOST` default `127.0.0.1` e `API_SERVER_KEY` obrigatório mesmo em loopback; webhooks exigem `secret` HMAC por rota ou `WEBHOOK_SECRET`. Bind público do dashboard/Webapp exige provider de login (`--insecure` virou no-op).
- Supply chain: plugins e skills rodam com privilégio total; revise o **Python**, não só o `SKILL.md`. Hooks em `~/.hermes/hooks/<nome>/` carregam só por existirem (`HERMES_SAFE_MODE` não pula).
- Checkpoints (`/rollback`) são opt-in e **não funcionam com backend contêiner**.

### 16.2 Caminho recomendado (homelab)
1. Instale só de fonte oficial (`hermes-agent.nousresearch.com`, imagem `nousresearch/hermes-agent`); rode como não-root (a imagem usa `hermes`, uid 10000).
2. Segredos: `chmod 600 ~/.hermes/.env`; nunca chave no `config.yaml`. Opcional: `hermes secrets bitwarden setup` → verificar `hermes secrets bitwarden status` (ou `hermes secrets onepassword setup` → `hermes secrets onepassword status`). Token bootstrap tem de estar no `.env`/`EnvironmentFile`, não só no shell, para cron/systemd.
3. Allowlist no `.env`: `TELEGRAM_ALLOWED_USERS=<id>` (depende da plataforma: `WHATSAPP_ALLOWED_USERS`, `SLACK_ALLOWED_USERS`, … ou `GATEWAY_ALLOWED_USERS`). Ou pareamento: `hermes pairing approve <platform> <code>`; no Docker `docker exec -u hermes <container> hermes pairing approve …`. Verificar: `hermes pairing list`.
4. Admins: `allow_admin_from` / `group_allow_admin_from` (sem admins, todo usuário permitido conta como admin para `/yolo`). Grupos: `approvals.approvers: []`.
5. Aprovações em `config.yaml`: `approvals.mode: manual`, `cron_mode`/`single_query_mode`/`unattended_mode: deny`, `approvals.deny` com globs **entre aspas** (`"git push --force*"`, `"*curl*|*sh*"`). Verificar: `hermes config get approvals.mode`.
6. Isolamento: `terminal.backend: docker`, `terminal.docker_forward_env: []`, limites `container_cpu`/`container_memory`/`container_disk`, `terminal.cwd` não sensível. Rollback exige `local`/`ssh` + `checkpoints: {enabled: true}`.
7. Rede: dashboard/Webapp/API em loopback; acesso remoto por túnel SSH/VPN/Tailscale ou `webapp.public_url` atrás de proxy com login. Nunca exponha gateway/API sem VPN/firewall.
8. LAN (Ollama local, `home.arpa`) só com `security.allow_private_urls: true` consciente; ponha painéis internos em `security.website_blocklist`.
9. Supply chain: `hermes doctor` (advisories), `ls ~/.hermes/hooks/`, plugins não revisados com `plugins.isolation: host`; `hermes config set security.allow_lazy_installs false` se quiser travar instalações sob demanda.

### 16.3 Parâmetros que mais importam
| Chave / variável | Default | Quando mexer |
|---|---|---|
| `approvals.mode` | `smart` | `manual` para ver tudo; nunca `off` com entrada não confiável |
| `approvals.cron_mode` / `single_query_mode` / `unattended_mode` | `deny` | `approve` = auto-aprova **tudo** naquele contexto |
| `approvals.deny` | vazio | regras "nunca rodar" do host |
| `approvals.approvers` / `approvers_only` | `["*"]` / `false` | chats compartilhados |
| `command_allowlist` | — | auditar; rule keys liberam até sob `deny`; reiniciar após remover |
| `GATEWAY_ALLOW_ALL_USERS`, `<PLAT>_ALLOW_ALL_USERS` | não setadas | nunca em produção; `gateway.allow_all_users: true` no config faz o mesmo |
| `unauthorized_dm_behavior` | `pair` (e-mail `ignore`) | `ignore` em WhatsApp/e-mail |
| `HERMES_YOLO_MODE` | não setada | garantir ausente no unit/compose |
| `terminal.backend` | `local` | `docker`/`ssh` para gateway |
| `terminal.docker_forward_env` / `terminal.env_passthrough` | `[]` / — | o que for listado pode ser exfiltrado |
| `HERMES_WRITE_SAFE_ROOT` | não setada (imagem: `/opt/data`) | incluir `~/.hermes` como 2ª raiz |
| `security.redact_secrets` | `true` | não desligar |
| `security.allow_private_urls` | `false` | LAN do homelab; metadata cloud continua bloqueado |
| `browser.auto_local_for_private_urls` | `true` | `false` em host Docker/VPS com browser cloud |
| `API_SERVER_HOST` / `API_SERVER_KEY` | `127.0.0.1` / — | chave obrigatória sempre |

### 16.4 Armadilhas
- `/yolo` persiste com a sessão e sobrevive a restart do gateway; `/new` desliga. Restrição a admin + chat privado para ligar `/yolo` em mensageria: `[só main]`.
- Backend contêiner pula a aprovação de comandos perigosos; a dica oficial "elimina a necessidade de aprovação" ignora `execute_code`/MCP/plugins (docs contradizem: `security.md` tip vs `SECURITY.md` §2.2).
- `execute_code` em sessão local (CLI/TUI) sob `manual`/`smart` **não** pede aprovação do script inteiro; `subprocess`/`os` rodam sem prompt.
- Pareamento via `docker exec` como root grava `0600 root:root` e é ignorado em silêncio; reinicie o contêiner para corrigir dono.
- Bitwarden/1Password/command **nunca** bloqueiam startup: falha = segue com o `.env` antigo.
- `terminal` não tem guarda de URL (`curl http://localhost` passa); com browser cloud, URL privada abre em Chromium local no host.
- Guardas de escrita valem só para `write_file`/`patch` (sem prompt; o modelo pode afirmar que editou); `terminal` escreve o que o usuário puder.
- Docs contradizem: guia de máquina de trabalho diz que `auth.json` e `.env` de projeto não são graváveis; `security.md` diz leitura negada, escrita permitida.
- Recusa automática de `gh pr merge` / `git push` para `main` em turnos sem humano: `[só main]`.

### 16.5 Diagnóstico rápido
| Sintoma | Causa provável | Correção | Como verificar |
|---|---|---|---|
| Bot não responde a ninguém | sem allowlist → deny | definir `<PLAT>_ALLOWED_USERS` ou parear | log sem `No user allowlists configured` |
| Desconhecido não recebe código | `unauthorized_dm_behavior: ignore`/`decline`, rate limit, lockout | ajustar; `hermes pairing clear-pending` | nova DM recebe código de 8 chars |
| Pareado mas negado (Docker) | aprovado como root | `docker exec -u hermes …`; reiniciar | `hermes pairing list` |
| Estranho conversa com o bot | allow-all em env ou config | remover e reiniciar | warning citando `config.yaml` some |
| Aprovação nunca aparece | contêiner, `smart`, YOLO, allowlist, contexto `deny` | `/yolo`/`/new`; `mode: manual` | banner `⚠ YOLO` ausente |
| `⛔ /approve is admin-only here` | admin gating com `approvers: ["*"]` | responder como admin ou dar `approve` em `user_allowed_commands` | prompt resolve |
| Bloqueado mesmo em YOLO | hardline / `approvals.deny` / guarda do gateway supervisionado | rodar fora do agente | erro BLOCKED no tool |
| Chave do cofre não carrega | token ausente/expirado, região, `op` fora do PATH | `hermes secrets bitwarden token` / `hermes secrets onepassword token` | `… status`, `… sync` |
| Ferramenta não vê a var | env sanitizado | `terminal.env_passthrough`; MCP: `env` | — |
| `/rollback` não restaura | checkpoints off, backend contêiner, hand-edits | ativar; `/rollback <N> --all` | `hermes checkpoints status` |

### 16.6 Checklist de auditoria
1. allow-all desligado → `grep -rn ALLOW_ALL_USERS ~/.hermes/.env ~/.hermes/profiles/*/.env` → nada
2. allow-all no config → `hermes config get gateway.allow_all_users` → vazio/`false`
3. quem está pareado → `hermes pairing list` → só quem você espera
4. dono dos arquivos de pareamento → `ls -l ~/.hermes/pairing/` → `0600`, dono = usuário do gateway
5. modo de aprovação → `hermes config get approvals.mode` → `manual` ou `smart`, nunca `off`
6. contextos sem humano → `hermes config get approvals.cron_mode` (idem `single_query_mode`, `unattended_mode`) → `deny`
7. allowlist permanente → `hermes config get command_allowlist` → sem `rm`, `systemctl`, globs amplos
8. YOLO no serviço → `systemctl show <unit> -p Environment` ou `docker inspect` → sem `HERMES_YOLO_MODE`
9. backend → `hermes config get terminal.backend` → `docker`/`ssh` se há entrada não confiável
10. vars no contêiner → `hermes config get terminal.docker_forward_env` → `[]` ou mínimo
11. passthrough → `hermes config get terminal.env_passthrough` → sem chaves de provider/gateway
12. usuário do processo do gateway → `ps -eo user,cmd | grep hermes` → não `root`
13. permissão do `.env` → `stat -c %a ~/.hermes/.env` → `600`
14. cofre → `hermes secrets bitwarden status` / `hermes secrets onepassword status` → sem aviso
15. redação → `hermes config get security.redact_secrets` → `true`
16. URLs privadas → `hermes config get security.allow_private_urls` → `false` ou consciente
17. binds → `ss -ltnp` → `9119`, `9120` e API server só em `127.0.0.1` (ou com login/VPN)
18. API server → `grep API_SERVER_KEY ~/.hermes/.env` → presente se API ativo
19. webhooks → rotas no config → cada rota com `secret`, nenhum `INSECURE_NO_AUTH`
20. hooks → `ls ~/.hermes/hooks/` → só diretórios com `handler.py` revisado
21. advisories → `hermes doctor` → nenhum advisory ativo não reconhecido
22. credenciais de modelo → `hermes auth list` → sem `dead`/`signed out` inesperado

### 16.7 Onde está o detalhe
Anexo `anexos/06-seguranca.md` §§2–6 (tabelas, diagnóstico) e §7 (contradições).
Docs: `SECURITY.md`; `website/docs/user-guide/security.md`; `user-guide/secrets/`; `guides/secure-hermes-on-a-work-machine.md`; `user-guide/checkpoints-and-rollback.md`; `user-guide/messaging/webhooks.md`; `reference/environment-variables.md`.

## 17. Bugs conhecidos verificados (estado em 2026-12-06)

Cada linha foi conferida na issue/PR original em `https://github.com/NousResearch/hermes-agent/issues/<número>` (PRs em `/pull/<número>`). "Aberta" significa aberta na data acima — **reconfira o estado antes de afirmar que um bug ainda existe.** Quando a issue foi fechada mas a release que contém a correção não está declarada, isso está dito.

### 17.1 Configuração e update

| Nº | Sintoma (mensagem literal quando existe) | Versões relatadas | Estado | Contorno |
|---|---|---|---|---|
| #154436 | `hermes config migrate` 52→53 escreve um `{}` na coluna 0 ao esvaziar uma seção comentada; o `config.yaml` deixa de ser parseável e o Hermes roda **com defaults, sem avisar** | v0.23.1 (Docker/Linux) | Fechada em 2026-12-06 pelo PR #164880; release com a correção não declarada | Re-indentar/remover o `{}` órfão e rodar `hermes config check` |
| #140729 | `hermes update`: "Refusing to move this install to ...: that release predates the gateway runtime these session stores now use. Downgrading is unsupported." | v0.22.1 | Fechada em 2026-10-22 (#141839) | É comportamento intencional: não se volta para release antiga com dados novos; restaure snapshot/backup |
| #138716 | `hermes update`: "Could not resolve the stable source channel: ... 'git merge-base --is-ancestor' timed out after 10 seconds" (git 2.43, Ubuntu 24.04) | v0.22.1 | Fechada; correção no PR #139079 | `cd ~/.hermes/hermes-agent && git fetch origin --tags && hermes update` |
| PR #157030 | `hermes update --rollback` (opt-in `updates.rollback_releases`) | — | **PR aberto, não mergeado**: não existe rollback de release embutido | Rollback = restaurar o snapshot/backup pré-update |

### 17.2 Cron

| Nº | Sintoma | Versões relatadas | Estado | Contorno |
|---|---|---|---|---|
| #164744 | Jobs de intervalo (`every Nm`) disparam a cada N+1 minutos (próxima execução ancorada no horário do despacho) | v0.23.5 | Aberta (2026-12-05) | Usar expressão cron `*/N` em vez de `every Nm` |
| #164927 | Execuções de cron que falharam são registradas como `cron_complete` em vez de `cron_incomplete_no_output` | v0.23.5; mesmo código no `main` | Aberta (2026-12-06) | Nenhum. Não confie só no status: confira a saída em `~/.hermes/cron/output/<id>/` |

### 17.3 Gateway e Docker

| Nº | Sintoma | Versões relatadas | Estado | Contorno |
|---|---|---|---|---|
| #142743 | Boot novo em Docker entra em crash-loop: "Gateway inaccessible: unsafe_control_permissions (/opt/data/gateway.sock has mode 0755, expected 0600...)" em bind mount VirtioFS (macOS) | v0.22.3–v0.23.5 | **Corrigida na v0.23.6** (PR #161732): o socket passa a ser criado num diretório temporário privado | Antes da v0.23.6: volume nomeado em vez de bind mount |
| #144696 | Gateway em Docker em crash-loop quando o bind mount de `/opt/data` não suporta socket Unix (colima/sshfs): "Gateway control socket failed to start (non-fatal): [Errno 1] Operation not permitted" → "RuntimeError: gateway session bootstrap control listener unavailable"; também "Cannot reserve gateway profiles: unsafe gateway lock owner or type" | desde v0.22.3; v0.23.1 | Aberta; PR #144844 aberto | Volume nomeado (`-v hermes-data:/opt/data`); para o erro de lock, `-e HERMES_UID=$(id -u) -e HERMES_GID=$(id -g)` |
| #123761 | Socket de controle não sobe em `HERMES_HOME` com bind mount depois de recriar o contêiner (EOPNOTSUPP em `gateway.sock` antigo) | — | Fechada em 2026-10-24 (#143969) | Atualizar |
| #147912 | Em Docker, `hermes -p <perfil> gateway start --force` retorna 0 mas o slot s6 para com exit 78 ("Profile '<perfil>' does not get a gateway of its own.") | v0.22.5; `main` | Aberta; PR #147924 aberto | `gateway.standalone: true` no `config.yaml` daquele perfil |
| #42675 | Gateway não volta depois de reiniciar o contêiner (`gateway_state=stopped` gravado no SIGTERM) | v0.16.0 | Fechada em 2026-06-10 (PR #43236) | Atualizar |
| #164881 | Adapter de webhook faz carga de skills síncrona no event loop → "Gateway loop liveness watchdog fired after 30s" e ciclo de kill/restart em host com vários perfis (13 ciclos em ~11,5 h no relato) | v0.23.6; `main` | Aberta (2026-12-06) | Não documentado. Se o sintoma aparecer com webhooks + vários perfis, é este bug, não má configuração |

### 17.4 Mensageria

| Nº | Sintoma | Versões relatadas | Estado | Contorno |
|---|---|---|---|---|
| #164558 | Telegram: anexo recebido é lido inteiro na memória antes de checar `gateway.max_inbound_media_bytes` (arquivo de 512 MiB → ~1 GiB de RSS) | v0.23.6; `main`; com servidor Bot API local | Aberta | Não usar servidor Bot API local com limite alto num host com pouca RAM |
| #163653 | Telegram: contexto de resposta (reply) não resolvido é descartado em silêncio ("carries no recoverable text (reply_to_id=...)") | v0.23.6 | Aberta; PRs #163654/#163692 listados, estado de merge não verificado | Nenhum |

### 17.5 Modelos, tools e provedores

| Nº | Sintoma | Versões relatadas | Estado | Contorno |
|---|---|---|---|---|
| #43900 | Ollama fica limitado a 4096 tokens de contexto pela rota `/v1` (o `num_ctx` enviado pelo Hermes em `extra_body.options` é ignorado) → `finish_reason=length`, "Response remained truncated after N continuation attempts" (o número varia por versão; 4 no código da v0.23.6) | várias | Aberta | Definir `OLLAMA_CONTEXT_LENGTH` no servidor Ollama, ou criar um alias com Modelfile: `printf 'FROM <modelo-base>\nPARAMETER num_ctx 131072\n' > /tmp/Modelfile && ollama create <alias> -f /tmp/Modelfile` |
| #153962 | Modelos pequenos locais (Ollama) emitem tool calls malformadas ("tool_call requires 'calls' (an array of {name...})") por causa da ponte de Tool Search | v0.23.0–v0.23.3 | Aberta | `hermes config set tools.tool_search.enabled off` |
| #163330 | `tool_call` em lote com argumentos longos: o reparo de JSON descarta `name` e o modelo entra em loop até o guardrail parar ("tool_call calls[0] requires a 'name'") | v0.23.5; v0.23.6; `main` | Aberta | Orientar uma tool call direta por vez |
| #164784 | Tool Search: schemas MCP em cache furam o adiamento antes do registro (saltos de tokens de prompt, cache miss) | v0.23.5 | Aberta | Nenhum documentado |
| #163953 | Nous: erro "ChatGPT plan sharing limit reached." é classificado como desconhecido/retentável → o fallback de provedor não é acionado | v0.23.6 (Ubuntu 26.04) | Aberta | Nenhum documentado; trocar o provedor manualmente (`hermes model`) |

### 17.6 Como usar esta tabela

- Sintoma bate com uma linha **e** a versão instalada está na faixa → trate como bug conhecido: aplique o contorno, não "conserte" a configuração.
- Sintoma bate mas a versão é mais nova que a correção → o problema é outro; siga o roteiro de diagnóstico.
- Sintoma não está aqui → procure a mensagem de erro literal nas issues do repositório antes de concluir que é configuração. Relatos de blogs e fóruns de terceiros não entram como fato sem confirmação na issue oficial.

## 18. Contradições entre as docs oficiais (e a regra operacional)

A documentação do Hermes tem pontos em que duas páginas oficiais dizem coisas diferentes. Estes são os que mudam uma decisão de operação. A coluna da direita é a conduta segura; onde há comando, ele tira a dúvida na máquina real.

| # | Tema | Uma fonte diz | Outra fonte diz | Regra operacional |
|---|---|---|---|---|
| 1 | Precedência env × `config.yaml` | `user-guide/configuration.md`: CLI > `config.yaml` > `.env` > defaults | `user-guide/managed-scope.md` cita como regra usual que a variável de ambiente vence o `config.yaml`; várias variáveis dizem individualmente "Overrides ..."; o cabeçalho de `cli-config.yaml.example` diz que só as variáveis **secretas** documentadas vencem | Nunca definir a mesma coisa nos dois lugares. Conferir o valor efetivo com `hermes config get <chave>`. Remover variáveis legadas do `.env` |
| 2 | Editar o `.env` exige restart? | `configuration.md`: o gateway relê o `.env` a cada turno (chave nova vale na próxima mensagem; variável **removida** continua valendo até o restart) | guias de mensageria mandam reiniciar | Reiniciar o gateway depois de editar o `.env`, fora de um turno em andamento |
| 3 | Um gateway por perfil? | `user-guide/profiles.md` e o Quick start de `multi-profile-gateways.md`: um serviço por perfil | `developer-guide/gateway-internals.md` e `hermes gateway migrate`: gateway único multiplexado; perfil nomeado recusa com exit 78 | Instalar só o serviço do perfil default. Conferir com `hermes gateway list` |
| 4 | Limite de iterações por turno | `developer-guide/agent-loop.md` ("Default: 500") e `cli-config.yaml.example` (`max_turns: 500`) | código da v0.23.6 (`agent.max_turns: None`, ilimitado) e `configuration.md` | `hermes config get agent.max_turns`. Não copiar o arquivo de exemplo |
| 5 | Copiar `state.db` | `user-guide/sessions.md` sugere `cp state.db` antes de um reparo | `user-guide/session-storage-recovery.md` proíbe copiar `state.db` sozinho | Nunca copiar sozinho. `hermes backup` com tudo parado |
| 6 | Mudança no `SOUL.md` | guia do SOUL: "restart Hermes" | `sessions.md`: restart não muda sessão já aberta | `hermes sessions refresh-prompts` ou `/new` |
| 7 | Docker: `-e` × `.env` do volume | `user-guide/docker.md`: `-e` vence | `docker/stage2-hook.sh`: o `.env` vence (`override=True`) | Definir em um lugar só (o `.env` do volume). Comparar `docker exec hermes printenv NOME` com o `.env` |
| 8 | Docker: tamanho mínimo da `API_SERVER_KEY` | `docker.md`: 8 caracteres | `stage2-hook.sh`: 16 | Gerar com `openssl rand -hex 32` |
| 9 | Docker: contêiner novo já sobe o gateway? | `docker.md`: sim | `stage2-hook.sh`: slot default parado em volume novo | `docker exec hermes hermes gateway status`; `HERMES_GATEWAY_BOOTSTRAP_STATE=running` para subir no primeiro boot |
| 10 | Default de `dashboard.sessions` `[só main]` | `configuration.md`: `gateway` | `docker.md`: `legacy` | Declarar o valor explicitamente |
| 11 | Prefixo das tools MCP | `user-guide/features/mcp.md`: `mcp_<srv>_<tool>` | `reference/mcp-config-reference.md`: `mcp__<srv>__<tool>` | `hermes mcp test <srv>` mostra os nomes reais |
| 12 | Google Workspace | `SKILL.md`: `--services`, `--format json`, `fresh_auth_url` | `scripts/setup.py`: essas opções não existem | Usar só as flags reais (cap. 12) |
| 13 | Agendamento `30m` no cron | `features/cron.md`: recorrente | `guides/cron-troubleshooting.md` e `cron-internals.md`: one-shot | Criar com `--paused` e conferir em `hermes cron list`. Preferir expressão cron de 5 campos |
| 14 | Fallback de provedor | `integrations/providers.md`: uma vez por sessão | `features/fallback-providers.md`: por turno, primário restaurado a cada mensagem | `hermes fallback check --live` e `agent.log` |
| 15 | Matrix sem allowlist | `messaging/matrix.md`: qualquer remetente aciona | `gateway-internals.md`: nega por padrão | Sempre definir `MATRIX_ALLOWED_USERS` |
| 16 | CLI clássica | `user-guide/cli.md`: recusa `-w`, `--image`, `-v` (exit 2) e aceita cerca de 10 slash commands | `reference/slash-commands.md` e `cli-commands.md` listam muitos mais | `hermes chat --help`; para o conjunto completo, `hermes --tui` |
| 17 | Contexto default do Ollama | tabela por VRAM (4.096 abaixo de 24 GB) | "2048" | `ollama ps`, coluna CONTEXT |
| 18 | Indisponibilidade durante `/update` | "5–15 seconds" | a mesma página descreve pausa dos gateways durante git + sincronização de dependências | Medir com `hermes update --plan` e o receipt |
| 19 | Backend de contêiner dispensa aprovação? | dica em `user-guide/security.md`: o contêiner elimina a necessidade de aprovação | `SECURITY.md` §2.2: `execute_code`, MCP, plugins e hooks rodam fora do contêiner do terminal | Tratar como **não** dispensado; a fronteira real é o SO/contêiner do Hermes inteiro |
| 20 | Compressão cria sessão nova? | `agent-loop.md`: cria sessão filha | `troubleshooting-agent-quality.md`: com `compression.in_place: true` o id se mantém | `hermes config get compression.in_place` |

Quando aparecer uma contradição que não está nesta tabela: registrar as duas fontes, testar na máquina, informar o dono e não escolher uma delas por palpite.

## 19. Caminho de implantação no homelab

Esta seção é a síntese operacional dos capítulos. Os comandos são os documentados (e conferidos na v0.23.6); **a ordem, os portões e a escolha de valores são recomendação deste documento**, não política oficial do projeto — onde é recomendação, está dito.

### 19.1 Decisão 1 — bare-metal ou Docker

| Critério | Bare-metal (`install.sh` + systemd) | Imagem Docker oficial |
|---|---|---|
| Suporte | Tier 1 em Linux x86_64/aarch64 com glibc + systemd | Tier 1 |
| Atualização | `hermes update` (snapshot, pausa do gateway, rollback de sintaxe, receipt) | trocar a tag da imagem e recriar; `hermes update` é recusado |
| Docs da versão instalada | no checkout (`~/.hermes/hermes-agent/website/docs/`) | não vêm na imagem |
| Fronteira de segurança | o usuário de serviço do SO; com `terminal.backend: local` o agente tem o acesso de arquivos desse usuário | o contêiner inteiro — é a postura que `SECURITY.md` dá como suportada quando há entrada não confiável |
| Checkpoints / `/rollback` | funcionam com `terminal.backend` `local`/`ssh`; não com backend de contêiner (`docker`, `modal` etc.) | mesma regra: vale o `terminal.backend` usado dentro do contêiner. Uso de checkpoints na imagem oficial: não documentado à parte |
| Cron resistente a restart | sim, com sessão systemd de usuário (linger) | degrada: restart do gateway mata o job em curso |
| Cuidados próprios | usuário dedicado, linger, PATH do serviço | filesystem do volume, sem `--user`/`--init`/`entrypoint`, `docker exec` como `hermes` |

Recomendação deste documento:

- **Só o dono fala com o bot** e o host é dedicado → bare-metal com **usuário de serviço dedicado** é o caminho com menos atrito (update nativo, docs locais, cron protegido).
- **Há entrada não confiável** (grupos, família, e-mail, webhooks, MCP de terceiros) → rodar o **Hermes inteiro na imagem Docker oficial**. Trocar só o backend do terminal para `docker` num Hermes bare-metal não confina `execute_code`, MCP, plugins nem hooks (cap. 16).
- **LXC ou contêiner sem systemd de usuário**: funciona, mas trate como o caso Docker para efeito de cron (cap. 13).
- `pip`, `uv tool`, `brew` e AUR não são suportados; Nix e Termux são Tier 2.

### 19.2 Decisão 2 — onde ficam os dados

- O diretório de dados (`~/.hermes` ou o volume em `/opt/data`) deve ficar em **filesystem local do Linux**.
- NFS/CIFS/sshfs: `state.db` precisa de `database.journal_mode: delete` (cap. 5, 11).
- virtiofs/9p (Docker Desktop, alguns hipervisores): WAL é recusado e bind mount corrompe em silêncio; use volume nomeado (cap. 4).
- Bind mount que não suporta socket Unix derruba o gateway em Docker (seção 17, #144696): use volume nomeado.
- Um diretório de dados = um gateway. Nunca dois processos, contêineres ou VMs sobre o mesmo.

### 19.3 Sequência com portões

Regra do quickstart oficial: ter **um chat limpo funcionando** antes de empilhar gateway, cron e integrações. Não avançar de portão sem a verificação passar.

**P0 — Pré-requisitos.** Bare-metal: `git`, `curl`, bibliotecas de sistema e um usuário de serviço sem privilégio (criado pelo admin). Docker: Docker + Compose e a decisão do volume. Responder as perguntas da seção 0.5.

**P1 — Instalar.**
- Bare-metal, **como o usuário de serviço**: `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash -s -- --non-interactive`, depois `export PATH="$HOME/.local/bin:$PATH"`.
- Docker: compose do capítulo 4, com a tag fixada (não `latest`), `HERMES_UID`/`HERMES_GID` e o setup documentado (`docker run -it --rm -v ~/.hermes:/opt/data nousresearch/hermes-agent:<tag> setup`).
- Verificação: `hermes --version` mostra a release esperada; `hermes doctor` sai com `0`.

**P2 — Um chat limpo.**
- `hermes setup` (ou `hermes model`) como o usuário do serviço — é nesse usuário que ficam `.env` e `auth.json`.
- Modelo local: garantir 64.000 tokens de contexto **no servidor** (`OLLAMA_CONTEXT_LENGTH`, `-c`, `--max-model-len`) e tool calling ligado (cap. 8).
- Verificação: `hermes -z "ping"` sai com `0`; no startup, a linha "Context limit" mostra ≥ 64.000.

**P3 — Configuração de base.** Valores recomendados por este documento (os defaults do projeto estão entre parênteses):

```bash
hermes config set approvals.mode manual            # default: smart (um LLM auxiliar decide)
hermes config set agent.restart_drain_timeout 60   # default: 0 (restart interrompe turnos)
hermes config set updates.pre_update_backup full   # default: quick
hermes config set sessions.auto_prune true         # default: false (o banco cresce sem limite)
```

- `approvals.cron_mode`, `approvals.single_query_mode` e `approvals.unattended_mode` ficam em `deny` (já é o default): conferir, não mudar.
- Custo de cada escolha: `manual` gera mais pedidos de aprovação; `full` zipa o diretório de dados inteiro a cada update e pode levar minutos; `restart_drain_timeout` > 0 exige rodar `hermes gateway install` de novo para o systemd respeitar o prazo.
- Dados em mount de rede: `hermes config set database.journal_mode delete` + conversão com tudo parado (`hermes sessions set-journal-mode delete`; cap. 5).
- Verificação: `hermes config get <chave>` para cada uma; `hermes config check` sem pendências.

**P4 — Gateway como serviço.**
- Bare-metal: `hermes gateway install` e, como admin, `sudo loginctl enable-linger <usuário-de-serviço>`; ou `sudo hermes gateway install --system`. Nunca os dois ao mesmo tempo. Só o perfil default ganha serviço.
- Docker: o próprio contêiner com `command: gateway run` e `restart: unless-stopped`.
- Verificação: `hermes gateway status`; depois de um reboot de teste, o gateway volta sozinho.

**P5 — Uma plataforma, com allowlist.**
- Configurar **uma** plataforma (cap. 9) com a allowlist do dono antes de ligar. O gateway nega por padrão; nunca resolver "bot mudo" com allow-all.
- Verificação: `/whoami` no chat; mensagem de um usuário fora da lista é recusada.

**P6 — Cron canário.**
- Criar um job pausado, rodar à mão, conferir saída e entrega, só então ligar (cap. 13). Preferir expressão cron de 5 campos a `every Nm` (seção 17, #164744).
- Verificação: `hermes cron status`, `hermes cron runs <job>` e o arquivo em `~/.hermes/cron/output/<job_id>/` — não confiar só no status (seção 17, #164927).

**P7 — Integrações, uma de cada vez.**
- MCP: `hermes mcp add` → `hermes mcp test <srv>` → filtrar tools (cap. 12).
- Google Workspace: fluxo real do `setup.py`, no perfil e no usuário do serviço (cap. 12).
- Voz, busca, browser: só o que for usado; o resto desligado (cap. 15).
- Modelo local pequeno com tool calls malformadas: `tools.tool_search.enabled off` (seção 17, #153962).
- Verificação: o comando de teste de cada integração, e uma conversa real que a use.

**P8 — Acesso remoto e API.**
- Manter API server, dashboard e Webapp em loopback; acessar por túnel SSH ou VPN/Tailscale.
- Se um cliente OpenAI-compatível (por exemplo um fluxo no Langflow) for falar com o Hermes: `API_SERVER_ENABLED=true` + `API_SERVER_KEY` longa, base URL `http://<host>:8642/v1`, modelo `hermes-agent`. Se o cliente roda em outra máquina ou contêiner, o bind precisa sair do loopback (`API_SERVER_HOST`): só dentro de rede confiável, porque a chave dá acesso ao terminal (cap. 14).
- Verificação: `ss -ltnp` mostra `8642`, `9119` e `9120` apenas em `127.0.0.1`, salvo decisão consciente.

**P9 — Backup e auditoria.**
- `hermes backup` com destino fora do host; testar a restauração uma vez (num host de teste, com `hermes import`).
- Rodar o checklist da seção 20 e o checklist de auditoria do capítulo 16.

### 19.4 Rotina de operação

| Quando | O que fazer |
|---|---|
| Semanal | `hermes doctor`; `hermes cron doctor`; `hermes logs errors --since 2d`; `hermes sessions stats` (tamanho do banco) |
| Antes de cada update | ler as notas da release; `hermes update --check` e `hermes update --plan`; `hermes backup`; conferir a seção 17 e as issues abertas da versão alvo |
| Update (bare-metal) | em janela própria, sem jobs em curso: `hermes update`; depois `hermes --version`, `hermes config check`, `hermes doctor`, `hermes gateway status`, `~/.hermes/logs/update_receipts/latest.json` |
| Update (Docker) | backup; trocar a tag; `docker compose pull && docker compose up -d`; `docker compose logs hermes \| grep config-migrate`; `docker exec hermes hermes gateway status` |
| Depois do update | deixar rodar um ciclo de cron antes do próximo salto; não pular várias releases sem checar cada receipt |
| Mensal | checklist de auditoria do capítulo 16; `hermes security audit`; `hermes skills audit`; revisar `hermes pairing list` e `command_allowlist` |

Cadência de update (recomendação deste documento): o projeto solta release a cada poucos dias; ficar no canal `stable`, atualizar em janela escolhida e não na hora em que o aviso aparece, e nunca atualizar pelo `/update` do chat com trabalho em andamento.

### 19.5 Sinais para parar e diagnosticar

| Sinal | Onde olhar |
|---|---|
| Hermes avisa em todo start que está servindo uma cópia antiga do config | `config.yaml` inválido (cap. 5; seção 17, #154436) |
| Gateway em loop com exit `78` ou `75` | cap. 10 (multiplexação, lock de token) |
| "Gateway loop liveness watchdog fired" | seção 17, #164881 |
| "old copy of the session database's write-ahead log", `database disk image is malformed` | cap. 11 — parar tudo antes de qualquer ação |
| `duplicate_credential`, `Telegram polling conflict` (409) | mesmo token em dois lugares (cap. 9, 10) |
| `blocked_config` no cron | credencial lida de outro `HOME`/`HERMES_HOME` (cap. 13) |
| Resposta truncada, "Response remained truncated after N continuation attempts" (N = 4 na v0.23.6) | contexto do servidor local (cap. 8; seção 17, #43900) |
| Plataforma em `paused-by-breaker` | não retoma sozinha: `/platform resume <name>` (cap. 9) |

## 20. Checklist mestre de revisão

Para revisar uma instalação existente. Cada linha: o que verificar → comando → resultado esperado. Todos os comandos são somente-leitura, exceto onde indicado. Em Docker, prefixar com `docker exec hermes`. Para um perfil nomeado, acrescentar `-p <nome>`.

### 20.1 A. Identidade e versão

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| A1 | Versão instalada | `hermes --version` | release conhecida; comparar com a seção 1 |
| A2 | Retrato da instalação | `hermes dump` | método de instalação, `HERMES_HOME`, backend e modelo coerentes com o que o dono descreveu |
| A3 | Canal de update (bare-metal) | `hermes update --check` | canal `stable`; saber quantas releases de atraso |
| A4 | Método suportado | — | `install.sh` ou imagem Docker oficial; não `pip`/`brew`/AUR |
| A5 | Dono dos arquivos | `ls -ld ~/.hermes ~/.hermes/hermes-agent/.git` | usuário do serviço, não `root` |

### 20.2 B. Saúde geral

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| B1 | Diagnóstico | `hermes doctor; echo $?` | `0`; nenhum aviso ignorado |
| B2 | Visão geral | `hermes status --full` | gateway, plataformas e credenciais esperadas |
| B3 | Erros recentes | `hermes logs errors --since 2d` | sem erro recorrente |
| B4 | Dependências (bare-metal) | `hermes pm status` | sem pendência |
| B5 | Último update | `~/.hermes/logs/update_receipts/latest.json` | sem `followups` pendentes |

### 20.3 C. Configuração

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| C1 | Config válida e atual | `hermes config check` | sem opção faltando ou obsoleta |
| C2 | Hermes servindo cópia antiga? | mensagem no start; `hermes config` | nenhum aviso de `config.yaml` inválido |
| C3 | Chaves duplicadas ou com typo | revisão do `config.yaml`; `hermes config get <chave>` (aviso no stderr) | nenhuma |
| C4 | Segredo no YAML | revisão do `config.yaml` | só referências `${VAR}` |
| C5 | Variáveis mortas ou depreciadas no `.env` | procurar `LLM_MODEL`, `CONTEXT_COMPRESSION_*`, `HERMES_HUMAN_DELAY_*`, `AGENT_BROWSER_*`, `HERMES_TOOL_PROGRESS` (mortas) e `TERMINAL_CWD`, `MESSAGING_CWD` (depreciadas → `terminal.cwd`) | ausentes |
| C6 | Linhas herdadas do `.env.example` | procurar `TERMINAL_TIMEOUT=60`, `TERMINAL_MODAL_IMAGE=` | ausentes, salvo decisão consciente |
| C7 | Limite de iterações | `hermes config get agent.max_turns` | valor que o dono conhece (vazio = ilimitado) |
| C8 | Drain de restart | `hermes config get agent.restart_drain_timeout` | > 0 se turnos longos não podem ser cortados; unit reinstalada depois da mudança |

### 20.4 D. Modelo e provedor

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| D1 | Janela de contexto | linha "Context limit" no startup; `/status` | ≥ 64.000 e igual ao que o servidor realmente serve |
| D2 | Servidor local (se houver) | `ollama ps` ou `curl <base_url>/props` | contexto e tool calling como no cap. 8 |
| D3 | Fallback | `hermes fallback check --live` | exit `0` |
| D4 | Modelo de resumo | `hermes config get auxiliary.compression` | janela ≥ à do modelo principal |
| D5 | Credenciais | `hermes auth list` | sem `dead` ou `signed out` inesperado; logadas no usuário do serviço |
| D6 | Peso do prompt fixo | `hermes prompt-size` | compatível com a janela |

### 20.5 E. Gateway e serviço

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| E1 | Um gateway por host | `hermes gateway list` | só o do perfil default (multiplexado) |
| E2 | Estado | `hermes gateway status` | rodando, sob o supervisor esperado |
| E3 | Serviço duplicado | `systemctl --user list-units 'hermes*'` e `systemctl list-units 'hermes*'` | user **ou** system, não os dois; nenhuma `hermes.service` legada |
| E4 | Linger (user service) | `loginctl show-user <usuário> -p Linger` | `Linger=yes` |
| E5 | Docker: supervisão | `docker inspect hermes` | sem `User`, sem `Init`, entrypoint original |
| E6 | Tokens duplicados | `grep -H 'BOT_TOKEN' ~/.hermes/.env ~/.hermes/profiles/*/.env` (mostra valores: rodar só com o dono presente, sem colar a saída) | cada token em um único perfil |
| E7 | Memória | `hermes monitoring status` ou RSS do processo | estável; `agent.agent_cache.memory_high_mb` adequado ao host |

### 20.6 F. Mensageria

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| F1 | Quem pode falar | `hermes pairing list`; allowlists no `.env` | só quem o dono espera |
| F2 | Allow-all desligado | cap. 16, itens 1 e 2 | desligado |
| F3 | Admins | `allow_admin_from` definido | definido em bot com mais de um usuário |
| F4 | Plataformas pausadas | `/platform list` | nenhuma em `paused-by-breaker` |
| F5 | Webhook do Telegram | `.env` | `TELEGRAM_WEBHOOK_URL` só junto com `TELEGRAM_WEBHOOK_SECRET` |
| F6 | E-mail | `.env` | `EMAIL_AUTHSERV_ID` presente |

### 20.7 G. Sessões e banco

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| G1 | Tamanho e contagem | `hermes sessions stats` | compatível com o disco; `sessions.auto_prune` decidido |
| G2 | Filesystem | `df -T ~/.hermes` | local; se rede, `database.journal_mode: delete` |
| G3 | Estrutura | `hermes sessions repair --check-only` | sem achados |
| G4 | Um escritor | `hermes doctor` | não lista outro processo segurando o banco |
| G5 | Memória embutida | `wc -c ~/.hermes/memories/*.md` | abaixo de 2.200 / 1.375 caracteres |

### 20.8 H. Cron e automação

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| H1 | Ticker vivo | `hermes cron status` | heartbeat recente, sem `OVERDUE` |
| H2 | Saúde | `hermes cron doctor`; `hermes cron incidents` | exit `0`; sem incidente aberto |
| H3 | Jobs | `hermes cron list` | nenhum `blocked_config` ou `delivery_failed`; todo job reconhecido pelo dono |
| H4 | Jobs de intervalo | `hermes cron list` | `every Nm` trocado por expressão cron (seção 17) |
| H5 | Proteção de restart | cap. 13 | linger ligado, ou degradação aceita conscientemente |
| H6 | Hooks | `hermes hooks list`; `hermes hooks doctor`; `ls ~/.hermes/hooks/` | só o que o dono instalou e revisou |

### 20.9 I. Tools, MCP, skills, plugins

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| I1 | Servidores MCP | `hermes mcp list`; `hermes mcp test <srv>` | exit `0` em cada um; tools filtradas nos sensíveis |
| I2 | Skills | `hermes skills list`; `hermes skills audit` | só as usadas; sem achado |
| I3 | Plugins | `hermes plugins list` | só os de `plugins.enabled` que o dono reconhece |
| I4 | Supply chain | `hermes security audit` | sem vulnerabilidade aberta |
| I5 | Google Workspace | `$GSETUP --check` (cap. 12) | `AUTHENTICATED`, no perfil certo |

### 20.10 J. Rede, segurança e backup

| # | Verificar | Comando | Esperado |
|---|---|---|---|
| J1 | Portas | `ss -ltnp` | `8642`, `9119`, `9120`, `8644` só em `127.0.0.1`, salvo decisão consciente |
| J2 | Auditoria de segurança | checklist de 22 itens do capítulo 16 | todos conferidos |
| J3 | Backup | data do último `hermes backup`; cópia fora do host | recente; restauração já testada |
| J4 | Backup pré-update | `hermes config get updates.pre_update_backup` | `quick` ou `full`, nunca `off` |

### 20.11 Como reportar

Para cada achado: item do checklist, evidência (saída do comando, sem segredos), risco, correção proposta com comando, e como reverter. Separar em três grupos: **corrigir agora** (risco de perda de dados ou de exposição), **corrigir na próxima janela** e **observação**. Dizer explicitamente o que não pôde ser verificado.

## 21. Fontes, método e limites

### 21.1 Fontes

| Fonte | Onde | Uso neste documento |
|---|---|---|
| Repositório oficial | `https://github.com/NousResearch/hermes-agent` — `main` no commit `a58c96e` e tag `v0.23.6` (commit `a6d60ed`) | base de todos os capítulos |
| Documentação oficial | `https://hermes-agent.nousresearch.com/docs/` (fonte em `website/docs/` no repositório) | lida no repositório, não no site |
| Releases | `https://github.com/NousResearch/hermes-agent/releases` | seção 1 |
| Issues e PRs | `https://github.com/NousResearch/hermes-agent/issues/<número>` | seção 17 — estado conferido em 2026-12-06 |
| Arquivos de política e exemplo | `SECURITY.md`, `cli-config.yaml.example`, `.env.example`, `docker-compose.yml`, `docker/stage2-hook.sh`, `scripts/install.sh` | capítulos 3, 4, 5, 6 e 16 |

### 21.2 Método

1. A documentação do `main` foi lida por domínio, em 15 frentes. Cada frente gerou um extrato com a fonte de cada fato (`anexos/`).
2. Cada extrato foi condensado num capítulo. Os comandos, chaves e defaults de "Caminho recomendado" e "Parâmetros que mais importam" foram conferidos contra a tag `v0.23.6` com `git grep` / `git show`.
3. A conferência foi feita principalmente contra a **documentação** daquela tag. Código foi lido só onde a doc era omissa ou contraditória: parser do `hermes mcp`, do `hermes cron` e do `hermes sessions`, `hermes_cli/config_defaults.py`, `scripts/install.sh`, o fluxo do `hermes update`, `docker/stage2-hook.sh`, o `setup.py` da skill Google Workspace e `agent/turn_truncation.py`.
4. As issues da seção 17 foram abertas uma a uma no GitHub. Relatos de terceiros (blogs, fóruns, vídeos) que não puderam ser confirmados no repositório ficaram de fora.
5. Seções 19 e 20 são síntese deste documento: os comandos são os verificados nos capítulos; a ordem, os portões e os valores sugeridos são recomendação, e estão marcados como tal.

### 21.3 Limites — o que este documento não garante

- **Nada foi executado numa instalação real do Hermes.** Tudo aqui é o que a documentação e o código dizem. Saídas de comando citadas ("Esperado") vêm da doc ou do código, não de uma execução.
- **O homelab alvo é desconhecido.** Distribuição, virtualização, filesystem, provedor de LLM, plataformas e integrações não foram informados; por isso a seção 19 é uma árvore de decisão e não uma receita única. As perguntas da seção 0.5 fecham essa lacuna.
- **Cobertura parcial.** Lidos só por alto: `user-guide/desktop.md`, `user-guide/bot-mode.md`, `getting-started/nix-setup.md`, `user-guide/windows-native.md`, `developer-guide/stable-releases.md`, `developer-guide/source-update-completion.md`, `user-guide/features/extending-the-dashboard.md`, `guides/manage-hermes-cloud-with-mcp.md` e cerca de 21 páginas de plataformas de mensagem menores. Windows, macOS, Nix e Termux não estão cobertos em profundidade: o alvo é Linux.
- **Tag exata da imagem Docker** para a v0.23.6 não pôde ser confirmada no repositório; confirme no registry e prefira fixar por digest.
- **De qual ref o site de docs é publicado** (estável ou `main`) não foi verificado.
- **Marcações `[só main]`** valem para o commit `a58c96e`; o `main` avança várias vezes por dia.
- **Validade curta.** O projeto lança release a cada poucos dias (a v0.23.6 saiu 4 dias depois da v0.23.5, com ~586 PRs). Este documento envelhece a cada release; as áreas de maior risco estão listadas na seção 1.3.
- **Issues mudam de estado.** A seção 17 é um retrato de 2026-12-06: antes de aplicar um contorno, conferir se a issue foi fechada e em qual release.

### 21.4 Como revalidar depois de uma release nova

1. `git fetch --tags` num clone do repositório oficial e `git diff --stat <tag-antiga> <tag-nova> -- website/docs/` para ver quais domínios mudaram.
2. Para cada capítulo afetado, repetir a conferência dos comandos e chaves de "Caminho recomendado" e "Parâmetros" contra a tag nova.
3. Refazer a seção 1 (linha de base e deriva), reabrir cada issue da seção 17 e reler as páginas citadas na seção 18.
4. Na máquina, a hierarquia da seção 0.2 continua valendo: o que `hermes <comando> --help` e `hermes config get` dizem vence este documento.

### 21.5 Índice dos anexos

| Arquivo | Domínio | Capítulo correspondente |
|---|---|---|
| `anexos/01-configuration.md` | `config.yaml`: todas as seções e chaves | 5 |
| `anexos/02-env-e-exemplos.md` | variáveis de ambiente, `.env`, arquivos de exemplo | 6 |
| `anexos/03-cli-e-perfis.md` | comandos da CLI, slash commands, perfis | 7 |
| `anexos/04-instalacao-e-update.md` | instalação, canais, `hermes update`, desinstalação | 3 |
| `anexos/05-docker-e-deploy.md` | imagem Docker, s6, volumes, Compose | 4 |
| `anexos/06-seguranca.md` | modelo de ameaça, aprovações, sandbox, segredos | 16 |
| `anexos/07-provedores-e-modelos.md` | provedores, modelos locais, fallback, contexto | 8 |
| `anexos/08-gateway-e-mensageria.md` | plataformas de mensagem, pareamento, webhooks | 9 |
| `anexos/09-gateway-operacao.md` | multiplexação, restart, recuperação, monitoramento | 10 |
| `anexos/10-sessoes-memoria-contexto.md` | `state.db`, sessões, memória, compressão | 11 |
| `anexos/11-tools-mcp-skills.md` | tools, MCP, skills, Google Workspace | 12 |
| `anexos/12-cron-delegacao-hooks.md` | cron, delegação, hooks | 13 |
| `anexos/13-api-dashboard-plugins.md` | API server, dashboard/Webapp, plugins | 14 |
| `anexos/14-features.md` | browser, busca web, voz e demais features | 15 |
| `anexos/15-faq-arquitetura.md` | arquitetura, FAQ, troubleshooting transversal | 2 |

Os anexos foram extraídos do `main` (`a58c96e`) e **não** passaram pela conferência contra a v0.23.6 que os capítulos passaram: quando um anexo e um capítulo divergirem, vale o capítulo; quando ambos divergirem da máquina, vale a máquina.
