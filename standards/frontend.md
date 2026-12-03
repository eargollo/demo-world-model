# Frontend

React 19 + Tailwind 4. Next é só o shell de rotas.

## Regras

- Componente novo é function component + Tailwind; nada de CSS solto, nem biblioteca de UI nova sem
  ADR.
- **Todo dado vem da API.** Sem leitura de banco no cliente e sem fixture embutida em produção.
  Fixture só em teste e no gerador de screenshots.
- Toda tela que busca dado tem os três estados: **carregando**, **vazio** e **erro**, com ação de
  recuperação no erro.
- Estado vazio diz o que fazer, não só "nada aqui".
- Erro da API mostra `title` e `detail`; `code` decide o tratamento, nunca o texto.
- Nada de `useEffect` para buscar: dado vem de server component, loader ou uma única camada de fetch.
