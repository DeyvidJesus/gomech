# ADR-021: Isolamento de tenant fail-closed e diretório de login

- **Status:** Aceita
- **Data:** 03/12/2026
- **Relacionadas:** ADR-014 (isolamento de tenant e unidade), ADR-017 (Row Level Security no PostgreSQL)

## Contexto

A ADR-014 define o isolamento por `@TenantId` no Hibernate e a ADR-017 define políticas de RLS no PostgreSQL. Uma revisão do código em 02/12/2026 mostrou três falhas na forma como isso foi implementado:

1. **Fallback root.** Quando não há tenant no `TenantContextHolder`, o `HibernateTenantIdentifierResolver` devolve o Tenant Zero (`00000000-…`), e `isRoot` é verdadeiro para ele. No Hibernate 6.5, uma sessão root **não liga o filtro de tenant** (`AbstractSharedSessionContract#setUpMultitenancy`) e enxerga os dados de todas as oficinas. Login, refresh, login com Google, rotas `/api/v1/public/**`, webhooks de billing, cadastro de oficina e listeners de eventos rodam assim hoje. O isolamento depende de todo caminho lembrar de definir o tenant; um esquecimento é *fail-open*.
2. **RLS inativo.** As políticas existem e o `PostgresRlsIsolationIT` prova que funcionam com um papel restrito, mas a aplicação nunca define `app.current_tenant` (o `PostgresRlsSessionManager` não tem chamadores). Ela também conecta com o usuário que roda o Flyway, dono das tabelas, para quem o RLS não se aplica sem `FORCE ROW LEVEL SECURITY`.
3. **E-mail único só por oficina** (`idx_users_tenant_email`). O login busca o usuário por e-mail numa sessão root; se o mesmo e-mail existir em duas oficinas, a busca quebra.

O login "funciona" justamente por causa do fallback root. Ao fechar o fallback, todo caminho que roda antes de existir um tenant confiável precisa descobrir a oficina de forma explícita.

## Decisão

### 1. Sem tenant, nada é visível

O fallback deixa de ser root. Sem tenant no contexto, a sessão usa um identificador sentinela que não corresponde a nenhuma oficina, e o filtro de tenant continua ligado: a consulta devolve vazio.

O acesso a todas as oficinas passa a existir só por uma chamada explícita de sistema no código (por exemplo, um job que percorre oficinas), registrada em log com o motivo. Nenhum caminho chega ao root por omissão.

### 2. Diretório de login

Uma tabela global `login_directory` guarda `e-mail normalizado → (user_id, tenant_id)`.

- Ela é deliberadamente **fora** do isolamento por tenant: é consultada antes de existir tenant. Por isso guarda só o e-mail normalizado (minúsculo, sem espaços) e identificadores, **nunca** credenciais ou dados pessoais além do e-mail.
- A chave primária no e-mail torna o **e-mail único no sistema inteiro**: uma conta pertence a uma oficina. Usuários em várias oficinas ficam para quando houver demanda.
- É gravada na mesma transação em que o usuário é criado (cadastro da oficina, criação de usuário pelo administrador, primeiro login com Google, carga de dados de desenvolvimento).
- Só o módulo `iam` a acessa.

### 3. Resolução explícita da oficina antes da autenticação

- **Login com senha:** antes da transação de login, a oficina é buscada no diretório pelo e-mail e colocada no contexto como `TenantSource.REQUESTED`, que é não confiável: escopa a busca do usuário, mas nunca vira identidade (ADR-014). A senha continua sendo verificada dentro da oficina. E-mail inexistente devolve o mesmo erro genérico, depois de uma verificação de senha contra um hash fictício, para não revelar quais e-mails existem.
- **Refresh token e logout:** o refresh token passa a ter o formato `<tenantId>.<aleatório>`. O prefixo escopa a busca da sessão; o token inteiro ainda precisa coincidir com o registro no banco, então o prefixo não dá acesso a nada sozinho. Tokens antigos, sem prefixo, deixam de ser aceitos depois do passo C (o usuário faz login de novo).
- **Login com Google:** a oficina é resolvida pelo e-mail verificado do ID Token, pelo mesmo diretório.
- **Cadastro de oficina:** roda explicitamente no tenant recém-criado.
- **Rotas públicas:** cada uma resolve a oficina pelo próprio recurso:
  - o orçamento e o histórico do veículo pelos seus identificadores públicos;
  - os webhooks do Pagar.me pela assinatura.
  
  Planos de billing são dados globais, sem tenant.
- **Listeners de eventos:** recebem o tenant no envelope do evento e o aplicam antes de acessar dados.

### 4. RLS de verdade

- A aplicação passa a conectar com um usuário de banco **que não é dono das tabelas** (`NOBYPASSRLS`). O Flyway continua com o dono.
- Em toda transação, o tenant e a unidade são definidos no banco com `set_config('app.current_tenant', ?, true)`, usando parâmetro e nunca concatenação de string.
- As tabelas passam a ter `FORCE ROW LEVEL SECURITY`.
- O diretório de login e as tabelas globais (planos, permissões) têm políticas próprias e documentadas.

## Plano de implantação

Em PRs pequenos, cada um com a CI verde, para não quebrar o que funciona:

| Passo | Conteúdo | Muda o comportamento? |
| :--- | :--- | :--- |
| **A** | Diretório de login (migration V21), e-mail único, login/refresh/logout resolvendo a oficina explicitamente, refresh token com prefixo | Não: com o fallback root ainda ativo, tudo continua funcionando |
| **B** | Google, cadastro de oficina, rotas públicas, webhooks e listeners com resolução explícita; log de aviso sempre que o fallback root for usado | Não; o log mostra o que falta |
| **C** | Fallback vira sentinela (fail-closed); acesso de sistema só por chamada explícita; testes que provam que sem tenant nada aparece | Sim |
| **D** | RLS ativo: usuário de banco não dono (Terraform), `set_config` por transação, `FORCE ROW LEVEL SECURITY` | Sim |

## Alternativas consideradas

- **Código da oficina na tela de login** (ou subdomínio por oficina): resolve a oficina sem tabela global, mas adiciona atrito para o dono de oficina pequena, que é o público inicial (DP-002). Pode ser somado no futuro.
- **Manter o fallback root e confiar na disciplina:** é o estado atual; um único caminho esquecido expõe todas as oficinas.
- **Consultar a tabela `users` sem filtro de tenant no login:** exigiria um acesso root justamente no ponto mais exposto do sistema.

## Consequências

- O isolamento passa a ser garantido por construção, em duas camadas (Hibernate e PostgreSQL), e não por disciplina.
- O e-mail é único no sistema. Cadastrar a mesma pessoa em duas oficinas não é possível até existir o conceito de vínculo entre usuário e várias oficinas.
- Todo código novo que roda fora de uma requisição autenticada (jobs, listeners, integrações) precisa declarar a oficina ou pedir acesso de sistema de forma explícita. O motor de automação (ADR-022) já nasce assim.
- O passo D exige uma mudança de infraestrutura no Cloud SQL (novo usuário e segredo), aplicada pelo Deyvid via Terraform.

## Verificação

- Teste de integração com duas oficinas: login, refresh e logout de cada uma, cada sessão vendo só os próprios dados.
- Cadastro com e-mail já usado em outra oficina (inclusive com caixa diferente) é recusado.
- Depois do passo C: uma consulta sem tenant no contexto devolve vazio; o portal de uma oficina não alcança dados de outra.
- Depois do passo D: o `PostgresRlsIsolationIT` passa a rodar com o mesmo usuário da aplicação.
