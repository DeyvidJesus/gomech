# Decisões de produto

Registro das decisões de produto do GoMech. Decisões de arquitetura ficam em `docs/adr/`.

**Formato:** cada decisão tem número (DP-xxx, nunca reaproveitado), data, status, a decisão e o porquê. Uma decisão revista ganha número novo, e a antiga passa a *Substituída por DP-yyy*.

**Status:**
- *Proposta*: recomendada, falta o ok do Deyvid.
- *Aceita*: confirmada.
- *Substituída*: trocada por outra DP.

As DPs abaixo saíram das análises de 01/12/2026 sobre viabilidade, público-alvo e aproveitamento do produto completo.

---

## DP-001: Promessa de venda

- **Data:** 01/12/2026 · **Status:** Proposta
- **Decisão:** o GoMech é vendido com uma promessa só: *"Sua oficina atende mais carros sem contratar mais um atendente."* Cada tela na vitrine precisa provar essa frase.
- **Por quê:** a maior dor declarada pelas oficinas é falta de mão de obra. "Gestão completa" não diferencia, porque concorrentes de R$ 59,90 a R$ 230 já têm agenda, OS e financeiro.

## DP-002: Público inicial

- **Data:** 01/12/2026 · **Status:** Proposta
- **Decisão:**
  - **Entra:** oficina mecânica independente, 2 a 5 mecânicos, ~80 a 150 carros/mês, mecânica geral e revisão (óleo, freio, suspensão), CNPJ ativo, orçamento enviado pelo WhatsApp. Pilotos no ABC paulista.
  - **Fica de fora por enquanto:** oficinas de um mecânico só (pouco volume), concessionárias (DMS homologado pela montadora), redes e franquias (venda enterprise), ERP genérico ou multissetor, funilaria, retífica, diesel pesado e motos.
- **Por quê:** é o segmento alcançável sem time comercial, com volume suficiente para o produto fazer diferença e com recorrência (revisão) para o ciclo de retorno funcionar.
- **Reavaliar redes quando:** houver 15 ou mais oficinas pagantes, nota fiscal e login multiempresa resolvido.

## DP-003: Produto completo, vitrine focada

- **Data:** 01/12/2026 · **Status:** Proposta
- **Decisão:** nenhuma funcionalidade é removida do código. O que muda é o que aparece na venda.
  - **Vitrine (o ciclo):** check-in e inspeção; orçamento com aprovação pelo portal; OS em kanban; histórico do veículo com portal do cliente; lembretes ao cliente.
  - **No produto, fora do discurso de venda:** financeiro básico (pagar/receber, caixa), estoque, ferramentas, KPIs, chat de IA.
  - **Atrás de feature flag, para um plano superior:** multi-unidade, transferências entre unidades, DRE, capacidades de IA que ainda são mock.
- **Por quê:** uma oficina de 2 a 5 mecânicos não compra DRE nem multi-unidade, e cada módulo exposto gera suporte. O ciclo é o que diferencia e o que entrega a promessa da DP-001.

## DP-004: Canal de mensagens

- **Data:** 01/12/2026 · **Status:** Proposta
- **Decisão:**
  - Sem API de WhatsApp não oficial com cliente pagante.
  - Nos pilotos, mensagens saem por link `wa.me` (o atendente clica e envia) e por e-mail.
  - Para automação de verdade, migrar para a API oficial do WhatsApp (Cloud API), com templates aprovados e opt-in do cliente final.
- **Por quê:** a API não oficial pode banir o número da oficina, que é o canal principal dela. Lembrete de revisão é mensagem de marketing e precisa de consentimento (LGPD).

## DP-005: IA

- **Data:** 01/12/2026 · **Status:** Proposta
- **Decisão:**
  - Só aparece para o usuário a capacidade de IA que usa modelo real.
  - Mantém o fluxo "IA propõe → humano confirma" (ADR-018).
  - Custo de IA medido por oficina antes de qualquer capacidade entrar na vitrine.
  - Diagnóstico é apresentado como "checklist sugerido", nunca como laudo.
  - Ordem de prioridade: itens de orçamento e mensagem ao cliente, depois resumo de OS, depois resumo diário do dono.
- **Por quê:** demo com resposta falsa destrói confiança. As três primeiras capacidades são as que mais devolvem tempo ao dono.

## DP-006: Nota fiscal

- **Data:** 01/12/2026 · **Status:** Proposta
- **Decisão:** fora do escopo dos pilotos. A oficina continua usando o emissor que já tem. Se os pilotos pedirem, integrar uma API pronta (Focus NFe, eNotas ou PlugNotas) em vez de construir emissão própria.
- **Por quê:** NFS-e muda por município e a reforma tributária está em andamento; manter emissão própria é caro. Integrar é rápido; manter é que custa.

## DP-007: Preço durante a validação

- **Data:** 01/12/2026 · **Status:** Proposta
- **Decisão:** durante os pilotos, um preço único: 30 dias grátis e depois R$ 149,90/mês. Os quatro planos continuam no código, mas não são oferecidos.
- **Por quê:** quatro planos para nenhum cliente é complexidade sem retorno. Um preço só simplifica a conversa e mede disposição de pagar.

## DP-008: Critério de validação

- **Data:** 01/12/2026 · **Status:** Proposta
- **Decisão:**
  - **Até 31/12/2026:** 3 oficinas usando com dados reais, abrindo OS toda semana.
  - **Até 31/01/2027:** pelo menos 1 oficina pagando.
  - O discurso de venda final sai das telas que essas oficinas realmente usaram.
  - **Corte:** se ninguém que disse que usaria aceitar a instalação até 31/12, parar de construir funcionalidade e voltar à descoberta (problema e distribuição).
- **Por quê:** elogio não é compromisso. Uso real e pagamento são os únicos sinais que validam.
