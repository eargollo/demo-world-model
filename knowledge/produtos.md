# Frentes ativas

_Atualizado em 2026-12-03_

Status: **proposto** em 2026-12-03 — aguardando confirmação do dono.

Inventário do que existe em disco, medido em 2026-12-03. Linguagens e ferramentas ficam em
[stack.md](stack.md); os dados financeiros em [dados-financeiros.md](dados-financeiros.md).

## Fatos

- **Fato** — `~/src/eargollo/baoba` é uma ferramenta de finanças pessoais cujo `README.md` se
  declara na "investigation phase" (APIs de banco, cartão e corretora; acesso somente leitura).
  Tem `docs/goals/` com 7 objetivos e 1 índice (`agentic-consulting`, `expense-tracking`,
  `harvesting`, `net-worth`, `net-worth-history`, `rebalancing`, `security`) e `docs/providers/`
  com 6 provedores avaliados (`fidelity`, `plaid`, `pluggy`, `simplefin`, `snaptrade`, `teller`).
  Fonte: `README.md`, `ls docs/goals docs/providers`, `head docs/goals/net-worth.md`, 2026-12-03.
- **Fato** — O `baoba` tem 413 branches locais, 1.412 commits desde 2026-10-01 e 105 worktrees
  registrados; o último commit é de 2026-11-16. Fonte: `git branch`, `git log --since`,
  `git worktree list`, 2026-12-03.
- **Fato** — `~/src/eargollo/futebola` é um sistema de futebol com backend, web e app iOS
  (`ios/Futebola.xcodeproj`), releases tagueadas e `RELEASE_PLAN.md`. Fonte: `ls ios`,
  `ls .github/workflows`, 2026-12-03.
- **Fato** — O `futebola` tem 518 branches (locais + remotas), 39 diretórios em `.worktrees/` e
  5 commits desde 2026-10-01; o último commit é de 2026-10-25. Fonte: `git branch -a`,
  `ls .worktrees`, `git log`, 2026-12-03.
- **Fato** — `~/Documents/Projects/laura` reúne um trabalho escolar em alemão sobre
  "Advertising the American Dream": 6 arquivos datados de 2026-11-06 a 2026-11-08 (3 `.docx`,
  2 `.pdf`, 1 `.ris` de importação Zotero). Fonte: `ls -la`, 2026-12-03.
- **Fato** — `~/Documents/Futebola` tem 1 arquivo, o PDF `Weights after Round 1 2026.pdf`
  (5 páginas), de 2026-02-03. Fonte: `ls -la`, `mdls -name kMDItemNumberOfPages`, 2026-12-03.
- **Fato** — `~/src/get-bb/bb` é um monorepo pnpm do próprio BB, com `apps/`, `packages/`,
  `plugins/` e `qa/`; último commit em 2026-11-11. Fonte: `ls`, `git log`, 2026-12-03.
- **Fato** — `~/src/eargollo` tem 40 diretórios de primeiro nível, todos repositórios git;
  `~/src/eargollo/vitara` tem 1 commit ("Initial commit", 2026-04-11) e
  `~/src/eargollo/climbing` tem 1 ("Moving rectangle", 2024-08-07). Fonte: `ls -d */`,
  `find -maxdepth 3 -name .git`, `git log`, 2026-12-03.

## Inferências

- **Inferência** — `baoba` e `futebola` são as duas frentes de maior volume de trabalho recente
  (commits, branches e worktrees). Com base: os dois primeiros fatos.
- **Inferência** — O `futebola` está em ritmo menor que o `baoba`: 5 contra 1.412 commits no
  mesmo recorte, e último commit 3 semanas mais antigo. Com base: os mesmos dois fatos.
- **Inferência** — As exportações de `~/Documents/Baoba` e o PDF em `~/Documents/Futebola` são
  insumos, não produtos: ficam fora de qualquer repositório e não têm versionamento. Com base: os
  fatos de `Documents`.

## Hipóteses

- **Hipótese** — O `futebola` está em fase de manutenção, não de construção.
  Como testar: comparar commits das últimas 4 semanas com as 4 anteriores.
- **Hipótese** — O trabalho da `laura` é pontual e termina com a entrega do documento.
  Como testar: observar se os arquivos param de mudar após a data de entrega.
