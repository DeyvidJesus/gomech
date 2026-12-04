# Roadmap

Construção da jornada completa até o [critério de pronto](criterio-de-pronto.md), por fases. Só a semana atual e a próxima ficam detalhadas; as fases seguintes são revisadas ao fim de cada fase. Ao terminar um item, marque `[x]` aqui e no critério de pronto e, se fechou uma lacuna, atualize [jornada.md](jornada.md).

**Objetivo:** jornada inteira funcionando bem antes de qualquer piloto ([DP-010](decisoes.md#dp-010-pilotos-só-com-a-jornada-completa)).

**Estimativa:** cerca de 14 semanas, com pilotos na segunda quinzena de março de 2027. É uma estimativa, revisada ao fim de cada fase.

| Fase | O que entrega | Duração estimada |
| :--- | :--- | :--- |
| 0. Fundação | Login multiempresa, IA mock escondida, motor de automação, canal de mensagens, armazenamento de arquivos, base de testes | 3 semanas (02/12 a 20/12) |
| 1. Chegada e diagnóstico | Agendamento por link, pré-check-in, inspeção pelo celular com fotos, checklists, checklist sugerido por IA | 2 semanas |
| 2. Orçamento | Itens por IA, portal com fotos e aprovação por item, motivo da recusa, lembrete de orçamento parado | 2 semanas |
| 3. Execução e entrega | Avisos de etapa, resumo da OS por IA, nota fiscal integrada, Pix, garantia, avaliação | 3 semanas |
| 4. Retorno e gestão | Lembrete de revisão, pós-serviço, reativação, resumo diário do dono, funil | 2 semanas |
| 5. Prontidão | Onboarding com importação, revisão mobile, monitoramento, E2E da jornada, ensaio geral | 2 semanas |

**Decisões pendentes, por fase:**
- **Fase 0:** modelo do WhatsApp oficial (número do GoMech ou número de cada oficina).
- **Fase 1, em paralelo:** provedor de nota fiscal (ADR), porque conta, certificado e homologação levam tempo.
- **Fase 3:** forma do Pix (chave da própria oficina ou gateway de pagamento).

---

## Semana atual: 30/11 a 06/12

- [x] Workspace do Claude Code, jornada, decisões (DP-001 a DP-010) e critério de pronto.
- [x] ADR-021: isolamento de tenant fail-closed (raiz #4).
- [x] Critério de pronto revisado e aprovado pelo Deyvid.
- [ ] **Isolamento fail-closed (ADR-021):** login, Google e refresh resolvendo a oficina explicitamente; sem tenant no contexto, nada é visível; rotas públicas e webhooks resolvendo a oficina pelo recurso; e-mail único no sistema. `backend` · `iam` `core`
  - [x] Passo A: diretório de login, e-mail único e refresh token com prefixo (backend #4, CI verde).
  - [ ] Passo B: Google, cadastro, rotas públicas, webhooks e listeners com resolução explícita; aviso no log quando o fallback root for usado.
  - [ ] Passo C: fallback vira fail-closed.
- [ ] **RLS ativo (ADR-021, etapa 2):** aplicação com usuário de banco não dono das tabelas e tenant definido em cada transação. `backend` `terraform`
- [ ] **Esconder IA mock** atrás de flag no frontend e no gateway; só o chat fica visível. `frontend` `backend` · DP-005
- [ ] **ADR-022: motor de automação** (agendador com trava entre instâncias do Cloud Run, regras por oficina, registro idempotente de envios).

## Próxima semana: 07/12 a 13/12

- [ ] Motor de automação implementado conforme a ADR-022, com migration do registro de envios. `backend`
- [ ] Canal de e-mail (Resend) ligado ao motor. `backend`
- [ ] DP sobre o modelo do WhatsApp oficial.
- [ ] **ADR-023: armazenamento de arquivos** (fotos da inspeção, PDF e XML das notas), isolado por tenant.
- [ ] Base de testes no frontend: Vitest e Playwright, com o primeiro teste de ponta a ponta (login → OS). `frontend`

---

## Depois dos pilotos (fora do critério de pronto)

- Assistente do mecânico, busca de vídeo e extração de documento por IA
- Recomendação de peças por IA com pedido a autopeças
- Multi-unidade, transferências e DRE na vitrine (plano superior)
- Code splitting do frontend e zerar os avisos de lint (podem entrar antes se sobrar tempo na Fase 5)
