# ADR-008: Autenticação JWT stateless e RBAC por papel aplicados aos endpoints de webhook

**Data:** 24-06-2026
**Usado por:** [ADR-003: Retry com backoff exponencial (5 tentativas) e dead letter queue em tabela separada](./ADR-003-retry-com-backoff-e-dlq.md)
**Relacionado a:**
- [ADR-004: Autenticação das entregas com HMAC-SHA256 e secret por endpoint, com rotação e período de convivência de 24h](./ADR-004-assinatura-hmac-sha256-por-endpoint.md)
- [ADR-006: Webhooks como módulo do monólito existente, reusando os padrões arquiteturais do projeto](./ADR-006-reuso-dos-padroes-existentes.md)

---

## Status

Aceito. A base (JWT e papéis) já existe no código (`src/middlewares/auth.middleware.ts`); a aplicação aos webhooks foi decidida na reunião: replay só para `ADMIN` ([09:36] Larissa) e CRUD aberto a qualquer papel autenticado "por enquanto" ([09:37] Sofia).

## Contexto e Problema

A autenticação do OMS existe desde o commit inicial (24-06-2026). Ela foi identificada pelo `adr-analyzer` como ADR potencial de alta prioridade (score 130, infraestrutura crítica de autenticação) e funciona assim:

- **Login**: valida a senha com hash bcrypt e emite um token JWT assinado com segredo simétrico da plataforma.
- **Conteúdo do token**: identificador, e-mail e papel do usuário, com expiração configurável (padrão de 8 horas).
- **Sem estado no servidor**: não há sessão, refresh token nem revogação.
- **Uso**: um middleware exige o token nas rotas protegidas, e um segundo middleware restringe rotas por papel. Existem dois papéis: administrador e operador.
- **Sem vínculo com clientes**: o modelo de usuário não tem relação com o modelo de cliente.

A feature de webhooks precisa definir quem pode cadastrar e gerenciar webhooks, quem pode reprocessar a dead letter queue (ADR-003) e de onde vem o cliente dono de cada webhook. Inicialmente, o produto supôs que o cliente viria implícito no token ([09:31] Marcos). Mas o token atual é de usuários operadores, não de clientes ([09:32] Bruno), e os clientes acessam a API diretamente usando o JWT do sistema por meio de usuários que os representam ([09:32] Marcos). No código, porém, esse vínculo não existe: o modelo `User` não tem relação com `Customer` (`prisma/schema.prisma`).

## Fatores de Decisão

- Reusar o mecanismo de autenticação e autorização que já existe ([09:36] Larissa, ADR-006).
- Restringir operações sensíveis de fila de entrega a administradores ([09:36] Sofia).
- Ter trilha de auditoria de quem executou ações administrativas ([09:36] Sofia).
- Não bloquear o MVP com um modelo de permissões novo ([09:37] Sofia).
- [A DEFINIR: qual a justificativa original para JWT simétrico sem revogação e expiração de 8 h?]

## Alternativas Consideradas

1. **JWT stateless existente + RBAC por papel, com o cliente informado no corpo ou no caminho da requisição** (escolhida)
2. **Cliente implícito no token** (credencial com escopo por cliente)
3. **Sessões no servidor com revogação**

## Decisão

Alternativa escolhida: **manter a autenticação JWT stateless e o RBAC por papel existentes**, aplicados aos novos endpoints da seguinte forma:

- Os endpoints de configuração de webhook são autenticados normalmente, e o cliente dono do webhook é informado no corpo ou no caminho da requisição, **não** derivado do token ([09:32] Larissa).
- O CRUD de configuração e a consulta de entregas aceitam qualquer papel autenticado, "por enquanto" ([09:36] Marcos, [09:37] Sofia).
- O replay da dead letter queue exige o papel de administrador, reaproveitando o middleware de autorização por papel existente ([09:36] Sofia, [09:36] Larissa).
- O replay registra quem o executou, para auditoria ([09:36] Sofia).

## Prós e Contras das Alternativas

### JWT existente + RBAC, cliente no corpo ou caminho (escolhida)

- Pró: nenhum mecanismo novo de autenticação, com reuso direto do middleware de papel ([09:36] Larissa).
- Pró: separa com clareza as operações administrativas das operações comuns.
- Contra: sem escopo por cliente, qualquer usuário autenticado pode gerenciar webhooks de qualquer cliente. O endurecimento ficou para depois ([09:37] Sofia).
- Contra: o token não pode ser revogado antes de expirar.

### Cliente implícito no token

- Pró: impede, por construção, que um usuário gerencie webhooks de outro cliente.
- Contra: o token atual é de usuário operador e não carrega cliente ([09:32] Bruno).
- Contra: exigiria criar o vínculo entre usuário e cliente, que não existe no modelo de dados.

### Sessões no servidor com revogação

- Pró: permite encerrar acessos comprometidos imediatamente.
- Contra: muda o modelo de autenticação de toda a API, fora do escopo da feature.
- Contra: adiciona estado e armazenamento de sessão a um sistema que hoje é stateless.

## Consequências

### Positivas

Os novos endpoints entram no modelo de segurança atual sem custo de implementação adicional, e as respostas de não autenticado e acesso proibido seguem o formato de erro padrão (ADR-006). O replay, que é a operação mais sensível, fica restrito a administradores e auditável.

### Negativas

A autorização por cliente fica fraca no MVP: o isolamento entre clientes depende de o usuário informar o cliente correto, e não de uma restrição do sistema. Isso é um risco aceito, com endurecimento previsto para depois ([09:37] Sofia). A frase "a gente tem usuários que representam o cliente" ([09:32] Marcos) não tem suporte no modelo de dados atual, o que precisa ser tratado como restrição conhecida nos demais documentos.

### Trade-off

A decisão troca **isolamento forte entre clientes** por **velocidade de entrega e reuso integral** do mecanismo de autenticação já existente.

## Referências

- `src/middlewares/auth.middleware.ts:27`: verificação do token JWT nas rotas protegidas.
- `src/middlewares/auth.middleware.ts:49`: autorização por papel.
- `src/modules/auth/auth.service.ts:31`: login com bcrypt e emissão do token.
- `src/config/env.ts:8`: segredo e expiração do token, validados na inicialização.
- `prisma/schema.prisma:25`: modelo de usuário com papel e sem vínculo com cliente.
