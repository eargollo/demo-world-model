# API

Contrato antes do código. OpenAPI é a fonte única.

## Regras

- Spec em `backend/internal/api/openapi.json`. Tipos e server saem de `oapi-codegen` (`v2.8.0`).
- Mudou o contrato? Edite a spec e rode `make gen` **antes** de escrever o handler.
- `make gen-check` com diff = geração esquecida; não commite.
- Handler só orquestra: valida entrada, chama serviço, devolve o tipo gerado.
- Nada de RPC ad hoc, rota fora da spec, ou JSON montado à mão para resposta de sucesso.
- Erro é `application/problem+json` ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)): corpo com
  `type`, `title`, `status`, `detail` e o membro extra **`code` estável** que a máquina lê. `code`
  não muda quando o texto de `detail` melhora. Status HTTP é o do problema; `status` do corpo repete.
- `type` aponta para URI que documenta o `code`; `title` é o nome curto do problema, estável como o
  `code`; `detail` é a ocorrência, livre para melhorar.
- Campo novo é opcional até existir cliente que o use; remoção obedece à mesma regra ao contrário.
