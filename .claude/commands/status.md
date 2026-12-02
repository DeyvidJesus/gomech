---
description: Mostra onde o projeto está e qual é o próximo passo
---

Monte um resumo curto do estado do GoMech para o Deyvid.

1. Leia `docs/produto/roadmap.md` e identifique a semana atual pela data de hoje.
2. Rode `git status -sb` e `git log -5 --oneline` na raiz e em cada serviço disponível (`backend/`, `frontend/`, `ai/` ou os repositórios `gomech-*` lado a lado). Anote branches abertas e mudanças não commitadas.
3. Se o `gh` estiver disponível, liste PRs abertos e o resultado do último CI de cada repositório (`gh pr list`, `gh run list -L 1`).

Responda em até 15 linhas:
- **Semana atual:** itens feitos e pendentes.
- **Em andamento:** branches, PRs, CI vermelho.
- **Próximo passo:** um item só, o mais importante, com o primeiro comando ou arquivo a abrir.
- **Riscos:** algo atrasado em relação aos marcos de 31/12 e 31/01, se houver.

$ARGUMENTS
