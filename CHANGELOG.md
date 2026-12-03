# Evolução do World Model

Append-only. Uma entrada por mudança relevante de estrutura, processo ou conhecimento.
Mais recente no topo.

## 2026-12-03

- `standards/api.md` passou a exigir erro `application/problem+json` (RFC 9457) com `code` estável,
  alinhando o standard ao `baoba`: `standards/frontend.md` consome `title`/`detail` e decide pelo
  `code`.
- [ADR 0002](decisions/0002-divida-tecnica-do-baoba.md) aceita como dívida datada o `^` em
  dependência crítica do `web/package.json` e os pacotes planos sem `internal/platform`, com
  correção "ao tocar a área"; `standards/{stack,modulos}.md` linkam a ADR.

- Standards de engenharia criados em `standards/` (`README`, `stack`, `banco`, `api`, `frontend`,
  `modulos`): feature e fatia citam os standards que tocam, desvio exige ADR em `decisions/`.
- `AGENTS.md` ganhou a regra de standards e a pasta na tabela; skills `funcionalidade`,
  `fatiar-feature` e `leader` passaram a exigir a citação e a reprovar desvio sem ADR.
- `knowledge/stack.md` recebeu as versões fixas medidas, com arquivo-fonte, e linka
  `standards/stack.md` como decisão vigente.
- Rodada de fechamento das falhas da auditoria `959ba16`: promoção de temas passa a exigir
  confirmação do dono, na revisão semanal, com o rascunho morando em `knowledge/` com
  `Status: proposto`; terceira decisão pendente registrada no `NOW.md`; `~~superação~~` nos números
  que `a2ad497` e a auditoria trocaram; `CHANGELOG.md` recebeu a entrada que faltava de `a2ad497`;
  fonte única de toolchain (`stack.md` linka `ambiente-local.md`) e do PDF de `~/Documents/Futebola`
  (`dados-financeiros.md` e `projects/futebola.md` linkam `produtos.md`); inferência de
  `rotina.md` com base explícita; `knowledge/world-model.md` ganhou `## Inferências` e
  `## Superados`; objetivos de `projects/{baoba,futebola,laura}` ganharam base, "ABNT" saiu de
  `laura`; `inbox.md`, `README.md`, `NOW.md` e `features/BACKLOG.md` acertados (ordem de leitura,
  `_(vazio)_` abaixo de `## Triados`, F-002 só `entregue`).
- `a2ad497` — fatos voláteis atualizados sem registro no changelog: `repositorio.md` 5→6 commits e
  18→24 arquivos versionados; `ambiente-local.md` 120→118 GiB livres e enumeração de `~/src`
  reescrita (42 = 34 em `eargollo` + 8 de primeiro nível); `dados-financeiros.md` deixou de dizer
  que os 24 arquivos estão em `raw/`; `produtos.md` deixou de atribuir PDFs a `~/Documents/Baoba`.
- Auditoria do world model: fatos voláteis remedidos e corrigidos (ver abaixo), link de
  `knowledge/README.md` e âncoras conferidos, nenhum quebrado. Os valores antigos foram
  substituídos no lugar, sem `~~`: `repositorio.md` 5→6 commits; `ambiente-local.md` 120→118 GiB
  livres e enumeração de `~/src` reescrita (42 repositórios = 34 em `eargollo` + 8 de primeiro
  nível); `dados-financeiros.md` deixou de dizer que os 24 arquivos estão em `raw/`;
  `produtos.md` deixou de atribuir PDFs a `~/Documents/Baoba`.
- F-002 movida para "Entregues"; `NOW.md` reescrito com os quatro projetos e as duas decisões
  pendentes (qual meta do `baoba` está ativa; se o `futebola` está em manutenção).
- `projects/{baoba,futebola,laura}` deixaram de repetir contagens de `knowledge/`: os números
  ficam em `stack.md` e `produtos.md`, no projeto só o link e o que é específico.
- `README.md` inclui `projects/` na ordem de leitura.
- Fontes de `Fato` datadas em `knowledge/repositorio.md` e `knowledge/rotina.md`.
- F-002 entregue: `knowledge/` ganhou `produtos`, `stack` e `dados-financeiros`, e
  `ambiente-local` foi ampliado com medições — todos propostos, com fonte datada.
- Projetos reais abertos: `baoba`, `futebola` e `laura`.
- Inbox triado e vazio; o item de exemplo virou F-004 descartada (a visão equivalente é por produto).
- `knowledge/README.md` reorganizado em mundo do dono e sistema; links relativos conferidos.

- F-002 em curso: temas `ambiente-local`, `repositorio` e `rotina` criados em `knowledge/`, com
  fatos e fontes, marcados como propostos (sem promoção automática).
- `knowledge/world-model.md` deixou de duplicar a hipótese da revisão semanal, que passou para
  `knowledge/rotina.md`.
- Repositório publicado em https://github.com/eargollo/demo-world-model (público, por ser uma demo).
- Feature F-001 entregue.
- Estrutura inicial: `NOW.md`, `inbox.md`, `way-of-working.md`, `knowledge/`, `projects/`,
  `features/`, `decisions/`.
- Decisão [0001](decisions/0001-markdown-e-git.md): Markdown e git como base.
- Projeto [World Model](projects/world-model.md) iniciado; feature F-001 em curso.
