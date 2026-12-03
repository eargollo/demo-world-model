# Regras para agentes

Este repositório é a fonte única de verdade do time. Leia pouco, leia o certo, edite com cuidado.

## Ordem de leitura

1. `NOW.md` — sempre.
2. `way-of-working.md` — antes de propor qualquer mudança de processo.
3. Apenas os arquivos de `knowledge/`, `projects/` ou `decisions/` que a tarefa exige.
4. [`standards/`](standards/) antes de propor feature, fatia ou código.

## O que cada pasta aceita

| Local | Pode criar | Pode editar | Pode apagar |
|---|---|---|---|
| `inbox.md` | sim | sim | sim, após triagem |
| `NOW.md` | — | sim | linhas obsoletas |
| `projects/`, `features/` | sim | sim | não; mude o status |
| `knowledge/` | só com fonte | só com fonte | não; marque como superado |
| `decisions/` | sim | não (só o status) | não |
| `standards/` | sim | sim | não; supere com ADR |
| `CHANGELOG.md` | só acrescentar | não | não |

## Regras

- **Standards**: feature e fatia seguem [`standards/`](standards/) e citam os que tocam; desvio
  exige ADR em [`decisions/`](decisions/).
- **Fonte única**: cada fato vive em um só lugar. Nos outros, use link.
- **Tipo de afirmação**: em `knowledge/`, todo item é `Fato`, `Inferência` ou `Hipótese`.
  Só `Fato` exige fonte verificável; os outros dizem de onde vieram.
- **Sem promoção automática**: agente propõe; o dono confirma antes de algo entrar em `knowledge/`.
- **Superação, não exclusão**: ao mudar um fato, mantenha o antigo como
  `~~texto~~ — superado por [novo](...) em AAAA-MM-DD`.
- **Datas** sempre em `AAAA-MM-DD`.
- **Registre** toda mudança estrutural ou de conhecimento em `CHANGELOG.md`.
