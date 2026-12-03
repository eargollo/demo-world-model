# Banco

Postgres 18 em Docker, sempre local.

## Regras

- Um único servidor por máquina, da `docker-compose.yml` do projeto, na porta `5437`.
- `make db-up` antes de qualquer teste; `make db-down` só quando ninguém está rodando teste.
- Banco de teste nasce de um template já migrado, um por teste; não reaproveite banco sujo.
- Migração é arquivo forward-only em `backend/internal/database/migrations`, nome `NNNN_snake_case.sql`,
  numerado sem buraco e sem reuso.
- Migrações são embutidas com `//go:embed *.sql`
  (`internal/database/migrations/migrations.go`) e aplicadas pelo runner de `internal/database`; não
  rode SQL de schema à mão.
- Migração aplicada **nunca é editada** — o runner confere o checksum.
- Mudança de schema é **sempre** migração nova. Arquivo `down` não é caminho de volta.
