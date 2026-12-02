# Jornada do carro na oficina

O GoMech é construído em torno do ciclo do carro, não em torno de módulos. Cada etapa responde a um momento real do dono da oficina e do cliente dele. Para cada etapa: o que já existe no código, o que falta e onde a IA entra.

Levantamento feito em 02/12/2026 sobre o `master` dos três serviços. Atualize este documento quando uma lacuna for fechada.

```text
Chegada → Diagnóstico → Orçamento → Execução → Entrega → Retorno
                                                         ↘ (volta para Chegada)
                       Gestão do dono (atravessa todas as etapas)
```

## 1. Chegada: agendamento e check-in

**Momento:** o cliente liga ou manda WhatsApp; o carro chega e alguém anota tudo à mão.

- **Existe:** agendamentos (`AppointmentController`, migration V8) e check-in no módulo `operations`; cadastro de cliente e veículo com quilometragem (`crm`).
- **Falta:**
  - agendamento pelo próprio cliente, por link;
  - pré-check-in em que o cliente envia antes placa, km e sintoma.
- **IA:** transformar o relato do cliente ("barulho quando freio") num pré-diagnóstico para o mecânico.

## 2. Diagnóstico e inspeção

**Momento:** o mecânico olha o carro e precisa registrar o que viu sem largar a ferramenta.

- **Existe:** inspeções (`InspectionController`, V9) com itens e `photo_urls`; endpoint `/diagnose` no serviço de IA (ainda mock).
- **Falta:**
  - captura de foto e áudio pelo celular do mecânico, direto na inspeção;
  - checklist por tipo de serviço (revisão, freio, suspensão).
- **IA:** sugerir o checklist a partir dos sintomas e do histórico do carro. Posicionar como "checklist sugerido", não como diagnóstico (responsabilidade técnica fica com o mecânico).

## 3. Orçamento e aprovação

**Momento:** montar o orçamento toma tempo e o cliente demora ou esquece de responder.

- **Existe:**
  - orçamentos com status `DRAFT`, `SENT_TO_CUSTOMER`, `APPROVED`, `REJECTED`, `EXPIRED`;
  - portal público de aprovação (`PublicQuoteController`, rota `portal.quotes.$id`) com assinatura;
  - endpoint de IA `generate-quote-items` (mock).
- **Falta:**
  - aprovação por item (hoje o portal aprova ou recusa o orçamento inteiro);
  - fotos da inspeção visíveis no orçamento do cliente;
  - **lembrete automático** quando o orçamento fica em `SENT_TO_CUSTOMER` sem resposta e antes de `EXPIRED`;
  - registrar o motivo da recusa.
- **IA:** montar os itens a partir da inspeção; explicar cada item em linguagem simples para o cliente (`draft-message`).

## 4. Execução

**Momento:** o carro está no elevador e o cliente liga perguntando "já ficou pronto?".

- **Existe:** ordens de serviço em kanban, baixa de estoque, controle de ferramentas.
- **Falta:**
  - aviso automático ao cliente quando a OS muda de etapa;
  - apontamento do mecânico pelo celular.
- **IA:** resumo da OS pronto para a entrega (`summarize-work-order`, mock).

## 5. Entrega

**Momento:** cobrar, explicar o que foi feito e garantir que o cliente volte.

- **Existe:** financeiro (contas a receber).
- **Falta:**
  - nota fiscal (NFS-e do serviço e NF-e das peças) emitida pelo GoMech via provedor integrado, enviada ao cliente e guardada no portal do veículo ([DP-009](decisoes.md#dp-009-nota-fiscal-integrada-por-provedor-terceiro));
  - link de pagamento (Pix) para o cliente final;
  - resumo do serviço enviado ao cliente;
  - garantia registrada por serviço;
  - pedido de avaliação no Google.

## 6. Retorno

**Momento:** o cliente some depois do serviço e só volta quando quebra de novo, às vezes em outra oficina.

- **Existe:** histórico do veículo com portal público (`VehicleHistoryController`, rota `portal.vehicles.$id.history`) e quilometragem no cadastro.
- **Falta (principal lacuna do produto):**
  - não existe nenhum job agendado no backend (nenhum `@Scheduled`), então **não há follow-up automático de nenhum tipo**;
  - lembrete de revisão por tempo ou km;
  - contato pós-serviço (ex.: 7 dias depois);
  - reativação de clientes sem visita há meses.
- **IA:** recomendação de manutenção (`/recommendations/maintenance`, mock) alimentando o lembrete.

## 7. Gestão do dono

**Momento:** o dono não tem tempo de abrir relatório.

- **Existe:** KPIs e relatórios (`analytics`), financeiro completo (fluxo de caixa, DRE), endpoint `/analytics/insights` (mock).
- **Falta:** um resumo diário que chega até ele, sem precisar abrir o sistema.
- **IA:** "3 orçamentos parados somam R$ 4.200; 12 clientes vencem a revisão este mês."

## Por baixo da jornada

### Motor de automação (não existe)

Os ~40 eventos de domínio já existem. Faltam:

- um agendador de jobs com controle de concorrência (o backend roda em várias instâncias no Cloud Run);
- regras configuráveis por oficina, como "orçamento enviado há 48h sem resposta → lembrete";
- registro de cada envio (idempotência e auditoria).

### Canal de mensagem

- `WhatsAppService` (`core/notification`) existe, mas **nada o chama**. A integração atual usa API não oficial (Evolution/Z-API), com risco de banimento do número da oficina.
- E-mail via Resend está documentado em `docs/integrations-resend-whatsapp.md`.
- Direção em [DP-004](decisoes.md#dp-004-canal-de-mensagens).

### IA

Serviço em `ai/` com 11 capacidades. Estado real em 02/12/2026:

| Capacidade | Endpoint | Modelo real? |
| :--- | :--- | :--- |
| Chat | `/chat` | Sim (Gemini) |
| Diagnóstico | `/diagnose` | Não (mock) |
| Itens de orçamento | `/generate-quote-items` | Não (mock) |
| Mensagem ao cliente | `/draft-message` | Não (mock) |
| Resumo de OS | `/summarize-work-order` | Não (mock) |
| Manutenção recomendada | `/recommendations/maintenance` | Não (mock) |
| Peças recomendadas | `/recommendations/parts` | Não (mock) |
| Insights | `/analytics/insights` | Não (mock) |
| Assistente do mecânico, busca de vídeo, extração de documento | `/mechanic-assist`, `/video-search`, `/extract` | Não (mock) |

Regras: só expor ao usuário o que usa modelo real; manter "propõe → humano confirma"; medir custo por oficina (o entitlement `AI_USAGE` já existe). Ver [DP-005](decisoes.md#dp-005-ia).

### Outras lacunas transversais

- **Isolamento fail-open:** quando uma execução não tem tenant no contexto (rotas públicas, login, webhooks, listeners), o Hibernate usa o Tenant Zero, que é tratado como "root" e enxerga os dados de todas as oficinas. O login funciona hoje justamente por isso. Além disso, o RLS do PostgreSQL está definido e testado isoladamente, mas não está ativo: a aplicação nunca define `app.current_tenant` e conecta como dona das tabelas. E o e-mail só é único dentro de cada oficina. Tratado na ADR-021.
- **Nota fiscal:** ainda não emitimos. A emissão será integrada por um provedor terceiro, dentro da plataforma, sem emissão própria. Ver [DP-009](decisoes.md#dp-009-nota-fiscal-integrada-por-provedor-terceiro).
- **Preparo para dados reais:** termos de uso, política de privacidade (LGPD dos clientes finais que aparecem nos portais), backup e exportação.
