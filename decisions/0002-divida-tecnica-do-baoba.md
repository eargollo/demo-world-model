# 0002 — Dívida técnica do baoba contra os standards

- **Data:** 2026-12-03
- **Status:** aceita
- **Dono:** time

## Contexto

O [`standards/`](../standards/) nasceu agora, com o `baoba` já em andamento e codebase existente.
Duas divergências apareceram na comparação e não têm conserto barato: o `web/package.json` usa `^`
em dependência crítica, contra [`stack.md`](../standards/stack.md), e os pacotes do backend são
planos (`holdings`, `lots`, `portfolios`…), sem as camadas e sem `internal/platform` exigidas por
[`modulos.md`](../standards/modulos.md).

As duas são estruturais e alheias à feature em curso. Corrigi-las junto com qualquer entrega
mistura refatoração com funcionalidade e atrasa o que o projeto precisa mostrar.

## Decisão

Aceitar as duas divergências como **dívida datada**, com correção "ao tocar a área": a próxima
feature que mexer em `web/package.json` fixa as versões da tabela de `stack.md`; a próxima que criar
pacote já nasce nas camadas de `modulos.md`; pacote existente só migra quando aquela feature passar
por ele — migrar pacote antigo não vira feature própria.

O terceiro ponto, formato de erro, não é dívida: o `baoba` já usa `application/problem+json` e o
standard passou a adotá-lo ([`api.md`](../standards/api.md)).

## Alternativas consideradas

- Corrigir tudo agora — alinha o repositório de uma vez, mas para a entrega e mistura refatoração
  com feature.
- Ignorar sem registro — não custa nada hoje, mas perde o rastro: a divergência vira surpresa na
  revisão e o standard parece não valer para o código que já existe.

## Consequências

- A dívida aparece no primeiro contato com a área: quem abrir `web/package.json` ou criar pacote é
  obrigado a resolver, sem trabalho avulso.
- `baoba` segue fora do standard em dois pontos até lá; o desvio está registrado, então não reprova
  na revisão.
- O `standards/` não precisa esperar o `baoba`: vale do dia em diante, e a dívida se paga sozinha
  conforme as áreas são tocadas.
- Migração de pacote antigo pode arrastar vizinhos; ao tocar numa área, o raio da mudança vale mais
  que o calendário.
