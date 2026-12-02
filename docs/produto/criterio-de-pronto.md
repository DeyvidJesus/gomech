# Critério de pronto para os pilotos

A linha de chegada da construção ([DP-010](decisoes.md#dp-010-pilotos-só-com-a-jornada-completa)). Os pilotos começam quando **todos** os itens abaixo estiverem marcados. Item novo só entra aqui por decisão do Deyvid (DP nova); o que não estiver nesta lista vai para o backlog depois dos pilotos.

## Jornada

**1. Chegada**
- [ ] Cliente agenda por link, sem ligar para a oficina.
- [ ] Pré-check-in: cliente informa placa, km e sintoma antes de chegar.
- [ ] Check-in registra km e sintoma e já abre a inspeção.

**2. Diagnóstico**
- [ ] Mecânico faz a inspeção pelo celular, com fotos.
- [ ] Checklist por tipo de serviço (revisão, freio, suspensão).
- [ ] Checklist sugerido pela IA com modelo real, a partir do sintoma e do histórico do carro.

**3. Orçamento**
- [ ] Itens gerados pela IA (modelo real) a partir da inspeção, editáveis antes do envio.
- [ ] Portal do cliente com fotos, explicação simples de cada item e aprovação por item.
- [ ] Motivo da recusa registrado.
- [ ] Lembrete automático de orçamento sem resposta.

**4. Execução**
- [ ] OS em kanban ligada ao orçamento aprovado e ao estoque.
- [ ] Cliente avisado automaticamente quando a OS muda de etapa.
- [ ] Resumo da OS gerado pela IA (modelo real) para a entrega.

**5. Entrega**
- [ ] NFS-e do serviço e NF-e das peças emitidas pelo provedor integrado (DP-009), testadas nos municípios dos pilotos.
- [ ] Nota (PDF e XML) e resumo do serviço enviados ao cliente e guardados no portal do veículo.
- [ ] Cobrança por Pix.
- [ ] Garantia registrada por serviço.
- [ ] Pedido de avaliação no Google.

**6. Retorno**
- [ ] Lembrete de revisão por tempo ou km.
- [ ] Contato pós-serviço.
- [ ] Reativação de clientes sem visita há meses.
- [ ] Histórico completo no portal do veículo.

**7. Gestão do dono**
- [ ] Resumo diário (orçamentos parados, revisões vencendo, faturamento).
- [ ] Funil agendado → orçado → aprovado → entregue → voltou.

## Base

- [ ] Isolamento fail-closed e RLS ativo: várias oficinas usando ao mesmo tempo, cada uma vendo só os próprios dados, e nenhuma execução sem oficina definida enxergando dados (ADR-021).
- [ ] Onboarding da oficina em menos de 1 hora, com importação de clientes e veículos por planilha.
- [ ] Mensagens automáticas por canal oficial, com opt-in do cliente final (DP-004).
- [ ] Nenhuma funcionalidade mock visível ao usuário; custo de IA por oficina medido e dentro do preço (DP-005, DP-007).
- [ ] Termos de uso e política de privacidade publicados; backup restaurado com sucesso em teste; exportação dos dados de uma oficina.
- [ ] Telas do mecânico e portais do cliente funcionando bem no celular.

## Qualidade

- [ ] Testes de ponta a ponta cobrindo a jornada inteira, rodando na CI.
- [ ] CI verde nos 4 repositórios, sem erros de lint.
- [ ] Erros e envios monitorados, com alerta quando um job falhar.
- [ ] **Ensaio geral:** uma oficina fictícia roda uma semana completa de carros no ambiente de staging, do agendamento ao retorno, sem intervenção técnica.
