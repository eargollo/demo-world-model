# Stack

_Atualizado em 2026-12-03_

Status: **proposto** em 2026-12-03 — aguardando confirmação do dono.

Contagens de arquivo por extensão, medidas em 2026-12-03 com `find … | wc -l`, ignorando
`.git/` e (no `futebola`) `.worktrees/`.

## Fatos

- **Fato** — Em `~/src/eargollo/baoba`: 14.464 arquivos `.go`, 3.017 `.tsx` e 1.509 `.sql`. O
  backend é Go (`backend/go.mod`) e o frontend é Next.js (`web/next.config.ts`). Fonte:
  `find`/`wc -l`, `ls backend web`, 2026-12-03.
- **Fato** — O `baoba` tem `Makefile` com 35 alvos (entre eles `db-up`, `check`, `coverage`,
  `db-janitor`) e `docker-compose.yml` com Postgres de teste na porta 5437. Fonte: `grep` no
  `Makefile`, `README.md`, 2026-12-03.
- **Fato** — O `baoba` tem 4 workflows de CI: `ci.yml`, `release.yml`, `secret-scan.yml`,
  `vuln.yml`. Fonte: `ls .github/workflows`, 2026-12-03.
- **Fato** — Em `~/src/eargollo/futebola`: 396 `.go`, 86 `.tsx`, 86 `.swift`; backend Go, web
  Next.js e app iOS em Swift. Tem 2 workflows de CI (`ci.yml`, `release.yml`) e exige `make check`
  antes de cada commit. Fonte: `find`/`wc -l`, `ls .github/workflows`, `CLAUDE.md`, 2026-12-03.
- **Fato** — `~/src/get-bb/bb` é monorepo pnpm (`pnpm-workspace.yaml`) em TypeScript, com
  `apps/`, `packages/`, `plugins/`. Fonte: `ls`, 2026-12-03.
- **Fato** — Toolchain instalado: Go 1.27.1, Node v26.8.1, Python 3.14.7, Docker 29.3.1,
  git 2.55.0. Fonte: `go version`, `node --version`, `python3 --version`, `docker --version`,
  `git --version`, 2026-12-03.
- **Fato** — `~/src` tem 4 dumps `.sql.gz`: `futebola-20260710.sql.gz` (166 MB), `umami-…`
  (57 KB), `vikunja-…` (126 KB) e `postgres-…` (442 B), todos de 2026-07-10. Fonte: `ls -l`, 2026-12-03.

## Inferências

- **Inferência** — Go + Next.js + Postgres é o padrão das duas frentes de software; o iOS em
  Swift é exclusivo do `futebola`. Com base: os fatos de contagem por extensão.
- **Inferência** — Há padrão de qualidade comum aos dois repositórios: CI, `Makefile` e
  verificação local antes de commit. Com base: os fatos de CI e de `make check`.
- **Inferência** — O ambiente suporta compilar e rodar as duas stacks sem instalação nova. Com
  base: os fatos de toolchain.

## Hipóteses

- **Hipótese** — As duas frentes compartilham convenções por causa do mesmo autor e do mesmo
  ferramental, não por biblioteca comum. Como testar: procurar pacote interno compartilhado
  entre `baoba` e `futebola`.
