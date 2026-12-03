# Dados financeiros

_Atualizado em 2026-12-03_

Status: **proposto** em 2026-12-03 — aguardando confirmação do dono.

Só nomes, formatos e contagens; nenhum valor foi aberto. O que é o produto desses dados está em
[produtos.md](produtos.md#fatos).

## Fatos

- **Fato** — `~/Documents/Baoba` tem 24 arquivos: 22 `.csv`, 1 `.json` e 1 `.DS_Store`; os CSV e o
  `.DS_Store` ficam na raiz da pasta, o JSON fica em `raw/`. Fonte: `find . -type f`, 2026-12-03.
- **Fato** — 19 desses CSV seguem o padrão `<TICKER>-Lot-Details.csv`, um por ativo: `BND`,
  `COIN`, `HPQ`, `NU`, `SCHB`, `SCHF`, `SCHH`, `SCHX`, `SCHZ`, `SHOP`, `VEA`, `VEU`, `VNQ`, `VO`,
  `VOO`, `VTEB`, `VTI`, `VXUS`, `VYM`. Fonte: `ls *-Lot-Details.csv`, 2026-12-03.
- **Fato** — Três CSV fogem do padrão de lote: `Budget Tiller - Transactions.csv` (1,3 MB,
  2026-09-04), `Designated_Bene_Joint_XXX663_Transactions_20261012-135700.csv` e
  `Designated Bene Joint-Positions-2026-10-12-134104.csv` (ambos 2026-10-12). Fonte: `ls -l`, 2026-12-03.
- **Fato** — O único JSON é `raw/plaid-investments-transactions-20261012-213035.json`, de
  2026-10-12; o nome indica exportação do provedor Plaid. Fonte: `ls -l raw/`, 2026-12-03.
- **Fato** — O exportador Plaid aparece na documentação do `baoba` como provedor primário nos
  EUA. Fonte: `~/src/eargollo/baoba/docs/providers/README.md`, 2026-12-03.
- **Fato** — Há um segundo acervo de futebol fora de repositório: `~/Documents/Futebola` com o
  PDF `Weights after Round 1 2026.pdf`. Fonte: `ls -la`, 2026-12-03.

## Inferências

- **Inferência** — Os arquivos são exportações manuais datadas, não uma coleta contínua: as datas
  se concentram em 2026-10-12. Com base: os fatos de nome e data.
- **Inferência** — O conjunto cobre posições e transações, com nomes de arquivo derivados de
  tickers e de contas — os mesmos insumos que o `baoba` pretende ingerir. Com base: os fatos de
  padrão de nome e o fato do provedor Plaid.

## Hipóteses

- **Hipótese** — Os CSV de lote existem para conferir custo médio por ativo.
  Como testar: comparar as colunas de um `*-Lot-Details.csv` com o que o `baoba` calcula.
