---
description: Mostra onde o projeto está e qual é o próximo passo
---

Monte um resumo curto do estado do GoMech para o Deyvid.

1. Leia `docs/produto/roadmap.md` e identifique a fase e a semana atuais pela data de hoje. Leia `docs/produto/criterio-de-pronto.md` e conte quantos itens já estão marcados.
2. Rode `git status -sb` e `git log -5 --oneline` na raiz e em cada serviço disponível (`backend/`, `frontend/`, `ai/` ou os repositórios `gomech-*` lado a lado). Anote branches abertas e mudanças não commitadas.
3. Se o `gh` estiver disponível, liste PRs abertos e o resultado do último CI de cada repositório (`gh pr list`, `gh run list -L 1`).

Responda em até 15 linhas:
- **Fase e semana atuais:** itens feitos e pendentes; progresso no critério de pronto (ex.: 12 de 40).
- **Em andamento:** branches, PRs, CI vermelho.
- **Próximo passo:** um item só, o mais importante, com o primeiro comando ou arquivo a abrir.
- **Riscos:** fase atrasada em relação à estimativa do roadmap, ou escopo entrando fora do critério de pronto.

$ARGUMENTS
