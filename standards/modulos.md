# Módulos

Um pacote por domínio em `backend/internal/<dominio>`.

Hoje o `baoba` tem pacotes planos (`holdings`, `lots`, `portfolios`…); a divisão em camadas é o alvo
e pacote existente migra quando uma feature passar por ele — dívida aceita na
[ADR 0002](../decisions/0002-divida-tecnica-do-baoba.md). Pacote novo já nasce em camadas.

## Regras

- Cada domínio tem as camadas `api` (transporte), `service` (regra) e `store` (persistência). `api`
  não fala com `store` direto.
- Domínio não importa domínio irmão. O que é comum desce para `internal/platform`.
- `internal/platform` não conhece domínio.
- Travessia entre domínios só por interface pequena, declarada no consumidor.
- Regra que dois domínios precisam mora no dono do dado; o outro chama.

## Ainda em aberto

Detalhamento fino (nomes de pasta, contratos de interface, limite de `platform`) fica para depois —
não invente estrutura antes da primeira feature que precise dela.
