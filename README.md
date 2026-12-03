# Demo World Model

O "modelo de mundo" de um time de uma pessoa: o que está em andamento, o que já sabemos com
certeza, como trabalhamos, o que vamos construir e como tudo isso evoluiu.

Texto puro em Markdown, versionado em git. Legível por gente e por agentes.

## Comece por aqui

1. [NOW.md](NOW.md) — o painel: foco atual e projetos em andamento.
2. [way-of-working.md](way-of-working.md) — como trabalhamos.
3. Apenas os arquivos de [knowledge/](knowledge/), [projects/](projects/) ou
   [decisions/](decisions/) que a tarefa exige.
4. [features/BACKLOG.md](features/BACKLOG.md) — features planejadas, em curso e entregues.
5. [AGENTS.md](AGENTS.md) — regras para agentes que leem ou editam este repositório.

## Estrutura

```
NOW.md               painel: foco da semana, projetos ativos, bloqueios
inbox.md             captura rápida; nada aqui é verdade ainda
way-of-working.md    forma de trabalhar (rituais, regras, ferramentas)
knowledge/           fatos consolidados, um arquivo por tema
projects/            um arquivo por projeto (ativo, pausado, concluído)
features/BACKLOG.md  features planejadas, em curso e entregues
decisions/           registros de decisão (ADR), numerados e imutáveis
CHANGELOG.md         evolução do próprio world model (append-only)
```

## Ciclo de vida de uma informação

```
inbox.md  ──(revisão semanal)──►  projects/  ou  features/BACKLOG.md
                                   │
                                   ▼ (confirmado com evidência)
                              knowledge/   ◄── decisions/ (o porquê)
                                   │
                                   ▼
                              CHANGELOG.md (registro da mudança)
```

- **Inbox** é rascunho. **Projetos** e **features** são trabalho. **Knowledge** é o que já
  provamos. **Decisions** explicam por que escolhemos um caminho.
- Nada vai para `knowledge/` sem fonte ou evidência. Resumo gerado por IA não é fonte.
- Fato não se apaga: quando muda, o antigo é marcado como *superado* e aponta para o novo.

## Referências

Desenho inspirado em:
[How to Build a World Model](https://weichen221.substack.com/p/how-to-build-a-world-model),
[brain-starter](https://github.com/bwhdx/brain-starter),
[double](https://github.com/ossa-ma/double),
[Durable AI knowledge base with Markdown and Git](https://dev.to/changyou/i-built-a-durable-ai-knowledge-base-with-markdown-and-git-4fhb),
[LLM Wiki v2](https://gist.github.com/rohitg00/2067ab416f7bbe447c1977edaaa681e2).
