---
description: Cria uma nova ADR em docs/adr seguindo as convenções do projeto
argument-hint: <tema da decisão de arquitetura>
---

Crie uma ADR para: $ARGUMENTS

1. Liste `docs/adr/` e use o próximo número livre (`ADR-0NN`). Números nunca são reaproveitados.
2. Leia uma ADR recente (ex.: `ADR-019`) para seguir o estilo: título `# ADR-0NN: <título>`, linha `- **Status:** Proposta`, seções **Contexto**, **Decisão** e **Consequências**.
3. Leia as ADRs relacionadas e cite-as. Se a nova decisão substitui uma antiga, marque a antiga como `Substituída por ADR-0NN` (ver ADR-013 → ADR-020 como exemplo).
4. Confira se a decisão respeita as invariantes do `CLAUDE.md` da raiz (tenant, fronteiras de módulo, IA sem autonomia, serviço de IA isolado, idempotência). Se não respeitar, aponte isso ao Deyvid antes de escrever.
5. Adicione a ADR ao índice em `docs/adr/README.md`.
6. Arquivo: `docs/adr/ADR-0NN-<titulo-em-kebab-case>.md`. Status começa como `Proposta`; só vira `Aceita` com o ok do Deyvid.
