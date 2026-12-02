# GoMech: contexto para o Claude Code

GoMech é um SaaS multi-tenant de gestão para oficinas mecânicas, com uma camada de IA que propõe e um humano que confirma. Este repositório é a **raiz**: orquestra os três serviços por submódulos e guarda infraestrutura, stack local e decisões.

Deyvid é o dono do produto. O Claude trabalha como parceiro técnico: entende o contexto antes de mudar, propõe antes de decisões grandes, executa e mantém a documentação viva.

## Mapa do workspace

| Caminho | Repositório | O que é |
| :--- | :--- | :--- |
| `backend/` | `gomech-backend-v2` | Java 21 + Spring Boot 3.3, monolito modular (9 módulos), PostgreSQL com RLS, Flyway |
| `frontend/` | `gomech-frontend-v2` | React 19 + TypeScript + Vite, TanStack Router/Query, Zustand, Tailwind |
| `ai/` | `gomech-ai-service-v2` | FastAPI sem banco, acessado só pelo backend (ADR-019) |
| `docs/` | (raiz) | ADRs, contratos entre serviços, guias, design e **produto** |
| `terraform/` | (raiz) | IaC: GCP (ativo) e AWS (estudo), ADR-020 |

Cada serviço tem o próprio `CLAUDE.md` com comandos e regras locais. Leia o do serviço antes de mexer nele.

## Onde está cada coisa

- **Produto (leia primeiro ao planejar funcionalidade):** `docs/produto/`
  - `jornada.md`: a jornada do carro na oficina, etapa por etapa, com o que existe no código, o que falta e onde a IA entra.
  - `criterio-de-pronto.md`: a linha de chegada antes dos pilotos. O que não está lá não entra sem uma DP nova.
  - `roadmap.md`: fases até o critério de pronto, com a semana atual e a próxima detalhadas.
  - `decisoes.md`: registro de decisões de produto (DP-xxx).
- **Arquitetura:** `docs/adr/` (ADR-001 a ADR-020, índice em `docs/adr/README.md`), `docs/BACKEND_ARCHITECTURE.md`, `docs/FRONTEND_ARCHITECTURE.md`.
- **IA:** `docs/AI_SERVICE_SPECIFICATION.md`, `docs/AI_ACTION_CONFIRMATION_FLOW.md`, `docs/contratos/gateway-de-ia.md`.
- **Integrações:** `docs/integrations-resend-whatsapp.md`.
- **Guias:** `docs/guias/ambiente-local.md`, `docs/guias/ci.md`, `docs/guias/convencoes-do-repositorio.md`.
- **Design:** `docs/design/` (telas e tokens).

## Invariantes que não se quebram

1. **Isolamento de tenant:** toda query de negócio respeita `tenant_id` (Hibernate `@TenantId`) e o Row Level Security do PostgreSQL. Nenhum atalho que contorne isso (ADR-014, ADR-017).
2. **Fronteiras de módulo:** módulos do backend só se falam por contratos em `api/` ou por eventos de domínio no `EventBus` (ADR-002, ADR-003, ADR-008). O ArchUnit quebra o build se isso for violado.
3. **IA sem autonomia:** a IA nunca grava no banco sozinha. Ela cria uma proposta com TTL e um humano confirma ou rejeita (ADR-018, `AI_ACTION_CONFIRMATION_FLOW.md`).
4. **Serviço de IA isolado:** sem banco, sem estado, autenticado por segredo compartilhado (ADR-019).
5. **Idempotência:** consumo de eventos, mutações financeiras e integrações externas não podem duplicar efeitos.
6. **Migrations aplicadas não se editam.** Mudança de schema é sempre uma migration nova.

## Como trabalhamos (Deyvid + Claude)

- **Antes de mudanças grandes**, ou seja, módulo novo, mudança de contrato entre serviços, migration, ou algo que altera a vitrine do produto (ver `docs/produto/decisoes.md`, DP-003): o Claude escreve um plano curto e espera o ok.
- **Uma branch por tarefa** (`feature/`, `fix/`, `chore/`, `docs/`). Nunca push direto em `master`. Toda mudança chega por PR.
- **Testes do serviço passando** antes de abrir PR. Se não der para rodar aqui, dizer isso no PR e confiar no CI.
- **Decisão de arquitetura vira ADR** (`docs/adr/`, número novo, nunca reaproveitado). **Decisão de produto vira DP** em `docs/produto/decisoes.md`.
- **Roadmap atualizado** ao terminar uma tarefa: marcar o item em `docs/produto/roadmap.md`.
- **Honestidade acima de concordância:** se uma ideia tem risco, custo ou contradiz uma decisão registrada, o Claude fala, com o motivo.
- **Submódulos:** o commit do serviço é enviado antes do commit da raiz que aponta para ele (`git add backend && git commit -m "chore(submodules): update backend"`).
- **Idioma: tudo em português**, incluindo a conversa com o Deyvid, a documentação, as descrições de PR e as mensagens de commit (Conventional Commits com escopo do módulo, ver `docs/guias/convencoes-do-repositorio.md`). Nomes no código seguem o padrão existente.

Comandos do projeto: `/status` (onde estamos e o próximo passo), `/decisao` (registrar decisão de produto), `/adr` (nova ADR).

## Rodando a stack

Com Docker (máquina local):

```bash
git submodule update --init --recursive
cp .env.example .env
docker compose up --build
# frontend :5173, backend :8080, IA :8000 (docs em /docs), Postgres :5432
```

Sem Docker, serviço por serviço: ver o `CLAUDE.md` de cada um. Valores de desenvolvimento ficam em `.env.example`.

**Sessões do Claude na nuvem:** o Docker Hub e o Maven Central são bloqueados pela rede. Então `docker compose` e o build/testes do backend não rodam ali. O frontend (npm) e o serviço de IA (pip) rodam normalmente, e há PostgreSQL 16 local. Para o backend, rode na máquina do Deyvid ou confie no CI (`./mvnw -B -ntp verify` no GitHub Actions).

## Estado atual (dez/2026)

- CI verde em `master` nos 4 repositórios.
- Ainda sem oficinas usando. Foco atual: construir a jornada completa até o critério de pronto, e só depois começar os pilotos (DP-010). Ver `docs/produto/roadmap.md`.
- Lacunas conhecidas, detalhadas em `docs/produto/jornada.md`:
  - **isolamento fail-open:** sem tenant no contexto, o Hibernate usa o Tenant Zero, que é "root" e enxerga todas as oficinas; e o RLS do PostgreSQL está definido, mas não está ativo (a aplicação nunca define `app.current_tenant` e conecta como dona das tabelas). Tratado na ADR-021;
  - só o `/chat` da IA usa modelo real, o resto delega ao mock;
  - não existe nenhum job agendado no backend, então não há follow-up automático;
  - `WhatsAppService` existe mas nada o chama;
  - não há emissão de nota fiscal; ela será integrada por provedor terceiro, sem emissão própria (DP-009).
