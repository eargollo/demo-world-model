# Ambiente local

_Atualizado em 2026-12-03_

Status: **proposto** em 2026-12-03 — aguardando confirmação do dono.

## Fatos

- **Fato** — A máquina de trabalho é macOS (`Darwin arm64`), versão 27.2.1, com shell padrão
  `/bin/zsh`. Fonte: `uname -sm`, `sw_vers -productVersion`, `echo $SHELL`, 2026-12-03.
- **Fato** — Ferramentas disponíveis no `PATH` via Homebrew: `python3`, `node`, `npm`, `gh`, `rg`.
  `docker` está em `/usr/local/bin/docker`. Fonte: `command -v` para cada uma, 2026-12-03.
- **Fato** — `git` é 2.55.0. Fonte: `git --version`, 2026-12-03.
- **Fato** — O prefixo do Homebrew é `/opt/homebrew`. Fonte: `brew --prefix`, 2026-12-03.
- **Fato** — Versões instaladas: Go 1.27.1, Node v26.8.1, Python 3.14.7, Docker 29.3.1.
  Fonte: `go version`, `node --version`, `python3 --version`, `docker --version`, 2026-12-03.
- **Fato** — O contêiner do volume raiz tem 460 GiB, com 13 GiB usados e 118 GiB livres (~~120 GiB
  livres~~ — superado por [medição atual](ambiente-local.md#fatos) em 2026-12-03); os valores de
  `df` não somam ao tamanho total. Fonte: `df -h /`, 2026-12-03.
- **Fato** — `~/src` ocupa 18 GB e contém 42 repositórios git em até três níveis de profundidade,
  incluindo os próprios forks e clones: 40 dentro de `~/src/eargollo` e 2 de primeiro nível
  (`learn-tailwind`, `smokeping`) (~~enumerava 40 no total: 34 em `eargollo` e 8 de primeiro nível
  — `WillFr`, `environment`, `get-bb`, `hybridgroup`, `learn-tailwind`, `powerline`, `smokeping`,
  `tmp`~~ — superado por [medição atual](ambiente-local.md#fatos) em 2026-12-03). Fonte: `du -sh`,
  `find ~/src -maxdepth 3 -name .git -type d`, 2026-12-03.
- **Fato** — Há um gitignore global em `~/.config/git/ignore` com `**/.claude/settings.local.json`
  e `**/.claude/.cc-writes/`. No repositório local, o `futebola` ignora `.claude/*` (exceto
  `.claude/skills/`); o `baoba` versiona `.claude/agents/`. Fonte: `cat ~/.config/git/ignore`,
  `git check-ignore -v`, `git ls-files`, 2026-12-03.

## Inferências

- **Inferência** — Dá para rodar automação local (scripts Python/Node) sem instalar nada novo.
  Com base: os fatos sobre ferramentas e versões disponíveis.
- **Inferência** — O disco livre é suficiente para builds e containers das duas stacks (Go e
  Next.js), já que 118 GiB estão livres. Com base: o fato de espaço em disco.
- **Inferência** — O trabalho acontece majoritariamente em repositórios git locais, com worktrees
  paralelos: 105 no `baoba` e 39 diretórios em `.worktrees/` no `futebola`. Com base: os fatos de
  `~/src` e [produtos.md](produtos.md#fatos).

## Hipóteses

- **Hipótese** — O paralelismo de worktrees é sustentado por agentes rodando em várias tarefas ao
  mesmo tempo. Como testar: correlacionar nomes de worktree com branches abertas por agente.
