# Ambiente local

_Atualizado em 2026-12-03_

Status: **proposto** em 2026-12-03 — aguardando confirmação do dono.

## Fatos

- **Fato** — A máquina de trabalho é macOS (`Darwin arm64`), versão 27.2.1, com shell padrão
  `/bin/zsh`. Fonte: `uname -sm`, `sw_vers -productVersion`, `echo $SHELL`, 2026-12-03.
- **Fato** — Ferramentas disponíveis no `PATH` via Homebrew: `python3`, `node`, `npm`, `gh`, `rg`.
  `docker` está em `/usr/local/bin/docker`. Fonte: `command -v` para cada uma, 2026-12-03.
- **Fato** — `git` é 2.55.0. Fonte: `git --version`, 2026-12-03.

## Inferências

- **Inferência** — Dá para rodar automação local (scripts Python/Node) sem instalar nada novo.
  Base: o item acima sobre ferramentas disponíveis.

## Hipóteses

- _(nenhuma ainda)_
