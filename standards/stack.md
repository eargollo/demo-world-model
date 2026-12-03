# Stack

_Medido em 2026-12-03 em `~/src/eargollo/baoba`; caminhos relativos a esse repositório._

Versões fixas. Cada linha aponta o arquivo onde foi observada.

| Item | Versão | Fonte |
|---|---|---|
| Go | `go 1.26.0`, `toolchain go1.27.4` | `backend/go.mod:3` e `:5` |
| Postgres | `18-alpine` | `docker-compose.yml:5` |
| Porta do Postgres | `5437` | `docker-compose.yml:11` |
| oapi-codegen | `v2.8.0` | `backend/go.mod:29` e diretiva `tool` na `:49` |
| Next | `16.4.6` | `web/package.json`, `dependencies` |
| React e React DOM | `19.3.1` | `web/package.json`, `dependencies` |
| Tailwind | `4.3.4`, com `@tailwindcss/postcss` `4.3.5` | `web/package.json`, `devDependencies` |
| TypeScript | `7.0.2` | `web/package.json`, `devDependencies` |
| Node, mínimo | `>=26` | `web/package.json`, `engines` |
| Toolchain da máquina | Go 1.27.1, Node v26.8.1 | `go version`, `node -v`, 2026-12-03 |

## Regras

- `backend/go.mod` sempre declara `go` **e** `toolchain`; subir versão é mudança explícita, não sobra
  de `go mod tidy`.
- Dependência crítica no `package.json` (Next, React, React DOM, Tailwind, TypeScript) vai **sem `^` e
  sem `~`**. O observado ainda usa `^`: dívida aceita na
  [ADR 0002](../decisions/0002-divida-tecnica-do-baoba.md), paga pela feature que tocar o arquivo,
  que fixa a versão da tabela.
- Lockfile versionado; `npm ci` é o instalador.
- Versão nova só entra atualizando a linha desta tabela com fonte e data.
