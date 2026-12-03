# Standards de engenharia

Regras que toda feature e toda fatia cumprem. Uma linha por standard.

| Standard | Vale para |
|---|---|
| [stack.md](stack.md) | linguagens, versões e onde fixá-las |
| [banco.md](banco.md) | schema, migrações e banco de teste |
| [api.md](api.md) | contrato OpenAPI, geração e erros |
| [frontend.md](frontend.md) | telas, dados e estados |
| [modulos.md](modulos.md) | fronteira entre domínios |

## Regra

- Toda feature e toda fatia **citam os standards que tocam** e dizem como os cumprem.
- Desvio só vale com ADR em [`decisions/`](../decisions/); sem ADR, o desvio reprova na revisão.
- Feature ou fatia que ignora um standard sem dizer é recusada no portão.
