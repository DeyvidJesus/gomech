# Roadmap

Planejamento semana a semana. Só a semana atual e as próximas três ficam detalhadas; o resto mora no backlog. Ao terminar um item, marque `[x]` e, se fechou uma lacuna, atualize [jornada.md](jornada.md).

**Objetivo do ciclo:** ciclo principal pronto para pilotos (ver [DP-008](decisoes.md#dp-008-critério-de-validação)).

| Marco | Data |
| :--- | :--- |
| 3 oficinas usando com dados reais | 31/12/2026 |
| Pelo menos 1 oficina pagando | 31/01/2027 |

---

## Semana 1: 30/11 a 06/12. Destravar o piloto

- [ ] **Login multiempresa:** resolver o tenant a partir das credenciais no IAM (hoje cai no Tenant Zero). `backend` · `iam`
- [ ] **Esconder IA mock:** atrás de flag no frontend e no gateway do backend; só o chat fica visível. `frontend` `backend` · DP-005
- [ ] **Revisar o fluxo do portal de orçamento** ponta a ponta: envio do link → aprovação/recusa → status na OS. `frontend` `backend`
- [ ] **Termos de uso e política de privacidade** mínimos (emitidos pela PJ), cobrindo os dados dos clientes finais nos portais.
- [ ] **Backup do Cloud SQL** verificado e procedimento de exportação de dados de uma oficina.
- [ ] *(fora do código)* Lista das pessoas que disseram que usariam e convite para instalação.

## Semana 2: 07 a 13/12. Motor de automação mínimo

- [ ] **ADR nova:** agendador de jobs com trava distribuída (várias instâncias no Cloud Run) e registro idempotente de envios.
- [ ] **Regra 1:** orçamento em `SENT_TO_CUSTOMER` há 48h sem resposta → lembrete.
- [ ] **Regra 2:** revisão vencendo por tempo ou km → lembrete.
- [ ] **Canal:** link `wa.me` pronto para o atendente + e-mail (Resend). Sem API não oficial. DP-004
- [ ] Tela simples de "lembretes de hoje" para o atendente.

## Semana 3: 14 a 20/12. IA real onde poupa tempo

- [ ] `generate-quote-items` com modelo real (Gemini), a partir da inspeção.
- [ ] `draft-message` com modelo real, explicando o orçamento ao cliente.
- [ ] Custo por oficina medido (entitlement `AI_USAGE`) e limite por plano.
- [ ] Liberar as duas capacidades da flag depois de testadas com dados de piloto.

## Semana 4: 21 a 27/12. Resumo do dono e funil

- [ ] Resumo diário do dono (orçamentos parados, revisões vencendo, faturamento do dia) por e-mail ou link `wa.me`.
- [ ] Funil instrumentado: agendado → orçado → aprovado → entregue → voltou.
- [ ] Revisão do roadmap com o que os pilotos mostraram.

## Trilha: nota fiscal integrada (DP-009)

**Quando:** a definir com o Deyvid (antes ou depois dos pilotos de dezembro).

- [ ] **ADR nova:** escolha do provedor (Focus NFe, eNotas, PlugNotas), comparando os critérios da DP-009, com conta sandbox testada.
- [ ] Dados fiscais da oficina: regime, inscrições e certificado digital, guardados por tenant.
- [ ] Emissão da NFS-e a partir da OS fechada, com confirmação humana e disparo idempotente.
- [ ] Webhook de status do provedor (autorizada, rejeitada, cancelada) e cancelamento/reemissão pela tela da OS.
- [ ] PDF e XML enviados ao cliente e disponíveis no portal do veículo.
- [ ] NF-e das peças.

---

## Backlog (por etapa da jornada)

**Chegada**
- Agendamento pelo cliente, por link
- Pré-check-in: cliente envia placa, km e sintoma

**Diagnóstico**
- Foto e áudio pelo celular do mecânico
- Checklist por tipo de serviço
- Checklist sugerido por IA (`/diagnose` real)

**Orçamento**
- Aprovação por item no portal
- Fotos da inspeção no orçamento do cliente
- Motivo da recusa

**Execução**
- Aviso automático ao cliente quando a OS muda de etapa
- Apontamento do mecânico pelo celular
- Resumo da OS por IA

**Entrega**
- Link de pagamento Pix para o cliente final
- Garantia registrada por serviço
- Pedido de avaliação no Google

**Retorno**
- Contato pós-serviço (7 dias)
- Reativação de clientes inativos
- Recomendação de manutenção por IA

**Plataforma**
- WhatsApp Cloud API oficial com templates e opt-in
- Code splitting no frontend (bundle de 1,38 MB)
- Zerar os 75 avisos do ESLint no frontend
