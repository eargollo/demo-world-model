# API

Contrato antes do código. OpenAPI é a fonte única.

## Regras

- Spec em `backend/internal/api/openapi.json`. Tipos e server saem de `oapi-codegen` (`v2.8.0`).
- Mudou o contrato? Edite a spec e rode `make gen` **antes** de escrever o handler.
- `make gen-check` com diff = geração esquecida; não commite.
- Handler só orquestra: valida entrada, chama serviço, devolve o tipo gerado.
- Nada de RPC ad hoc, rota fora da spec, ou JSON montado à mão para resposta de sucesso.
- Erro é JSON com `code` estável (máquina lê) e `message` legível (gente lê), no status HTTP certo.
  `code` não muda quando a mensagem melhora.
- Campo novo é opcional até existir cliente que o use; remoção obedece à mesma regra ao contrário.
